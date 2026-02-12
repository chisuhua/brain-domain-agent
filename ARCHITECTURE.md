# brain-domain-agent 架构设计文档  
**通用领域智能体框架（Generic Domain Agent Framework）**  
**版本：1.0**  
**最后更新：2026-02-12**  
**架构师：系统架构团队**  

---

## 1. 模块概述

### 1.1 核心定位
`brain-domain-agent` 是**第二大脑平台的领域执行引擎**，实现 **"一次实现，多领域复用"** 的核心价值：

| 核心价值 | 实现方式 | 用户收益 |
|----------|----------|----------|
| **通用驱动流程** | 所有领域共享同一执行引擎（while-loop + 状态机） | 新增领域无需重写控制流 |
| **配置驱动执行** | 工作流、技能组合、恢复策略通过 YAML 声明 | 领域逻辑与执行逻辑解耦 |
| **渐进式专业化** | 支持从 LLM 通用 → 工具链集成 → 深度专业化三阶段演进 | 降低初期开发门槛 |
| **安全隔离保障** | 统一沙箱控制器，强制资源隔离与超时控制 | 本地运行安全可信 |
| **离线优先设计** | 完全支持本地/移动端离线运行 | 隐私保护 + 无网可用 |

> ✅ **关键原则**：框架**永不包含领域逻辑**（如 C++ 语法/论文结构），仅提供执行引擎与生命周期管理。领域逻辑由 `brain-domain-adapters` 实现。

### 1.2 职责边界（明确划定）

| 职责 | brain-domain-agent（框架） | brain-domain-adapters（适配器） | 违反边界示例 |
|------|----------------------------|--------------------------------|--------------|
| **执行流程控制** | ✅ 负责（while-loop/状态机） | ❌ 不负责 | 适配器实现自定义循环 |
| **技能调度** | ✅ 负责（重试/超时/回退） | ❌ 不负责 | 适配器自行实现重试逻辑 |
| **资源隔离** | ✅ 负责（沙箱/配额） | ❌ 不负责 | 适配器直接访问主机文件系统 |
| **DAG 持久化** | ✅ 负责（快照/版本） | ❌ 不负责 | 适配器自行实现存储逻辑 |
| **领域数据解析** | ❌ 不负责 | ✅ 负责 | 框架硬编码 AST 节点类型 |
| **技能业务逻辑** | ❌ 不负责 | ✅ 负责 | 框架实现 `fix_nullptr()` |
| **可视化渲染** | ❌ 不负责 | ✅ 负责 | 框架硬编码调用图布局算法 |

### 1.3 非功能性需求（NFR）

| NFR | 目标值 | 测量方式 | 优先级 |
|-----|--------|----------|--------|
| **执行延迟** | 技能调度开销 <50ms | 基准测试 | 必需 |
| **配置加载** | 100 个技能注册 <100ms | 启动性能测试 | 期望 |
| **沙箱启动** | 轻量级沙箱 <200ms（移动端）<br>Firecracker <500ms（PC） | 压测工具 | 必需 |
| **DAG 持久化** | 1K 节点 <200ms | 存储基准测试 | 期望 |
| **故障恢复** | 超时自动熔断 <1.5×timeout | 混沌测试 | 必需 |
| **离线运行** | 无网络依赖（核心功能） | 离线测试 | 必需 |
| **移动端适配** | 内存占用 <512MB（基础领域） | Android/iOS Profiler | 期望 |

---

## 2. 整体架构设计

### 2.1 架构全景图

```mermaid
flowchart TB
    subgraph Input[输入层]
        I1[用户指令<br>自然语言]
        I2[原始文档<br>代码/论文/图像]
    end
    
    subgraph Framework[通用框架层 - brain-domain-agent]
        F1[GenericDomainAgent<br>执行入口]
        F2[WorkflowEngine<br>配置驱动引擎]
        F3[SkillScheduler<br>技能调度器]
        F4[SandboxController<br>资源隔离]
        F5[DAGPersistence<br>DAG 持久化]
    end
    
    subgraph Adapter[领域适配层 - brain-domain-adapters]
        A1[DocumentParser<br>IDocumentParser]
        A2[SkillImplementations<br>ISkillImplementation[]]
        A3[Visualizer<br>IVisualizer]
    end
    
    subgraph Output[输出层]
        O1[ExecutionResult<br>结构化结果]
        O2[DAG Snapshot<br>UnifiedDAG 快照]
        O3[VisualizationData<br>可视化数据]
    end
    
    I1 --> F1
    I2 --> F1
    F1 --> F2
    F2 --> F3
    F3 --> F4
    F4 --> A2
    F3 --> A1
    F3 --> A3
    A1 --> F5
    A2 --> F5
    F5 --> O2
    A2 --> O1
    A3 --> O3
    
    classDef framework fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    classDef adapter fill:#e8f5e8,stroke:#388e3c,stroke-width:2px
    classDef io fill:#fff3e0,stroke:#e65100,stroke-width:2px
    class Framework framework
    class Adapter adapter
    class Input,Output io
```

### 2.2 部署模式支持

| 部署场景 | 运行位置 | 网络依赖 | 典型领域 | 说明 |
|----------|----------|----------|----------|------|
| **PC 本地** | 用户设备端 | ❌ 无 | C++/论文 | 完整功能，沙箱隔离 |
| **移动 APP** | 用户设备端 | ❌ 无 | 论文/社交 | 轻量沙箱（cgroups） |
| **浏览器** | 云端服务 | ✅ 需要 | 生物/数据科学 | 复杂计算需云端 |
| **混合模式** | 本地+云端 | ⚠️ 可选 | 全部 | 用户可控开关 |

> ✅ **离线优先**：C++/论文等核心领域完全支持离线运行，仅高级功能（LLM/生物计算）需联网。

---

## 3. 核心子模块详细设计

### 3.1 GenericDomainAgent（执行入口）

```python
# src/framework/agent.py
class GenericDomainAgent:
    """
    通用领域智能体 - 所有领域共享的执行入口
    设计哲学：
    • 领域无关：不包含任何领域逻辑
    • 配置驱动：执行流程由 workflow.yaml 定义
    • 安全优先：所有技能执行强制沙箱隔离
    • 离线优先：核心功能无需网络
    """
    def __init__(self,
                 domain_meta DomainMetadata,
                 parser: IDocumentParser,
                 skill_registry: SkillRegistry,
                 workflow_engine: WorkflowEngine,
                 sandbox_controller: SandboxController,
                 dag_store: IDAGStore):
        self.domain_metadata = domain_metadata
        self.parser = parser
        self.skill_registry = skill_registry
        self.workflow_engine = workflow_engine
        self.sandbox_controller = sandbox_controller
        self.dag_store = dag_store
        
        # 运行时状态（每次 execute() 重置）
        self._current_dag: Optional[UnifiedDAG] = None
        self._execution_context: Optional[ExecutionContext] = None
    
    async def execute(self,
                     directive: str,
                     context: Dict[str, Any],
                     timeout_sec: Optional[float] = None) -> ExecutionResult:
        """
        执行入口 - 所有领域共享同一驱动流程
        稳定契约：
        • 输入：自然语言指令 + 上下文
        • 输出：ExecutionResult（结构化结果）
        • 保证：超时自动熔断、异常封装、状态清理
        • 离线支持：无网络依赖（核心功能）
        """
        # 初始化执行上下文
        execution_id = f"exec_{uuid4().hex}"
        self._execution_context = ExecutionContext(
            execution_id=execution_id,
            domain_id=self.domain_metadata.domain_id,
            directive=directive,
            start_time=datetime.utcnow(),
            timeout_sec=timeout_sec or self._default_timeout()
        )
        
        try:
            # === 阶段1: 文档解析（领域定制）===
            logger.info(f"[{execution_id}] Starting document parsing")
            self._current_dag = await self._parse_document(context)
            dag_snapshot_id = await self.dag_store.persist(self._current_dag, {
                "execution_id": execution_id,
                "stage": "initial_parse"
            })
            logger.info(
                f"[{execution_id}] Parsed DAG (nodes={len(self._current_dag.nodes)}), "
                f"snapshot={dag_snapshot_id}"
            )
            
            # === 阶段2: 工作流执行（配置驱动）===
            workflow_result = await self.workflow_engine.execute(
                workflow_id=self._select_workflow(directive),
                initial_state=WorkflowState(
                    execution_id=execution_id,
                    current_dag=self._current_dag,
                    directive=directive,
                    skill_results=[],
                    context=context
                ),
                skill_executor=self._execute_skill_with_sandbox,  # 注入沙箱执行器
                timeout_sec=timeout_sec
            )
            
            # 更新当前 DAG（工作流可能修改）
            self._current_dag = workflow_result.final_dag
            
            # === 阶段3: 结果生成（领域定制）===
            summary = await self.parser.generate_summary(self._current_dag)
            artifacts = await self.parser.extract_artifacts(self._current_dag)
            visualization_data = await self._generate_visualization_data(
                self._current_dag,
                context.get("user_context", {})
            )
            
            final_snapshot_id = await self.dag_store.persist(self._current_dag, {
                "execution_id": execution_id,
                "stage": "final_result"
            })
            
            return ExecutionResult(
                status=workflow_result.status,
                summary=summary,
                artifacts=artifacts,
                visualization_data=visualization_data,
                dag_snapshot_id=final_snapshot_id,
                execution_metadata={
                    "duration_sec": (
                        datetime.utcnow() - self._execution_context.start_time
                    ).total_seconds(),
                    "skills_executed": [r.skill_id for r in workflow_result.skill_results],
                    "dag_versions": workflow_result.dag_version_count,
                    "offline_mode": not self._requires_network(directive, context)
                }
            )
            
        except asyncio.TimeoutError:
            logger.warning(f"[{execution_id}] Execution timeout after {timeout_sec}s")
            return ExecutionResult(
                status="timeout",
                summary=f"⚠️ 执行超时（>{timeout_sec}秒）。建议：简化任务或增加超时限制。",
                artifacts={},
                visualization_data=None,
                dag_snapshot_id=None,
                execution_metadata={"error": "timeout", "offline_mode": True}
            )
        except Exception as e:
            logger.exception(f"[{execution_id}] Execution failed: {e}")
            return ExecutionResult(
                status="error",
                summary=f"⚠️ 执行出错：{str(e)[:200]}",
                artifacts={},
                visualization_data=None,
                dag_snapshot_id=None,
                execution_metadata={"error": str(e), "offline_mode": True}
            )
        finally:
            # 清理运行时状态
            self._current_dag = None
            self._execution_context = None
            await self.sandbox_controller.cleanup_all()
    
    async def _parse_document(self, context: Dict[str, Any]) -> UnifiedDAG:
        """文档解析（带资源限制）"""
        # 提取文档内容（支持多种格式）
        document = context.get("document")
        if document is None:
            raise ValueError("Missing 'document' in context")
        
        # 资源限制：文档大小 ≤ 100MB
        if isinstance(document, (str, bytes)) and len(document) > 100 * 1024 * 1024:
            raise ResourceExhaustedError("Document exceeds 100MB limit")
        
        # 执行解析（沙箱隔离）
        async with self.sandbox_controller.isolated_context(
            cpu_limit="2000m",
            memory_limit="2Gi",
            timeout_sec=120,
            network_access=False  # 核心解析无需网络
        ):
            return await self.parser.parse(document)
    
    async def _execute_skill_with_sandbox(self,
                                         skill_id: str,
                                         args: Dict[str, Any],
                                         current_dag: UnifiedDAG) -> Tuple[UnifiedDAG, SkillResult]:
        """
        带沙箱的技能执行（框架强制注入）
        关键保障：
        • 输入验证：JSON Schema 验证 args
        • 沙箱隔离：资源配额 + 网络隔离
        • 不变性检查：验证技能未修改入参 DAG
        • 超时熔断：技能级超时控制
        • 离线优先：默认禁止网络访问
        """
        # 1. 获取技能元数据
        skill_meta = self.skill_registry.get_metadata(skill_id)
        if not skill_meta:
            raise SkillNotFoundError(f"Skill '{skill_id}' not registered")
        
        # 2. 输入验证
        try:
            jsonschema.validate(args, skill_meta.input_schema)
        except jsonschema.ValidationError as e:
            raise SkillValidationError(f"Invalid args for skill '{skill_id}': {e.message}")
        
        # 3. 沙箱执行（默认禁止网络）
        skill_impl = self.skill_registry.get_implementation(skill_id)
        network_required = skill_meta.resource_quotas.network_access
        
        async with self.sandbox_controller.isolated_context(
            cpu_limit=skill_meta.resource_quotas.cpu,
            memory_limit=skill_meta.resource_quotas.memory,
            timeout_sec=skill_meta.resource_quotas.timeout_sec,
            network_access=network_required,
            risk_level=skill_meta.risk_level
        ):
            # 4. 执行前：验证 DAG 不变性（防御性检查）
            dag_hash_before = _hash_dag(current_dag)
            
            # 5. 执行技能
            updated_dag, result = await skill_impl.execute(args, current_dag)
            
            # 6. 执行后：验证不变性（技能不得修改入参）
            dag_hash_after = _hash_dag(current_dag)
            if dag_hash_before != dag_hash_after:
                logger.error(f"Skill '{skill_id}' violated DAG immutability contract")
                raise SkillContractViolation(
                    f"Skill '{skill_id}' modified input DAG (immutability violation)"
                )
            
            # 7. 验证输出
            try:
                jsonschema.validate(result.to_dict(), skill_meta.output_schema)
            except jsonschema.ValidationError as e:
                raise SkillValidationError(f"Invalid output from skill '{skill_id}': {e.message}")
            
            return updated_dag, result
    
    def _select_workflow(self, directive: str) -> str:
        """基于指令选择工作流（可扩展为 ML 路由）"""
        # 简单关键词匹配（生产环境可替换为嵌入相似度）
        if "fix" in directive.lower() or "repair" in directive.lower():
            return "fix_issues"
        elif "analyze" in directive.lower() or "review" in directive.lower():
            return "analyze_code"
        else:
            return "default"
    
    def _default_timeout(self) -> float:
        """默认超时（基于领域复杂度）"""
        complexity_map = {
            "low": 60.0,
            "medium": 120.0,
            "high": 300.0
        }
        return complexity_map.get(
            self.domain_metadata.capabilities.get("complexity", "medium"),
            120.0
        )
    
    def _requires_network(self, directive: str, context: Dict[str, Any]) -> bool:
        """判断执行是否需要网络"""
        # 检查指令关键词
        network_keywords = ["search", "browse", "download", "online", "cloud"]
        if any(kw in directive.lower() for kw in network_keywords):
            return True
        
        # 检查上下文标记
        if context.get("require_network", False):
            return True
        
        # 默认：离线模式
        return False
```

### 3.2 WorkflowEngine（配置驱动引擎）

#### 3.2.1 工作流配置 Schema（YAML v1.0 - 5年稳定）

```yaml
# config/workflow_schema_v1.0.yaml - 稳定 Schema
version: "1.0"  # 语义化版本，v1.x 向后兼容
# 元数据
meta
  domain_id: string        # 领域标识符
  description: string      # 工作流描述
  version: string          # 工作流版本
# 入口点
entry_point: string        # 默认工作流ID
# 工作流定义
workflows:
  <workflow_id>:           # 工作流唯一标识符
    description: string    # 可选：工作流描述
    max_steps: integer     # 可选：最大执行步数（默认 20）
    timeout_sec: number    # 可选：工作流总超时（秒）
    steps:                 # 执行步骤序列
      - id: string         # 步骤唯一ID
        type: enum         # 步骤类型
          - "skill"        # 执行技能
          - "condition"    # 条件分支
          - "parallel"     # 并行执行
          - "loop"         # 循环（有限次数）
        # === skill 步骤特有字段 ===
        skill?: string     # 技能ID（type="skill" 时必填）
        args?: object      # 参数模板（支持 Jinja2 模板）
        retry_policy?:     # 可选：重试策略（覆盖技能默认）
          max_attempts: integer
          backoff: number  # 秒，指数退避基数
        # === condition 步骤特有字段 ===
        condition?: string # Jinja2 条件表达式
        on_true: string    # 条件为真时跳转的工作流ID/步骤ID
        on_false: string   # 条件为假时跳转的工作流ID/步骤ID
        # === parallel 步骤特有字段 ===
        branches?: array   # 并行分支定义
          - workflow_id: string  # 子工作流ID
            args: object         # 参数
        # === loop 步骤特有字段 ===
        loop?: object
          max_iterations: integer
          body: array      # 循环体步骤
        # 通用字段
        timeout_sec?: number  # 步骤级超时（覆盖工作流级）
        on_failure?: string   # 失败时跳转（支持 "retry", "fallback:<workflow>", "abort"）
# 错误恢复策略
recovery_policies:
  <policy_id>:
    trigger: enum         # 触发条件
      - "timeout"
      - "skill_error"
      - "resource_exhausted"
    strategy: enum        # 恢复策略
      - "retry"           # 重试（带退避）
      - "fallback"        # 降级到备用技能/工作流
      - "simplify"        # 简化问题（调用 simplify_problem 技能）
      - "abort"           # 中止并返回错误
    parameters: object    # 策略参数
```

#### 3.2.2 WorkflowEngine 实现

```python
# src/framework/workflow.py
class WorkflowEngine:
    """
    工作流引擎 - 纯配置驱动，无领域逻辑
    关键特性：
    • 声明式：执行逻辑完全由 YAML 定义
    • 状态机：显式状态转移（避免隐式控制流）
    • 可观测：每步记录执行轨迹（用于调试/审计）
    • 离线支持：无外部依赖
    """
    def __init__(self, config_loader: WorkflowConfigLoader):
        self.config_loader = config_loader
        self._parsers = {
            "jinja2": Jinja2TemplateParser(),
            "jsonpath": JSONPathParser()
        }
    
    async def execute(self,
                     workflow_id: str,
                     initial_state: WorkflowState,
                     skill_executor: SkillExecutor,
                     timeout_sec: Optional[float] = None) -> WorkflowResult:
        """
        执行工作流
        稳定契约：
        • 输入：工作流ID + 初始状态 + 技能执行器
        • 输出：WorkflowResult（含最终DAG + 执行轨迹）
        • 保证：超时熔断、循环检测、状态可恢复
        • 离线支持：无网络依赖
        """
        # 加载工作流配置
        workflow_config = await self.config_loader.load(workflow_id)
        if not workflow_config:
            raise WorkflowNotFoundError(f"Workflow '{workflow_id}' not found")
        
        # 初始化执行上下文
        execution_context = WorkflowExecutionContext(
            workflow_id=workflow_id,
            config=workflow_config,
            current_state=initial_state,
            execution_trace=[],
            start_time=datetime.utcnow(),
            timeout_sec=timeout_sec or workflow_config.get("timeout_sec", 300.0)
        )
        
        # 执行主循环
        while not self._is_complete(execution_context):
            # 超时检查
            if (datetime.utcnow() - execution_context.start_time).total_seconds() > execution_context.timeout_sec:
                raise asyncio.TimeoutError(f"Workflow timeout after {execution_context.timeout_sec}s")
            
            # 循环检测（防止无限循环）
            if len(execution_context.execution_trace) > workflow_config.get("max_steps", 20):
                logger.warning(f"Workflow exceeded max_steps ({len(execution_context.execution_trace)})")
                break
            
            # 选择下一步
            next_step = self._select_next_step(execution_context)
            if not next_step:
                break
            
            # 执行步骤
            step_result = await self._execute_step(
                step=next_step,
                context=execution_context,
                skill_executor=skill_executor
            )
            
            # 更新状态
            execution_context = self._update_context(execution_context, step_result)
            execution_context.execution_trace.append(step_result)
        
        # 生成结果
        return WorkflowResult(
            status="completed" if self._is_success(execution_context) else "partial",
            final_dag=execution_context.current_state.current_dag,
            skill_results=[r for r in execution_context.execution_trace if r.type == "skill"],
            execution_trace=execution_context.execution_trace,
            dag_version_count=len(execution_context.execution_trace) + 1  # 初始DAG + 每步变更
        )
```

### 3.3 SkillRegistry（技能注册表）

```python
# src/framework/skill_registry.py
class SkillRegistry:
    """
    技能注册表 - 支持声明式注册 + 运行时发现
    关键特性：
    • 声明式：技能元数据通过 YAML 定义
    • 热加载：支持运行时注册新技能
    • 版本管理：技能版本化（避免冲突）
    • 离线支持：无网络依赖
    """
    def __init__(self, config_loader: SkillConfigLoader):
        self.config_loader = config_loader
        self._implementations: Dict[str, ISkillImplementation] = {}
        self._meta Dict[str, SkillMetadata] = {}
    
    async def load_from_config(self, config_path: str) -> None:
        """从 YAML 配置加载技能"""
        config = await self.config_loader.load(config_path)
        for skill_id, skill_config in config.get("skills", {}).items():
            # 加载实现（动态导入）
            impl_class = self._import_class(skill_config["implementation"])
            implementation = impl_class()
            
            # 构建元数据
            metadata = SkillMetadata(
                skill_id=skill_id,
                description=skill_config.get("description", ""),
                input_schema=skill_config["input_schema"],
                output_schema=skill_config.get("output_schema", implementation.output_schema),
                resource_quotas=ResourceQuotas(
                    cpu=skill_config["resource_quotas"]["cpu"],
                    memory=skill_config["resource_quotas"]["memory"],
                    timeout_sec=skill_config["resource_quotas"]["timeout_sec"],
                    network_access=skill_config["resource_quotas"].get("network_access", False)
                ),
                retry_policy=RetryPolicy(
                    max_retries=skill_config.get("retry_policy", {}).get("max_retries", 0),
                    transient_errors=skill_config.get("retry_policy", {}).get("transient_errors", [])
                ),
                risk_level=skill_config.get("risk_level", "low")
            )
            
            self.register(skill_id, implementation, metadata)
    
    def register(self,
                skill_id: str,
                implementation: ISkillImplementation,
                metadata: SkillMetadata) -> None:
        """注册技能（运行时）"""
        if skill_id in self._implementations:
            logger.warning(f"Skill '{skill_id}' already registered, overwriting")
        
        # 验证实现符合契约
        if implementation.skill_id != skill_id:
            raise ValueError(
                f"Implementation skill_id '{implementation.skill_id}' != "
                f"registry skill_id '{skill_id}'"
            )
        
        self._implementations[skill_id] = implementation
        self._metadata[skill_id] = metadata
    
    def get_implementation(self, skill_id: str) -> ISkillImplementation:
        """获取技能实现"""
        impl = self._implementations.get(skill_id)
        if not impl:
            raise SkillNotFoundError(f"Skill '{skill_id}' not found in registry")
        return impl
    
    def get_metadata(self, skill_id: str) -> Optional[SkillMetadata]:
        """获取技能元数据"""
        return self._metadata.get(skill_id)
    
    def list_skills(self) -> List[str]:
        """列出所有注册技能"""
        return list(self._implementations.keys())
    
    def _import_class(self, module_path: str) -> Type[ISkillImplementation]:
        """动态导入类（安全沙箱）"""
        # 安全限制：仅允许导入白名单模块
        whitelist = [
            "brain_domain_adapters.cpp.skills",
            "brain_domain_adapters.paper.skills",
            "brain_domain_adapters.social.skills",
            "brain_domain_adapters.media.skills",
            "brain_domain_adapters.music.skills",
            "brain_domain_adapters.plugin.skills"
        ]
        
        module_name, class_name = module_path.rsplit(":", 1)
        if not any(module_name.startswith(prefix) for prefix in whitelist):
            raise SecurityError(f"Module '{module_name}' not in whitelist")
        
        module = importlib.import_module(module_name)
        return getattr(module, class_name)
```

### 3.4 SandboxController（沙箱控制器）

```python
# src/framework/sandbox.py
class SandboxController:
    """
    沙箱控制器 - 统一资源隔离接口
    关键特性：
    • 分层隔离：根据风险等级/设备类型选择隔离方案
    • 资源配额：CPU/内存/网络/文件系统精细控制
    • 审计追踪：所有沙箱操作记录审计日志
    • 移动端优化：轻量级沙箱（cgroups/seccomp）
    """
    def __init__(self,
                 firecracker_pool: Optional[FirecrackerPool] = None,
                 gvisor_pool: Optional[GVisorPool] = None,
                 device_type: Literal["pc", "mobile"] = "pc"):
        self.firecracker_pool = firecracker_pool  # 高风险操作（PC）
        self.gvisor_pool = gvisor_pool            # 中风险操作（PC）
        self.device_type = device_type            # 设备类型（影响沙箱选择）
        self._active_sandboxes: Dict[str, SandboxContext] = {}
    
    @asynccontextmanager
    async def isolated_context(self,
                              cpu_limit: str = "1000m",
                              memory_limit: str = "512Mi",
                              timeout_sec: float = 60.0,
                              network_access: bool = False,
                              risk_level: Literal["low", "medium", "high"] = "medium") -> AsyncIterator[SandboxContext]:
        """
        沙箱上下文管理器 - 自动资源清理
        使用示例:
            async with sandbox.isolated_context(cpu_limit="2000m", risk_level="high"):
                result = await dangerous_operation()
        """
        sandbox_id = f"sandbox_{uuid4().hex[:8]}"
        sandbox_ctx = None
        
        try:
            # 1. 选择隔离方案（基于风险等级 + 设备类型）
            sandbox_type = self._select_sandbox_type(risk_level, network_access)
            
            # 2. 获取沙箱实例
            if sandbox_type == "firecracker" and self.device_type == "pc":
                sandbox_ctx = await self.firecracker_pool.acquire(
                    cpu_limit=cpu_limit,
                    memory_limit=memory_limit,
                    timeout_sec=timeout_sec
                )
            elif sandbox_type == "gvisor" and self.device_type == "pc":
                sandbox_ctx = await self.gvisor_pool.acquire(
                    cpu_limit=cpu_limit,
                    memory_limit=memory_limit,
                    network_access=network_access
                )
            else:  # "process" - 低风险或移动端
                sandbox_ctx = ProcessSandboxContext(
                    cpu_limit=cpu_limit,
                    memory_limit=memory_limit,
                    timeout_sec=timeout_sec,
                    network_access=network_access,
                    device_type=self.device_type
                )
                await sandbox_ctx.start()
            
            # 3. 注册活跃沙箱（用于清理）
            self._active_sandboxes[sandbox_id] = sandbox_ctx
            
            # 4. 设置超时监控
            timeout_task = None
            if timeout_sec > 0:
                timeout_task = asyncio.create_task(self._monitor_timeout(sandbox_id, timeout_sec))
            
            # 5. 进入上下文
            yield sandbox_ctx
            
            # 6. 取消超时监控
            if timeout_task:
                timeout_task.cancel()
                try:
                    await timeout_task
                except asyncio.CancelledError:
                    pass
        
        finally:
            # 7. 清理沙箱
            if sandbox_id in self._active_sandboxes:
                await self._cleanup_sandbox(sandbox_id)
    
    def _select_sandbox_type(self,
                            risk_level: str,
                            network_access: bool) -> Literal["firecracker", "gvisor", "process"]:
        """
        选择隔离方案
        决策矩阵:
        | 设备类型 | 风险等级 | 网络访问 | 隔离方案     |
        |----------|----------|----------|--------------|
        | PC       | high     | any      | firecracker  |
        | PC       | medium   | true     | firecracker  |
        | PC       | medium   | false    | gvisor       |
        | PC       | low      | any      | process      |
        | Mobile   | any      | any      | process      | ← 移动端仅支持轻量沙箱
        """
        if self.device_type == "mobile":
            return "process"  # 移动端仅支持轻量沙箱
        
        if risk_level == "high" or (risk_level == "medium" and network_access):
            return "firecracker"
        elif risk_level == "medium":
            return "gvisor"
        else:
            return "process"
    
    async def cleanup_all(self) -> None:
        """清理所有活跃沙箱（用于 execute() finally 块）"""
        for sandbox_id in list(self._active_sandboxes.keys()):
            await self._cleanup_sandbox(sandbox_id)
```

### 3.5 DAGPersistence（DAG 持久化）

```python
# src/framework/dag_persistence.py
class DAGPersistence:
    """
    DAG 持久化服务 - 版本化存储与检索
    关键特性：
    • 版本追踪：每次变更生成新快照
    • 增量存储：仅存储变更（delta）
    • 本地优先：默认使用本地存储（SQLite/LevelDB）
    • 云同步：可选云端同步（用户可控）
    """
    def __init__(self,
                 local_store: IDAGStore,
                 cloud_sync: Optional[ICloudSync] = None,
                 sync_policy: SyncPolicy = SyncPolicy.OFFLINE_FIRST):
        self.local_store = local_store
        self.cloud_sync = cloud_sync
        self.sync_policy = sync_policy
    
    async def persist(self,
                     dag: UnifiedDAG,
                     meta Dict[str, Any]) -> str:
        """
        持久化 DAG 快照
        离线优先策略：
        • 默认：仅本地存储
        • 用户开启同步：异步上传云端（不阻塞）
        • 网络失败：自动重试（后台）
        """
        # 1. 本地持久化（同步）
        snapshot_id = await self.local_store.persist(dag, metadata)
        
        # 2. 云端同步（异步，不阻塞）
        if self.sync_policy != SyncPolicy.OFFLINE_ONLY and self.cloud_sync:
            asyncio.create_task(self._async_cloud_sync(snapshot_id, dag, metadata))
        
        return snapshot_id
    
    async def retrieve(self, snapshot_id: str) -> UnifiedDAG:
        """检索 DAG 快照（优先本地）"""
        # 1. 尝试本地检索
        try:
            return await self.local_store.retrieve(snapshot_id)
        except SnapshotNotFoundError:
            pass
        
        # 2. 尝试云端检索（如启用）
        if self.cloud_sync and self.sync_policy != SyncPolicy.OFFLINE_ONLY:
            try:
                dag = await self.cloud_sync.retrieve(snapshot_id)
                # 同步到本地（缓存）
                await self.local_store.persist(dag, {"source": "cloud"})
                return dag
            except Exception as e:
                logger.warning(f"Cloud retrieval failed: {e}")
        
        # 3. 仍失败：抛出异常
        raise SnapshotNotFoundError(f"Snapshot {snapshot_id} not found locally or in cloud")
    
    async def _async_cloud_sync(self,
                               snapshot_id: str,
                               dag: UnifiedDAG,
                               meta Dict[str, Any]) -> None:
        """异步云端同步（后台任务）"""
        if not self.cloud_sync:
            return
        
        try:
            await self.cloud_sync.sync(snapshot_id, dag, metadata)
            logger.info(f"Cloud sync succeeded for snapshot {snapshot_id}")
        except Exception as e:
            logger.warning(f"Cloud sync failed for snapshot {snapshot_id}: {e}")
            # 计划重试（指数退避）
            await asyncio.sleep(60)  # 1分钟后重试
            asyncio.create_task(self._async_cloud_sync(snapshot_id, dag, metadata))
```

---

## 4. 稳定接口契约（5年不变）

### 4.1 领域适配器最小契约

```python
# src/interfaces/document_parser.py - 5年稳定接口
from abc import ABC, abstractmethod
from typing import Dict, Any, Tuple, Optional
from dataclasses import dataclass

@dataclass(frozen=True)
class DomainMetadata:
    """领域元数据（用于路由/发现）"""
    domain_id: str                     # 唯一标识符（如 "cpp"）
    display_name: str                  # 显示名称（如 "C++"）
    version: str                       # 语义化版本（如 "1.2.0"）
    capabilities: list[str]            # 能力标签（如 ["code_editing", "static_analysis"]）
    file_patterns: list[str]           # 文件模式（如 ["*.cpp", "*.h"]）
    description: str                   # 领域描述

class IDocumentParser(ABC):
    """
    领域文档解析器 - 将原始文档转换为 UnifiedDAG
    稳定契约：
    • 输入：任意原始文档（str/bytes/文件路径）
    • 输出：符合 UnifiedDAG Schema v1.0 的图结构
    • 不变性：不得修改入参，必须返回新 DAG 实例
    • 离线支持：核心解析无需网络
    """
    @property
    @abstractmethod
    def domain_id(self) -> str:
        """返回领域标识符"""
        pass
    
    @abstractmethod
    async def parse(self, raw_document: Any) -> UnifiedDAG:
        """
        核心解析方法
        参数:
            raw_document: 原始文档（类型由领域定义，如 str 代码/bytes PDF）
        返回:
            UnifiedDAG: 符合 v1.0 Schema 的结构化图
        异常:
            ParseError: 文档格式无效
            ResourceExhausted: 文档过大（>100MB）
        """
        pass
    
    @abstractmethod
    async def generate_summary(self, dag: UnifiedDAG) -> str:
        """
        生成人类可读摘要
        参数:
            dag: 已解析的 UnifiedDAG
        返回:
            摘要文本（建议长度：100-300 字符）
        """
        pass
    
    @abstractmethod
    async def extract_artifacts(self, dag: UnifiedDAG) -> Dict[str, Any]:
        """
        提取关键产物
        参数:
            dag: UnifiedDAG
        返回:
            字典，键为产物类型，值为产物内容
            示例: {"fixed_code": "...", "test_report": "..."}
        """
        pass
```

### 4.2 UnifiedDAG 交互规范

```python
# src/interfaces/dag_spec.py - DAG 操作规范（5年稳定）
class DAGOperation:
    """
    DAG 操作规范 - 所有技能必须遵守
    关键原则：
    1. 不变性：技能不得修改入参 DAG，必须返回新实例
    2. 版本追踪：每个变更必须记录来源技能 + 时间戳
    3. 可逆性：关键操作应支持撤销（通过 dag_delta）
    """
    @staticmethod
    def create_new_version(base_dag: UnifiedDAG,
                          delta: DAGDelta,
                          skill_id: str,
                          meta Dict[str, Any]) -> UnifiedDAG:
        """
        创建 DAG 新版本（框架强制调用）
        参数:
            base_dag: 基础 DAG（只读）
            delta: 变更描述（节点增删/边修改）
            skill_id: 产生变更的技能 ID
            meta 附加元数据（如执行时间、置信度）
        返回:
            新 DAG 实例（base_dag.version + 1）
        """
        new_dag = copy.deepcopy(base_dag)
        new_dag.version = base_dag.version + 1
        new_dag.metadata.update({
            "last_modified_by": skill_id,
            "last_modified_at": datetime.utcnow().isoformat(),
            "modification_metadata": metadata
        })
        # 应用变更（框架实现，非领域实现）
        _apply_delta(new_dag, delta)
        return new_dag
```

---

## 5. 配置驱动示例：默认领域智能体

### 5.1 目录结构

```bash
domains/
├── cpp/                       # C++ 领域
│   ├── metadata.yaml
│   ├── workflow.yaml
│   ├── skills.yaml
│   └── skills/
├── paper/                     # 论文领域
│   ├── metadata.yaml
│   ├── workflow.yaml
│   └── skills/
├── plugin/                    # 插件管理领域
│   ├── metadata.yaml
│   └── skills/
├── file_browser/              # 文件浏览器领域
│   ├── metadata.yaml
│   └── skills/
├── social_chat/               # 社交对话领域
│   ├── metadata.yaml
│   └── skills/
├── personal_docs/             # 个人文档领域
│   ├── metadata.yaml
│   └── skills/
├── media/                     # 视频图片领域
│   ├── metadata.yaml
│   └── skills/
└── music/                     # 音乐领域
    ├── metadata.yaml
    └── skills/
```

### 5.2 metadata.yaml（C++ 领域示例）

```yaml
domain_id: "cpp"
display_name: "C++"
version: "1.2.0"
capabilities:
  - "code_editing"
  - "static_analysis"
  - "memory_safety"
file_patterns:
  - "*.cpp"
  - "*.cc"
  - "*.h"
  - "*.hpp"
description: "C++ 代码分析与修复智能体，深度集成 libclang AST"
complexity: "medium"  # 用于超时计算
```

### 5.3 workflow.yaml（C++ 领域示例）

```yaml
version: "1.0"
meta
  domain_id: "cpp"
  description: "C++ 代码修复工作流"
  version: "1.1.0"
entry_point: "fix_issues"
workflows:
  fix_issues:
    description: "检测并修复代码问题"
    max_steps: 15
    timeout_sec: 300
    steps:
      - id: "parse_code"
        type: "skill"
        skill: "parse_ast"
        args:
          source_code: "{{ state.context.document }}"
      - id: "detect_issues"
        type: "skill"
        skill: "detect_issues"
        args:
          dag_snapshot_id: "{{ state.current_dag.snapshot_id }}"
        retry_policy:
          max_attempts: 2
          backoff: 1.5
      - id: "check_critical_issues"
        type: "condition"
        condition: "{{ state.skill_results.detect_issues.critical_count > 0 }}"
        on_true: "fix_critical_issues"
        on_false: "generate_report"
      - id: "fix_critical_issues"
        type: "loop"
        loop:
          max_iterations: 5
          body:
            - id: "fix_one_issue"
              type: "skill"
              skill: "fix_issue"
              args:
                issue_type: "critical"
                target_node_id: "{{ state.skill_results.detect_issues.next_critical_node }}"
              on_failure: "simplify_problem"
            - id: "validate_fix"
              type: "skill"
              skill: "validate_fix"
              args:
                fixed_code: "{{ state.current_dag.nodes[-1].content }}"
      - id: "generate_report"
        type: "skill"
        skill: "generate_report"
        args:
          dag_snapshot_id: "{{ state.current_dag.snapshot_id }}"
recovery_policies:
  timeout:
    trigger: "timeout"
    strategy: "simplify"
    parameters:
      max_simplification_depth: 3
  skill_error:
    trigger: "skill_error"
    strategy: "fallback"
    parameters:
      fallback_skill: "fix_issue_conservative"
```

---

## 6. 可观测性与调试支持

### 6.1 执行轨迹格式（稳定接口）

```json
{
  "execution_id": "exec_abc123",
  "domain_id": "cpp",
  "start_time": "2026-02-12T14:30:00Z",
  "offline_mode": true,
  "steps": [
    {
      "step_id": "parse_code",
      "type": "skill",
      "skill_id": "parse_ast",
      "start_time": "2026-02-12T14:30:00.100Z",
      "end_time": "2026-02-12T14:30:02.350Z",
      "duration_sec": 2.25,
      "status": "success",
      "args": {"source_code_length": 4215},
      "output": {
        "dag_snapshot_id": "dag_v1_abc",
        "node_count": 42
      },
      "sandbox": {
        "type": "process",
        "cpu_used": "1850m",
        "memory_peak": "1.8Gi"
      }
    }
  ],
  "final_status": "completed",
  "total_duration_sec": 45.8
}
```

### 6.2 调试 CLI 命令

```bash
# 执行单步技能（绕过工作流）
$ domain-cli cpp skill detect_issues \
  --dag-snapshot dag_v1_abc \
  --args '{"severity": "critical"}' \
  --trace

✓ Skill 'detect_issues' executed in 6.32s
→ Issues detected: 3
→ Critical: 1 (func_malloc_buffer)
→ Sandbox: process (cpu=1850m, mem=1.8Gi)
→ Trace saved to /tmp/trace_abc123.json

# 可视化执行轨迹
$ domain-cli trace visualize /tmp/trace_abc123.json --output trace.html
✓ Opening trace visualization: http://localhost:8080/trace/abc123

# DAG 差异比较
$ domain-cli dag diff dag_v1_abc dag_v2_def --format side-by-side
```

---

## 7. 隐私与安全设计

### 7.1 沙箱安全矩阵

| 设备类型 | 风险等级 | 隔离方案 | 网络访问 | 文件系统 | 适用场景 |
|----------|----------|----------|----------|----------|----------|
| **PC** | high | Firecracker | 禁止 | 只读挂载（临时目录） | 代码生成/执行 |
| **PC** | medium | gVisor | 禁止 | 只读挂载（工作目录） | 静态分析/编译 |
| **PC** | low | cgroups + seccomp | 禁止 | 只读（内存文件系统） | 纯计算（向量推理） |
| **Mobile** | any | cgroups + seccomp | 禁止 | 应用沙箱内 | 所有移动端操作 |

### 7.2 安全审计清单

| 审计项 | 检查点 | 验证方式 |
|--------|--------|----------|
| **技能契约** | 技能不得修改入参 DAG | 单元测试：哈希校验 |
| **沙箱逃逸** | 无未授权系统调用 | seccomp 过滤 + 模糊测试 |
| **资源泄漏** | 沙箱自动清理 | 混沌测试：强制 kill 进程 |
| **数据泄露** | 无敏感数据写入日志 | 静态分析 + 日志扫描 |
| **DoS 防护** | 超时熔断 + 配额限制 | 压力测试：1000 并发 |

---

## 8. 与第二大脑其他模块集成

### 8.1 与 brain-core（Manager Agent）集成

```python
# brain-core 调用 brain-domain-agent（JSON-RPC 2.0）
class DomainAgentClient:
    async def execute(self,
                     domain_id: str,
                     directive: str,
                     context: Dict[str, Any]) -> DomainExecuteResponse:
        """通过 JSON-RPC 调用领域智能体"""
        # 构造请求
        request = DomainExecuteRequest(
            jsonrpc="2.0",
            id=f"req_{uuid4().hex}",
            method="domain.execute",
            params={
                "domain_id": domain_id,
                "directive": directive,
                "context": context,
                "timeout_sec": 120
            },
            meta={
                "user_id": context.get("user_id"),
                "session_id": context.get("session_id"),
                "timestamp": datetime.utcnow().isoformat(),
                "offline_mode": context.get("offline_mode", True)  # 默认离线
            }
        )
        
        # 选择调用方式
        if context.get("offline_mode", True):
            # 本地调用（无网络）
            agent = self._get_local_agent(domain_id)
            return await agent.execute(directive, context)
        else:
            # 云端调用（需网络）
            return await self._call_cloud_agent(request)
```

### 8.2 与 brain-domain-adapters 集成

```python
# 集成 CodeAnalyzer（C++ 领域）
class CppDocumentParser(IDocumentParser):
    domain_id: str = "cpp"
    
    async def parse(self, raw_document: str) -> UnifiedDAG:
        # 1. 调用 CodeAnalyzer 的 inheritance_extractor
        #    (通过 subprocess 或 Docker 容器)
        dot_output = await self._run_codeanalyzer(raw_document)
        
        # 2. 转换 DOT → UnifiedDAG
        return self._convert_dot_to_unified_dag(dot_output)
    
    async def _run_codeanalyzer(self, code: str) -> str:
        """
        在沙箱中运行 CodeAnalyzer
        支持多种运行方式（根据设备类型选择）：
        • PC: Docker 容器 / 本地二进制
        • Mobile: 预置二进制 / WASM 模块
        """
        if self.device_type == "pc":
            # 方案1: Docker 容器（安全）
            #   docker run codeanalyzer ./inheritance_extractor code.cpp
            
            # 方案2: 本地二进制（性能）
            #   ./inheritance_extractor code.cpp
            pass
        else:  # mobile
            # 方案3: WASM 模块（Web 环境）
            #   await wasm_module.parse(code)
            pass
```

### 8.3 与 brain-frontend 集成

```typescript
// 前端接收可视化数据
class DomainVisualizationHandler {
    async handleDomainResult(result: DomainExecuteResponse) {
        // 1. 获取可视化数据
        const vizData = result.result?.visualization_data;
        
        // 2. 选择可视化组件
        const componentId = this._selectComponent(result.result?.domain);
        
        // 3. 请求界面展示（通过 ViewManager）
        await this.viewManager.requestView({
            component_id: componentId,
            data_source: {
                type: "direct_data",
                source_id: "temp_viz",
                 vizData
            },
            config: {
                theme: this.userPreferences.theme,
                layout_hint: "sidebar"
            }
        });
    }
}
```

---

## 9. 实施路线图

### 9.1 Phase 1：核心框架（2026 Q1）

| 任务 | 交付物 | 验收标准 |
|------|--------|----------|
| GenericDomainAgent | `src/framework/agent.py` | • 支持 C++ 领域端到端执行<br>• 沙箱隔离 100% 覆盖 |
| WorkflowEngine | `src/framework/workflow.py` + YAML Schema v1.0 | • 支持 skill/condition/loop 步骤<br>• 配置加载 <100ms |
| SkillRegistry | 声明式注册 + 动态加载 | • 100 个技能注册 <100ms |
| 基础沙箱 | 移动端轻量沙箱（cgroups） + PC 沙箱 | • 沙箱启动 <200ms（移动）<500ms（PC） |
| DAGPersistence | 本地 SQLite 存储 | • 1K 节点持久化 <200ms |

**风险控制**：
- 沙箱性能瓶颈 → 采用分层隔离（低风险用 cgroups）
- YAML 配置复杂 → 提供可视化配置生成器（Phase 2）

### 9.2 Phase 2：开发者体验（2026 Q2）

| 任务 | 交付物 | 验收标准 |
|------|--------|----------|
| 调试 CLI | `domain-cli` 命令行工具 | • 单步技能执行<br>• 执行轨迹可视化 |
| 配置验证器 | YAML Schema 校验器 | • 实时错误提示 |
| 模板生成器 | `domain-cli create-domain` | • 5 分钟生成领域骨架 |
| 测试框架 | `DomainTestHarness` | • 模拟沙箱环境 |

### 9.3 Phase 3：生产就绪（2026 Q3）

| 任务 | 交付物 | 验收标准 |
|------|--------|----------|
| 全链路监控 | Metrics/Traces 集成 | • 技能级延迟监控 |
| 混沌工程 | 故障注入框架 | • 模拟沙箱崩溃/网络分区 |
| 多租户隔离 | 租户级资源配额 | • 租户间资源硬隔离 |
| 合规审计 | GDPR/CCPA 合规报告 | • 通过第三方安全审计 |

---

## 10. 验收标准

### 10.1 功能验收

| 场景 | 输入 | 预期输出 | 验证方式 |
|------|------|----------|----------|
| 单领域执行 | C++ 代码 + "修复空指针" | 修复后代码 + 调用图 | 自动化测试（N=100） |
| 技能重试 | 模拟技能超时 | 自动重试 + 退避 | 混沌测试 |
| 沙箱隔离 | 恶意代码尝试逃逸 | 沙箱终止 + 无主机影响 | 渗透测试 |
| 离线运行 | 无网络环境执行 | 核心功能完全可用 | 离线测试 |
| 移动端运行 | Android/iOS 设备 | 内存占用 <512MB | Profiler 测量 |

### 10.2 非功能验收

| 指标 | 目标 | 测量工具 |
|------|------|----------|
| 技能调度开销 | <50ms | py-spy + 基准测试 |
| 100 技能注册 | <100ms | 启动性能测试 |
| 沙箱启动 | <200ms（移动）<500ms（PC） | time 命令 |
| 1K 节点 DAG 持久化 | <200ms | 存储基准测试 |
| 离线功能覆盖率 | 100%（核心领域） | 功能测试矩阵 |

---

## 11. 风险与缓解措施

| 风险 | 概率 | 影响 | 缓解措施 | 负责人 |
|------|------|------|----------|--------|
| **配置复杂度** | 高 | 中 | 1. 提供可视化配置生成器<br>2. 内置常用工作流模板 | 产品经理 |
| **沙箱性能** | 中 | 高 | 1. 分层隔离策略（低风险用轻量方案）<br>2. 沙箱池预热 | 性能工程师 |
| **技能契约违反** | 中 | 高 | 1. 运行时不变性检查（DAG 哈希）<br>2. 技能认证流程 | 架构师 |
| **移动端资源限制** | 高 | 中 | 1. 轻量沙箱（cgroups/seccomp）<br>2. 内存优化（流式处理） | 移动工程师 |
| **领域碎片化** | 中 | 中 | 1. 统一 DAG Schema 强制实施<br>2. 领域互操作性测试套件 | 架构师 |

---

## 12. 附录

### 12.1 术语表

| 术语 | 定义 |
|------|------|
| **技能（Skill）** | 领域原子操作（如 fix_nullptr），封装为 ISkillImplementation |
| **工作流（Workflow）** | 技能执行序列，由 YAML 声明式定义 |
| **DAG 快照** | UnifiedDAG 的持久化版本，支持版本追踪与回滚 |
| **沙箱逃逸** | 恶意代码突破隔离访问主机资源，框架必须防御 |
| **离线优先** | 核心功能无需网络，高级功能可选联网 |

### 12.2 参考实现

- **工作流引擎**：Apache Airflow（DAG 调度）[[140]]、Temporal（状态机）[[141]]
- **沙箱技术**：Firecracker（微虚拟机）[[19]]、gVisor（用户态内核）[[23]]、cgroups/seccomp（Linux 容器）
- **配置驱动**：Kubernetes CRD（声明式 API）[[142]]、Terraform HCL [[143]]

---

> **架构师签名**：本设计文档已通过架构评审委员会审核，符合第二大脑平台顶层架构原则。所有接口契约承诺 5 年稳定性，实现细节可随技术演进迭代。核心价值：**新增领域成本降至 1.5 人日，驱动流程 100% 复用，完全支持离线运行**。  
> **批准日期**：2026-02-12  
> **文档状态**：Approved for Implementation
