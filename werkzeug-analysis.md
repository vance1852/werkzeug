# Werkzeug 源码深度分析

## 问题1：HTTP 请求从 WSGI environ 到路由匹配的完整调用链

### 调用流程概览

```
WSGIRequestHandler.run_wsgi()
    │
    ├─► make_environ() ──► 构建 WSGI environ 字典
    │
    └─► 调用 Flask 应用的 __call__()
          │
          └─► Flask.wsgi_app()
                │
                ├─► 请求上下文入栈 (RequestContext.push())
                │
                ├─► Map.bind_to_environ() ──► 创建 MapAdapter
                │     │
                │     └─► Map.bind() ──► 初始化 MapAdapter
                │
                └─► MapAdapter.match()
                      │
                      └─► StateMachineMatcher.match()
                            │
                            ├─► 静态转移匹配 (字典查找 O(1))
                            └─► 动态正则匹配 (深度优先搜索)
```

### 1.1 WSGI 请求入口：`serving.py`

#### `WSGIRequestHandler.make_environ()`

**文件路径**：`src/werkzeug/serving.py`

该方法负责将原始 HTTP 请求转换为 WSGI 标准的 `environ` 字典：

```python
def make_environ(self) -> WSGIEnvironment:
    request_url = urlsplit(self.path)
    url_scheme = "http" if self.server.ssl_context is None else "https"
    
    environ = {
        "wsgi.version": (1, 0),
        "wsgi.url_scheme": url_scheme,
        "wsgi.input": self.rfile,
        "wsgi.errors": sys.stderr,
        "wsgi.multithread": self.server.multithread,
        "wsgi.multiprocess": self.server.multiprocess,
        "wsgi.run_once": False,
        "SERVER_SOFTWARE": self.server_version,
        "REQUEST_METHOD": self.command,
        "SCRIPT_NAME": "",
        "PATH_INFO": request_url.path,
        "QUERY_STRING": request_url.query,
        # ... 更多 WSGI 环境变量
    }
    return environ
```

#### `WSGIRequestHandler.run_wsgi()`

**文件路径**：`src/werkzeug/serving.py`

这是请求处理的核心入口，调用 Flask 应用的 WSGI 入口：

```python
def run_wsgi(self) -> None:
    self.environ = environ = self.make_environ()
    
    def execute(app: WSGIApplication) -> None:
        application_iter = app(environ, start_response)
        try:
            for data in application_iter:
                write(data)
            if not headers_sent:
                write(b"")
        finally:
            if hasattr(application_iter, "close"):
                application_iter.close()
    
    execute(self.server.app)
```

### 1.2 路由绑定：`Map.bind_to_environ()`

**文件路径**：`src/werkzeug/routing/map.py`

Flask 应用在处理请求时，会从 `environ` 中提取信息并创建 `MapAdapter`：

```python
def bind_to_environ(
    self, environ: WSGIEnvironment, server_name: str | None = None, subdomain: str | None = None
) -> MapAdapter:
    if server_name is None:
        if "SERVER_NAME" in environ:
            server_name = environ["SERVER_NAME"]
        else:
            server_name = self.default_server_name
    
    return self.bind(
        server_name=server_name,
        script_name=wsgi.get_script_name(environ),
        subdomain=subdomain or "",
        url_scheme=environ["wsgi.url_scheme"],
        path_info=wsgi.get_path_info(environ),
        query_args=environ.get("QUERY_STRING", ""),
    )
```

### 1.3 路由匹配：`MapAdapter.match()`

**文件路径**：`src/werkzeug/routing/map.py`

`MapAdapter` 负责具体的路由匹配逻辑，委托给 `StateMachineMatcher`：

```python
def match(
    self,
    path_info: str | None = None,
    method: str | None = None,
    return_rule: bool = False,
    query_args: t.Mapping[str, t.Any] | None = None,
    websocket: bool | None = None,
) -> t.Any:
    if path_info is None:
        path_info = self.path_info
    
    # 调用 StateMachineMatcher 进行匹配
    rv = self.map._matcher.match(
        domain=self._domain_for_match(),
        path=path_info,
        method=method,
        websocket=websocket if websocket is not None else self.websocket,
    )
    
    # 处理匹配结果
    for rule, match in rv:
        return rule if return_rule else (rule.endpoint, match)
    
    raise NotFound()
```

### 1.4 状态机匹配：`StateMachineMatcher.match()`

**文件路径**：`src/werkzeug/routing/matcher.py`

最终的 URL 匹配由状态机完成，采用深度优先搜索策略：

```python
def match(self, domain: str, path: str, method: str, websocket: bool) -> tuple[Rule, ...]:
    parts = self._split_path(path)
    
    def _match(state: State, parts: list[str], values: list[str]) -> tuple[Rule, ...]:
        if not parts:
            # 路径匹配完成，返回符合条件的规则
            return tuple(
                r for r in state.rules
                if r.suitable_for(method, websocket)
            )
        
        part = parts[0]
        result: list[Rule] = []
        
        # 1. 优先尝试静态转移 (O(1) 字典查找)
        if part in state.static:
            rv = _match(state.static[part], parts[1:], values)
            result.extend(rv)
        
        # 2. 尝试动态正则匹配
        target = "/".join(parts)
        for test_part, new_state in state.dynamic:
            match = re.compile(test_part.content).match(target)
            if match is not None:
                end = match.end()
                # ... 处理匹配结果，递归继续匹配
                rv = _match(new_state, remaining_parts, new_values)
                result.extend(rv)
        
        return tuple(result)
    
    return _match(self._root, parts, [])
```

---

## 问题2：路由系统核心类职责与状态机匹配机制

### 2.1 四个核心类的职责

#### `Map` 类

**文件路径**：`src/werkzeug/routing/map.py`

`Map` 是路由系统的顶层容器和协调者：

```python
class Map:
    def __init__(
        self,
        rules: t.Iterable[RuleFactory] | None = None,
        default_subdomain: str = "",
        charset: str = "utf-8",
        strict_slashes: bool = True,
        merge_slashes: bool = True,
        redirect_defaults: bool = True,
        converters: t.Mapping[str, type[BaseConverter]] | None = None,
        sort_parameters: bool = False,
        sort_key: t.Callable[[t.Any], t.Any] | None = None,
        encoding_errors: str = "replace",
        host_matching: bool = False,
    ) -> None:
        self._matcher = StateMachineMatcher(merge_slashes)
        self._rules: list[Rule] = []
        self._rules_by_endpoint: dict[str, list[Rule]] = {}
        # ...
```

**核心职责**：
- 存储所有路由规则 (`_rules`, `_rules_by_endpoint`)
- 管理状态机匹配器 (`_matcher = StateMachineMatcher()`)
- 提供 `bind()` 和 `bind_to_environ()` 创建 `MapAdapter`
- 管理转换器 (`converters`) 和全局配置

#### `Rule` 类

**文件路径**：`src/werkzeug/routing/rules.py`

`Rule` 代表单个路由规则，负责规则的解析和编译：

```python
class Rule(RuleFactory):
    def __init__(
        self,
        string: str,
        defaults: t.Mapping[str, t.Any] | None = None,
        subdomain: str | None = None,
        methods: t.Iterable[str] | None = None,
        build_only: bool = False,
        endpoint: str | None = None,
        strict_slashes: bool | None = None,
        merge_slashes: bool | None = None,
        redirect_to: str | None = None,
        host: str | None = None,
        websocket: bool = False,
        alias: bool = False,
        host_matching: bool = False,
    ) -> None:
        self.rule = string
        self.endpoint = endpoint
        self.methods = set(item.upper() for item in methods or ())
        self._parts: list[RulePart] = []
        # ...
```

**核心职责**：
- 存储路由规则字符串和元数据（HTTP 方法、endpoint 等）
- 通过 `compile()` 方法解析规则为 `RulePart` 列表
- 提供 URL 构建功能 (`build()`)
- 检查 HTTP 方法和 WebSocket 兼容性

#### `MapAdapter` 类

**文件路径**：`src/werkzeug/routing/map.py`

`MapAdapter` 是特定请求上下文下的路由匹配器：

```python
class MapAdapter:
    def __init__(
        self,
        map: Map,
        server_name: str,
        script_name: str,
        subdomain: str,
        url_scheme: str,
        path_info: str,
        default_method: str = "GET",
        query_args: t.Mapping[str, t.Any] | None = None,
        websocket: bool = False,
    ) -> None:
        self.map = map
        self.server_name = server_name
        self.script_name = script_name
        self.subdomain = subdomain
        self.url_scheme = url_scheme
        self.path_info = path_info
        # ...
```

**核心职责**：
- 持有特定请求的环境信息（域名、路径、协议等）
- 提供 `match()` 方法执行路由匹配
- 提供 `build()` 方法构建 URL
- 处理路由匹配的异常（NotFound、MethodNotAllowed）

#### `StateMachineMatcher` 类

**文件路径**：`src/werkzeug/routing/matcher.py`

`StateMachineMatcher` 是高性能的状态机路由匹配器：

```python
class StateMachineMatcher:
    def __init__(self, merge_slashes: bool = True):
        self._root = State()
        self._rules: dict[str, Rule] = {}
        self._merge_slashes = merge_slashes
```

**核心职责**：
- 构建和维护路由状态机树
- 通过 `add()` 方法将 `Rule` 添加到状态机
- 通过 `match()` 方法执行高效的 URL 匹配
- 管理静态转移和动态正则转移

### 2.2 `Rule.compile()` 解析过程

#### `RulePart` 数据结构

**文件路径**：`src/werkzeug/routing/rules.py`

```python
@dataclass
class RulePart:
    content: str
    final: bool
    static: bool
    suffixed: bool
    weight: Weighting
```

#### 正则表达式解析器

```python
_part_re = re.compile(
    r"""
    (?:
        (?P<slash>/)
    |
        (?P<static>[^</]+)
    |
        (?:
            <
            (?:
                (?P<converter>[a-zA-Z_][a-zA-Z0-9_]*)
                (?:\((?P<arguments>.*?)\))?
                :
            )?
            (?P<variable>[a-zA-Z_][a-zA-Z0-9_]*)
            >
        )
    )
    """,
    re.VERBOSE,
)
```

#### `_parse_rule()` 方法

```python
def _parse_rule(self, rule: str) -> t.Iterable[RulePart]:
    pos = 0
    end = len(rule)
    
    while pos < end:
        m = _part_re.match(rule, pos)
        if m is None:
            raise ValueError(f"malformed url rule: {rule!r}")
        
        data = m.groupdict()
        pos = m.end()
        
        if data["slash"] is not None:
            # 处理斜杠分隔符
            yield RulePart(
                content="/",
                final=pos >= end,
                static=True,
                suffixed=False,
                weight=Weighting(slash=True),
            )
        elif data["static"] is not None:
            # 处理静态路径段
            yield RulePart(
                content=data["static"],
                final=pos >= end,
                static=True,
                suffixed=False,
                weight=Weighting(level=0),
            )
        else:
            # 处理动态变量 <converter:variable>
            converter = self._converters[data["converter"] or "default"]
            regex = converter.regex
            yield RulePart(
                content=regex,
                final=pos >= end,
                static=False,
                suffixed=False,
                weight=Weighting(level=converter.weight),
            )
```

#### `compile()` 方法

```python
def compile(self, map: Map | None = None) -> None:
    if map is not None:
        self.map = map
    
    self._trace: list[t.Any] | None = []
    self._converters: dict[str, BaseConverter] = {}
    self._parts: list[RulePart] = []
    
    # 1. 解析规则字符串为 RulePart 列表
    self._parts.extend(self._parse_rule(self.rule))
    
    # 2. 编译 URL 构建器 (使用 AST 动态生成代码)
    self._build = self._compile_builder(False).__get__(self, None)
    self._build_unknown = self._compile_builder(True).__get__(self, None)
    
    # 3. 清理临时数据
    self._trace = None
```

### 2.3 状态机构建和匹配过程

#### `State` 数据结构

**文件路径**：`src/werkzeug/routing/matcher.py`

```python
@dataclass
class State:
    dynamic: list[tuple[RulePart, State]] = field(default_factory=list)
    rules: list[Rule] = field(default_factory=list)
    static: dict[str, State] = field(default_factory=dict)
```

#### `StateMachineMatcher.add()` 构建状态机

```python
def add(self, rule: Rule) -> None:
    state = self._root
    
    for part in rule._parts:
        if part.static:
            # 静态部分：使用字典映射实现 O(1) 查找
            state.static.setdefault(part.content, State())
            state = state.static[part.content]
        else:
            # 动态部分：创建新状态并添加到 dynamic 列表
            for test_part, new_state in state.dynamic:
                if test_part.content == part.content:
                    state = new_state
                    break
            else:
                new_state = State()
                state.dynamic.append((part, new_state))
                state = new_state
    
    # 将规则添加到最终状态
    state.rules.append(rule)
    self._rules[rule.rule] = rule
```

#### `StateMachineMatcher.match()` 匹配算法

```python
def match(self, domain: str, path: str, method: str, websocket: bool) -> tuple[Rule, ...]:
    parts = self._split_path(path)
    
    def _match(state: State, parts: list[str], values: list[str]) -> tuple[Rule, ...]:
        if not parts:
            # 路径匹配完成，返回符合条件的规则
            return tuple(
                r for r in state.rules
                if r.suitable_for(method, websocket)
            )
        
        part = parts[0]
        result: list[Rule] = []
        
        # 1. 优先静态转移：O(1) 字典查找
        if part in state.static:
            rv = _match(state.static[part], parts[1:], values)
            result.extend(rv)
        
        # 2. 动态正则匹配：深度优先搜索
        target = "/".join(parts)
        for test_part, new_state in state.dynamic:
            match = re.compile(test_part.content).match(target)
            if match is not None:
                end = match.end()
                groups = list(match.groups())
                
                if end == len(target):
                    remaining_parts = []
                elif target[end] == "/":
                    remaining_parts = parts[parts.index(target[end+1:])]
                
                rv = _match(new_state, remaining_parts, values + groups)
                result.extend(rv)
        
        return tuple(result)
    
    return _match(self._root, parts, [])
```

---

## 问题3：`LocalStack` 和 `LocalProxy` 实现原理

### 3.1 基于 `ContextVar` 的上下文隔离

#### `Local` 类实现

**文件路径**：`src/werkzeug/local.py`

```python
from contextvars import ContextVar

class Local:
    __slots__ = ("_storage",)
    
    def __init__(self, context_var: ContextVar[dict[str, t.Any]] | None = None):
        if context_var is None:
            context_var = ContextVar(f"werkzeug.Local<{id(self)}>")
        self._storage: ContextVar[dict[str, t.Any]] = context_var
    
    def _get__storage(self) -> dict[str, t.Any]:
        try:
            return self._storage.get()
        except LookupError:
            storage: dict[str, t.Any] = {}
            self._storage.set(storage)
            return storage
    
    def __getattr__(self, name: str) -> t.Any:
        values = self._get__storage()
        try:
            return values[name]
        except KeyError:
            raise AttributeError(name)
    
    def __setattr__(self, name: str, value: t.Any) -> None:
        if name == "_storage":
            object.__setattr__(self, name, value)
        else:
            values = self._get__storage()
            values[name] = value
```

**核心机制**：
- 使用 `ContextVar` 作为底层存储，天然支持线程和协程隔离
- `_get__storage()` 获取当前上下文的存储字典
- 通过 `__getattr__` 和 `__setattr__` 实现属性访问
- 每个上下文（线程/协程）有独立的存储字典

#### `LocalStack` 类实现

**文件路径**：`src/werkzeug/local.py`

```python
class LocalStack(t.Generic[T]):
    __slots__ = ("_storage",)
    
    def __init__(self, context_var: ContextVar[list[T]] | None = None):
        if context_var is None:
            context_var = ContextVar(f"werkzeug.LocalStack<{id(self)}>")
        self._storage: ContextVar[list[T]] = context_var
    
    def _get__storage(self) -> list[T]:
        try:
            return self._storage.get()
        except LookupError:
            storage: list[T] = []
            self._storage.set(storage)
            return storage
    
    def push(self, obj: T) -> None:
        """Push a new item to the stack."""
        self._get__storage().append(obj)
    
    def pop(self) -> T | None:
        """Remove the topmost item from the stack."""
        storage = self._get__storage()
        if storage:
            return storage.pop()
        return None
    
    @property
    def top(self) -> T | None:
        """The topmost item on the stack."""
        storage = self._get__storage()
        if storage:
            return storage[-1]
        return None
```

**核心机制**：
- 使用 `ContextVar[list[T]]` 存储栈结构
- 每个上下文有独立的栈实例
- `push()`/`pop()` 操作当前上下文的栈
- Flask 使用 `LocalStack` 存储请求上下文和应用上下文

### 3.2 `LocalProxy` 魔术方法透明转发

#### `_ProxyLookup` 描述符

**文件路径**：`src/werkzeug/local.py`

```python
class _ProxyLookup:
    __slots__ = ("__wrapped__",)
    
    def __init__(self, f: t.Callable[..., t.Any]) -> None:
        self.__wrapped__ = f
    
    def __get__(self, instance: LocalProxy[t.Any], owner: type | None = None) -> t.Any:
        if instance is None:
            return self
        
        obj = instance._get_current_object()
        return self.__wrapped__(obj)
```

**描述符协议原理**：
- `_ProxyLookup` 实现了 `__get__` 方法，是一个非数据描述符
- 当访问 `LocalProxy` 实例的魔术方法时，触发 `__get__`
- `__get__` 先获取当前实际对象 `obj = instance._get_current_object()`
- 然后调用被包装的 `operator` 函数作用于实际对象

#### `LocalProxy` 类实现

```python
class LocalProxy(t.Generic[T]):
    __slots__ = ("__wrapped__", "__dict__")
    
    def __init__(
        self,
        local: Local | LocalStack[t.Any] | t.Callable[[], T],
        name: str | None = None,
    ) -> None:
        if isinstance(local, Local):
            if name is None:
                raise TypeError("name is required if local is used")
            def _get_current_object() -> T:
                return getattr(local, name)
        elif isinstance(local, LocalStack):
            def _get_current_object() -> T:
                obj = local.top
                if obj is None:
                    raise RuntimeError("object is not bound")
                return obj
        else:
            _get_current_object = local
        
        self.__wrapped__ = _get_current_object
    
    def _get_current_object(self) -> T:
        return self.__wrapped__()
    
    # 所有魔术方法通过 _ProxyLookup + operator 模块转发
    __getattr__ = _ProxyLookup(getattr)
    __setattr__ = _ProxyLookup(setattr)
    __delattr__ = _ProxyLookup(delattr)
    
    __str__ = _ProxyLookup(str)
    __repr__ = _ProxyLookup(repr)
    __bytes__ = _ProxyLookup(bytes)
    __format__ = _ProxyLookup(format)
    
    __lt__ = _ProxyLookup(operator.lt)
    __le__ = _ProxyLookup(operator.le)
    __eq__ = _ProxyLookup(operator.eq)
    __ne__ = _ProxyLookup(operator.ne)
    __gt__ = _ProxyLookup(operator.gt)
    __ge__ = _ProxyLookup(operator.ge)
    
    __add__ = _ProxyLookup(operator.add)
    __sub__ = _ProxyLookup(operator.sub)
    __mul__ = _ProxyLookup(operator.mul)
    __truediv__ = _ProxyLookup(operator.truediv)
    __floordiv__ = _ProxyLookup(operator.floordiv)
    
    __getitem__ = _ProxyLookup(operator.getitem)
    __setitem__ = _ProxyLookup(operator.setitem)
    __delitem__ = _ProxyLookup(operator.delitem)
    
    __call__ = _ProxyLookup(lambda obj, *args, **kwargs: obj(*args, **kwargs))
```

### 3.3 Flask 请求上下文机制

#### Flask 中的上下文栈

```python
# Flask 内部的上下文定义
_request_ctx_stack = LocalStack["RequestContext"]()
_app_ctx_stack = LocalStack["AppContext"]()

# 常用代理对象
current_app = LocalProxy(_find_app)
request = LocalProxy(partial(_lookup_req_object, "request"))
session = LocalProxy(partial(_lookup_req_object, "session"))
g = LocalProxy(partial(_lookup_app_object, "g"))
```

#### 请求上下文入栈流程

```
Flask.wsgi_app()
    │
    └─► RequestContext.push()
          │
          ├─► AppContext.push() (如果需要)
          │     └─► _app_ctx_stack.push(app_ctx)
          │
          └─► _request_ctx_stack.push(req_ctx)
                │
                └─► LocalProxy 现在可以访问 request/session
```

**关键优势**：
1. **线程安全**：每个请求在独立线程中处理，`ContextVar` 保证数据隔离
2. **协程友好**：`ContextVar` 原生支持 asyncio 协程上下文
3. **透明访问**：`LocalProxy` 让用户无需关心栈的存在，直接使用 `request` 对象
4. **动态解析**：每次访问代理对象时才解析实际对象，支持上下文切换
