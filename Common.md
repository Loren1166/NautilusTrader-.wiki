# Common  通用
The common subpackage provides generic/common parts for assembling the frameworks various components.  # 通用子包提供通用/公共部件，用于组装框架的各种组件。

More domain specific concepts are introduced above the core base layer. The ID cache is implemented, a base Clock with Test and Live implementations which can control many Timer instances.  # 核心基础层之上引入了更多特定领域的通用概念。实现了 ID 缓存，一个具有测试和实时实现的基本时钟，可以控制许多计时器实例。

Trading domain specific components for generating Order and Identifier objects, common logging components, a high performance Queue and UUID4 factory.  # 用于生成订单和标识符对象的交易领域特定组件、通用日志记录组件、高性能队列和 UUID4 工厂。

## class Environment  环境

```python
class Environment(Enum):
    """
    Represents the environment context for a Nautilus system.

    表示 Nautilus 系统的环境上下文。
    """
    BACKTEST = 'backtest'
    SANDBOX = 'sandbox'
    LIVE = 'live'
```


> The Actor class allows traders to implement their own customized components.
>
> Actor 类允许交易者实现他们自己的自定义组件。

> A user can inherit from Actor and optionally override any of the “on” named event handler methods. The class is not entirely initialized in a stand-alone way, the intended usage is to pass actors to a Trader so that they can be fully “wired” into the platform. Exceptions will be raised if an Actor attempts to operate without a managing Trader instance.
>
> 用户可以从 Actor 继承，并可以选择覆盖任何以“on”命名的事件处理程序方法。该类不是以独立的方式完全初始化的，预期的用法是将 actor 传递给 Trader，以便它们可以完全“连接”到平台。如果 Actor 尝试在没有管理 Trader 实例的情况下运行，则会引发异常。


## class Actor  执行器
Bases: Component

```python
class Actor(Component):
    """
    The base class for all actor components.

    所有执行器组件的基类。

    Parameters:
    参数：
        config (ActorConfig , optional) – The actor configuration.
        config (ActorConfig，可选) - 执行器配置。

    Raises: TypeError – If config is not of type ActorConfig.
    引发：TypeError - 如果 config 的类型不是 ActorConfig。

    Warning:
        This class should not be used directly, but through a concrete subclass.
        此类不应直接使用，而应通过具体的子类使用。
        Do not call components such as clock and logger in the __init__ prior to registration.
        不要在注册之前的 __init__ 中调用组件，例如时钟和记录器。
    """
    def __init__(self, config: ActorConfig | None = None):
        ...
```

### Properties  属性

```python
    @property
    def cache(self) :
        """
        The read-only cache for the actor.

        执行器的只读缓存。

        Returns:
            CacheFacade
        """
        ...

    @property
    def clock(self):
        """
        The actors clock.

        执行器的时钟。

        Returns:
            Clock
        """
        ...

    @property
    def config(self):
        """
        The actors configuration.

        执行器的配置。

        Returns:
            NautilusConfig
        """
        ...

    @property
    def id(self) -> ComponentId:
        """
        The components ID.

        组件 ID。

        Returns:
            ComponentId
        """
        ...
    
    @property
    def is_degraded(self) -> bool:
        """
        bool

        Return whether the current component state is DEGRADED.

        返回当前组件状态是否为 DEGRADED。

        Returns:
            bool
        """
        ...

    @property
    def is_disposed(self) -> bool:
        """
        bool

        Return whether the current component state is DISPOSED.

        返回当前组件状态是否为 DISPOSED。

        Returns:
            bool
        """
        ...

    @property
    def is_faulted(self) -> bool:
        """
        bool

        Return whether the current component state is FAULTED.

        返回当前组件状态是否为 FAULTED。

        Returns:
            bool
        """
        ...

    @property
    def is_initialized(self) -> bool:
        """
        bool

        Return whether the component has been initialized (component.state >= INITIALIZED).

        返回组件是否已初始化 (component.state >= INITIALIZED)。

        Returns:
            bool
        """
        ...

    @property
    def is_running(self) -> bool:
        """
        bool

        Return whether the current component state is RUNNING.

        返回当前组件状态是否为 RUNNING。

        Returns:
            bool
        """
        ...

    @property
    def is_stopped(self) -> bool:
        """
        bool

        Return whether the current component state is STOPPED.

        返回当前组件状态是否为 STOPPED。

        Returns:
            bool
        """
        ...

    @property
    def log(self) :
        """
        The actors logger.

        执行器的日志记录器。

        Returns:
            Logger
        """
        ...

    @property
    def msgbus(self):
        """
        The message bus for the actor (if registered).

        执行器的消息总线（如果已注册）。

        Returns:
            MessageBus or None
        """
        ...

    @property
    def portfolio(self):
        """
        The read-only portfolio for the actor.

        执行器的只读投资组合。

        Returns:
            PortfolioFacade
        """
        ...

    @property
    def registered_indicators(self):
        """
        Return the registered indicators for the strategy.

        返回策略的已注册指标。

        Return type: list[Indicator]
        """
        ...
    
    @property
    def state(self) -> ComponentState:
        """
        ComponentState

        Return the components current state.

        返回组件的当前状态。

        Return type: ComponentState
        Type: Component.state
        """
        ...

    @property
    def trader_id(self):
        """
        The trader ID associated with the component.

        与组件关联的交易者 ID。

        Returns:
            TraderId
        """
        ...

    @property
    def type(self):
        """
        The components type.

        组件类型。

        Returns:
            type
        """
        ...

```

### Methods 方法

```python
    def active_task_ids(self) -> list:
        """
        Return the active task identifiers.

        返回活动的 task 标识符。

        Return type: list[TaskId]
        """
        ...

    def add_synthetic(self, synthetic: SyntheticInstrument) -> void:
        """
        Add the created synthetic instrument to the cache.

        将创建的合成交易品种添加到缓存中。

        Parameters: synthetic (SyntheticInstrument) – The synthetic instrument to add to the cache.
        参数：synthetic (SyntheticInstrument) - 要添加到缓存中的合成交易品种。
        Raises: KeyError – If synthetic is already in the cache.
        引发：KeyError - 如果合成交易品种已存在于缓存中。
        """
        ...
    
    def cancel_all_tasks(self) -> void:
        """
        Cancel all queued and active tasks.

        取消所有排队和活动的 task。
        """
        ...
    
    def cancel_task(self, task_id: TaskId) -> void:
        """
        Cancel the task with the given task_id (if queued or active).

        取消具有给定 task_id 的任务（如果已排队或活动）。

        If the task is not found then a warning is logged.

        如果未找到任务，则会记录警告。

        Parameters: task_id (TaskId) – The task identifier.
        参数：task_id (TaskId) – 任务标识符。
        """
        ...
    
    def degrade(self) -> void:
        """
        Degrade the component.

        While executing on_degrade() any exception will be logged and reraised, then the component will remain in a DEGRADING state.

        警告：
            不要覆盖。

        If the component is not in a valid state from which to execute this method, then the component state will not change, and an error will be logged.

        如果组件未处于可执行此方法的有效状态，则组件状态将不会更改，并且将记录错误。
        """
        ...
    
    def deregister_warning_event(self,  event) -> void:
        """
        Deregister the given event type from warning log levels.

        从警告日志级别取消注册给定的事件类型。

        Parameters: event (type) – The event class to deregister.
        参数：event (type) - 要取消注册的事件类。
        """
        ...
    
    def dispose(self) -> void:
        """
        Dispose of the component.

        While executing on_dispose() any exception will be logged and reraised, then the component will remain in a DISPOSING state.

        警告：
            不要覆盖。

        If the component is not in a valid state from which to execute this method, then the component state will not change, and an error will be logged.

        如果组件未处于可执行此方法的有效状态，则组件状态将不会更改，并且将记录错误。
        """
        ...
    
    def fault(self) -> void:
        """
        Fault the component.

        Calling this method multiple times has the same effect as calling it once (it is idempotent). Once called, it cannot be reversed, and no other methods should be called on this instance.

        While executing on_fault() any exception will be logged and reraised, then the component will remain in a FAULTING state.

        警告：
            不要覆盖。

        If the component is not in a valid state from which to execute this method, then the component state will not change, and an error will be logged.

        如果组件未处于可执行此方法的有效状态，则组件状态将不会更改，并且将记录错误。
        """
        ...

    @classmethod
    def fully_qualified_name(cls) -> str:
        """
        Return the fully qualified name for the components class.

        返回组件类的完全限定名称。

        Return type: str
        """
        ...

    def handle_bar(self, bar: Bar) -> void:
        """
        Handle the given bar data.

        处理给定的 bar 数据。

        If state is RUNNING then passes to on_bar.

        如果状态为 RUNNING，则传递给 on_bar。

        Parameters: bar (Bar) – The bar received.
        参数：bar (Bar) - 接收到的 bar。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...
    
    def handle_bars(self, bars: list) -> void:
        """
        Handle the given historical bar data by handling each bar individually.

        通过单独处理每个 bar 来处理给定的历史 bar 数据。

        Parameters: bars (list [Bar ]) – The bars to handle.
        参数：bars (list [Bar ]) - 要处理的 bar。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...
    
    def handle_data(self, data: Data) -> void:
        """
        Handle the given data.

        处理给定的数据。

        If state is RUNNING then passes to on_data.

        如果状态为 RUNNING，则传递给 on_data。

        Parameters: data (Data) – The data received.
        参数：data (Data) - 接收到的数据。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_event(self, event: Event) -> void:
        """
        Handle the given event.

        处理给定的事件。

        If state is RUNNING then passes to on_event.

        如果状态为 RUNNING，则传递给 on_event。

        Parameters: event (Event) – The event received.
        参数：event (Event) - 接收到的事件。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_historical_data(self, data) -> void:
        """
        Handle the given historical data.

        处理给定的历史数据。

        Parameters: data (Data) – The historical data received.
        参数：data (Data) - 接收到的历史数据。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_instrument(self, instrument: Instrument) -> void:
        """
        Handle the given instrument.

        处理给定的Instrument。

        Passes to on_instrument if state is RUNNING.

        如果状态为 RUNNING，则传递给 on_instrument。

        Parameters: instrument (Instrument) – The instrument received.
        参数：instrument (Instrument) - 接收到的Instrument。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_instrument_close(self, update: InstrumentClose) -> void:
        """
        Handle the given instrument close update.

        处理给定的Instrument关闭更新。

        If state is RUNNING then passes to on_instrument_close.

        如果状态为 RUNNING，则传递给 on_instrument_close。

        Parameters: update (InstrumentClose) – The update received.
        参数：update (InstrumentClose) - 接收到的更新。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_instrument_status(self, data: InstrumentStatus) -> void:
        """
        Handle the given instrument status update.

        处理给定的Instrument状态更新。

        If state is RUNNING then passes to on_instrument_status.

        如果状态为 RUNNING，则传递给 on_instrument_status。

        Parameters: data (InstrumentStatus) – The status update received.
        参数：data (InstrumentStatus) - 接收到的状态更新。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_instruments(self, instruments: list) -> void:
        """
        Handle the given instruments data by handling each instrument individually.

        通过单独处理每个Instrument来处理给定的Instrument数据。

        Parameters: instruments (list [Instrument ]) – The instruments received.
        参数：instruments (list [Instrument ]) - 接收到的Instrument。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_order_book(self, order_book: OrderBook) -> void:
        """
        Handle the given order book.

        处理给定的订单簿。

        Passes to on_order_book if state is RUNNING.

        如果状态为 RUNNING，则传递给 on_order_book。

        Parameters: order_book (OrderBook) – The order book received.
        参数：order_book (OrderBook) - 接收到的订单簿。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_order_book_deltas(self, deltas) -> void:
        """
        Handle the given order book deltas.

        处理给定的订单簿增量。

        Passes to on_order_book_deltas if state is RUNNING. The deltas will be nautilus_pyo3.OrderBookDeltas if the pyo3_conversion flag was set for the subscription.

        如果状态为 RUNNING，则传递给 on_order_book_deltas。如果为订阅设置了 pyo3_conversion 标志，则增量将为 nautilus_pyo3.OrderBookDeltas。

        Parameters: deltas (OrderBookDeltas or nautilus_pyo3.OrderBookDeltas) – The order book deltas received.
        参数：deltas (OrderBookDeltas or nautilus_pyo3.OrderBookDeltas) - 接收到的订单簿增量。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_quote_tick(self, tick: QuoteTick) -> void:
        """
        Handle the given quote tick.

        处理给定的报价 tick。

        If state is RUNNING then passes to on_quote_tick.

        如果状态为 RUNNING，则传递给 on_quote_tick。

        Parameters: tick (QuoteTick) – The tick received.
        参数：tick (QuoteTick) - 接收到的 tick。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_quote_ticks(self, ticks: list) -> void:
        """
        Handle the given historical quote tick data by handling each tick individually.

        通过单独处理每个 tick 来处理给定的历史报价 tick 数据。

        Parameters: ticks (list [QuoteTick ]) – The ticks received.
        参数：ticks (list [QuoteTick ]) - 接收到的 tick。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_trade_tick(self, tick: TradeTick) -> void:
        """
        Handle the given trade tick.

        处理给定的交易 tick。

        If state is RUNNING then passes to on_trade_tick.

        如果状态为 RUNNING，则传递给 on_trade_tick。

        Parameters: tick (TradeTick) – The tick received.
        参数：tick (TradeTick) - 接收到的 tick。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def handle_trade_ticks(self, ticks: list) -> void:
        """
        Handle the given historical trade tick data by handling each tick individually.

        通过单独处理每个 tick 来处理给定的历史交易 tick 数据。

        Parameters: ticks (list [TradeTick ]) – The ticks received.
        参数：ticks (list [TradeTick ]) - 接收到的 tick。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def has_active_tasks(self) -> bool:
        """
        Return a value indicating whether there are any active tasks.

        返回值指示是否有任何活动的 task。

        Return type: bool
        """
        ...

    def has_any_tasks(self) -> bool:
        """
        Return a value indicating whether there are any queued or active tasks.

        返回值指示是否有任何排队或活动的 task。

        Return type: bool
        """
        ...

    def has_pending_requests(self) -> bool:
        """
        Return whether the actor is pending processing for any requests.

        返回 actor 是否正在等待处理任何请求。

        Returns: True if any requests are pending, else False.
        返回值：如果有任何请求正在等待处理，则返回 True，否则返回 False。
        Return type: bool
        """
        ...

    def has_queued_tasks(self) -> bool:
        """
        Return a value indicating whether there are any queued tasks.

        返回值指示是否有任何排队的 task。

        Return type: bool
        """
        ...

    def indicators_initialized(self) -> bool:
        """
        Return a value indicating whether all indicators are initialized.

        返回值指示是否所有指标都已初始化。

        Returns: True if all initialized, else False
        返回值：如果所有指标都已初始化，则返回 True，否则返回 False。
        Return type: bool
        """
        ...

    def is_pending_request(self, request_id: UUID4) -> bool:
        """
        Return whether the request for the given identifier is pending processing.

        返回给定标识符的请求是否正在等待处理。

        Parameters: request_id (UUID4) – The request ID to check.
        参数：request_id (UUID4) - 要检查的请求 ID。

        Returns: True if request is pending, else False.
        返回值：如果请求正在等待处理，则返回 True，否则返回 False。
        Return type: bool
        """
        ...

    def load(self, state: dict) -> void:
        """
        Load the actor/strategy state from the give state dictionary.

        从给定的状态字典加载 actor/strategy 状态。

        Calls on_load and passes the state.

        调用 on_load 并传递状态。

        Parameters: state (dict *[*str , object ]) – The state dictionary.
        参数：state (dict *[*str , object ]) - 状态字典。

        Raises: RuntimeError – If actor/strategy is not registered with a trader.
        引发：RuntimeError - 如果 actor/strategy 未在交易者处注册。

        Warning:
            Exceptions raised will be caught, logged, and reraised.
            引发的异常将被捕获、记录并重新引发。
        """
        ...

    def on_bar(self, bar: Bar) -> void:
        """
        Actions to be performed when running and receives a bar.

        运行时执行的操作以及接收到的 bar。

        Parameters: bar (Bar) – The bar received.
        参数：bar (Bar) - 接收到的 bar。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_data(self, data: Data) -> void:
        """
        Actions to be performed when running and receives data.

        运行时执行的操作以及接收到的数据。

        Parameters: data (Data) – The data received.
        参数：data (Data) - 接收到的数据。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_degrade(self) -> void:
        """
        Actions to be performed on degrade.

        降级时执行的操作。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。

        Should be overridden in the actor implementation.

        应该在 actor 实现中重写。
        """
        ...

    def on_dispose(self) -> void:
        """
        Actions to be performed on dispose.

        释放时执行的操作。

        Cleanup/release any resources used here.

        在此处清理/释放使用的任何资源。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_event(self, event: Event) -> void:
        """
        Actions to be performed running and receives an event.

        运行时执行的操作以及接收到的事件。

        Parameters: event (Event) – The event received.
        参数：event (Event) - 接收到的事件。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_fault(self) -> void:
        """
        Actions to be performed on fault.

        出现故障时执行的操作。

        Cleanup any resources used by the actor here.

        在此处清理 actor 使用的任何资源。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。

        Should be overridden in the actor implementation.

        应该在 actor 实现中重写。
        """
        ...

    def on_historical_data(self, data) -> void:
        """
        Actions to be performed when running and receives historical data.

        运行时执行的操作以及接收到的历史数据。

        Parameters: data (Data) – The historical data received.
        参数：data (Data) - 接收到的历史数据。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_instrument(self, instrument: Instrument) -> void:
        """
        Actions to be performed when running and receives an instrument.

        运行时执行的操作以及接收到的Instrument。

        Parameters: instrument (Instrument) – The instrument received.
        参数：instrument (Instrument) - 接收到的Instrument。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_instrument_close(self, update: InstrumentClose) -> void:
        """
        Actions to be performed when running and receives an instrument close update.

        运行时执行的操作以及接收到的Instrument关闭更新。

        Parameters: update (InstrumentClose) – The instrument close received.
        参数：update (InstrumentClose) - 接收到的Instrument关闭。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_instrument_status(self, data: InstrumentStatus) -> void:
        """
        Actions to be performed when running and receives an instrument status update.

        运行时执行的操作以及接收到的Instrument状态更新。

        Parameters: data (InstrumentStatus) – The instrument status update received.
        参数：data (InstrumentStatus) - 接收到的Instrument状态更新。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_load(self, state: dict) -> void:
        """
        Actions to be performed when the actor state is loaded.

        加载 actor 状态时执行的操作。

        Saved state values will be contained in the give state dictionary.

        保存的状态值将包含在给定的状态字典中。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_book(self, order_book: OrderBook) -> void:
        """
        Actions to be performed when running and receives an order book.

        运行时执行的操作以及接收到的订单簿。

        Parameters: order_book (OrderBook) – The order book received.
        参数：order_book (OrderBook) - 接收到的订单簿。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_book_deltas(self, deltas) -> void:
        """
        Actions to be performed when running and receives order book deltas.

        运行时执行的操作以及接收到的订单簿增量。

        Parameters: deltas (OrderBookDeltas or nautilus_pyo3.OrderBookDeltas) – The order book deltas received.
        参数：deltas (OrderBookDeltas or nautilus_pyo3.OrderBookDeltas) - 接收到的订单簿增量。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_quote_tick(self, tick: QuoteTick) -> void:
        """
        Actions to be performed when running and receives a quote tick.

        运行时执行的操作以及接收到的报价 tick。

        Parameters: tick (QuoteTick) – The tick received.
        参数：tick (QuoteTick) - 接收到的 tick。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_reset(self) -> void:
        """
        Actions to be performed on reset.

        重置时执行的操作。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。

        Should be overridden in a user implementation.

        应该在用户实现中重写。
        """
        ...

    def on_resume(self) -> void:
        """
        Actions to be performed on resume.

        恢复时执行的操作。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_save(self) -> dict:
        """
        Actions to be performed when the actor state is saved.

        保存 actor 状态时执行的操作。

        Create and return a state dictionary of values to be saved.

        创建并返回要保存的值的状态字典。

        Returns: The strategy state dictionary.
        返回值：策略状态字典。
        Return type: dict[str, bytes]

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_start(self) -> void:
        """
        Actions to be performed on start.

        启动时执行的操作。

        The intent is that this method is called once per trading ‘run’, when initially starting.

        其目的是在每次交易“运行”开始时调用此方法一次。

        It is recommended to subscribe/request for data here.

        建议在此处订阅/请求数据。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。

        Should be overridden in a user implementation.

        应该在用户实现中重写。
        """
        ...

    def on_stop(self) -> void:
        """
        Actions to be performed on stop.

        停止时执行的操作。

        The intent is that this method is called to pause, or when done for day.

        其目的是在暂停时或当天完成后调用此方法。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。

        Should be overridden in a user implementation.

        应该在用户实现中重写。
        """
        ...

    def on_trade_tick(self, tick: TradeTick) -> void:
        """
        Actions to be performed when running and receives a trade tick.

        运行时执行的操作以及接收到的交易 tick。

        Parameters: tick (TradeTick) – The tick received.
        参数：tick (TradeTick) - 接收到的 tick。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def pending_requests(self) -> set:
        """
        Return the request IDs which are currently pending processing.

        返回当前正在等待处理的请求 ID。

        Return type: set[UUID4]
        """
        ...
    
    def publish_data(self, data_type: DataType, data: Data) -> void:
        """
        Publish the given data to the message bus.

        将给定的数据发布到消息总线。

        Parameters:
        参数：
            data_type (DataType) – The data type being published.
            data_type (DataType) - 正在发布的数据类型。
            data (Data) – The data to publish.
            data (Data) - 要发布的数据。
        """
        ...

    def publish_signal(self, name: str, value, ts_event: int=0) -> void:
        """
        Publish the given value as a signal to the message bus.

        将给定的值作为信号发布到消息总线。

        Parameters:
        参数：
            name (str) – The name of the signal being published. The signal name is case-insensitive and will be capitalized (e.g., ‘example’ becomes ‘SignalExample’).
            name (str) - 正在发布的信号的名称。信号名称不区分大小写，并且将大写（例如，“example”变为“SignalExample”）。
            value (object) – The signal data to publish.
            value (object) - 要发布的信号数据。
            ts_event (uint64_t , optional) – UNIX timestamp (nanoseconds) when the signal event occurred. If None then will timestamp current time.
            ts_event (uint64_t，可选) - 信号事件发生时的 UNIX 时间戳（纳秒）。如果为 None，则将使用当前时间作为时间戳。
        """
        ...

    def queue_for_executor(self, func: Callable, args: tuple=None, kwargs: dict=None):
        """
        Queues the callable func to be executed as fn(*args, **kwargs) sequentially.

        将可调用函数 func 排队，以便按顺序执行为 fn(*args, **kwargs)。

        Parameters:
        参数：
            func (Callable) – The function to be executed.
            func (Callable) - 要执行的函数。
            args (positional arguments) – The positional arguments for the call to func.
            args（位置参数) - 对 func 的调用的位置参数。
            kwargs (arbitrary keyword arguments) – The keyword arguments for the call to func.
            kwargs（任意关键字参数) - 对 func 的调用的关键字参数。

        Raises: TypeError – If func is not of type Callable.
        引发：TypeError - 如果 func 的类型不是 Callable。
        """
        ...

    def queued_task_ids(self) -> list:
        """
        Return the queued task identifiers.

        返回排队的 task 标识符。

        Return type: list[TaskId]
        """
        ...
    
    def register_base(self, portfolio: PortfolioFacade, msgbus: MessageBus, cache: CacheFacade, clock: Clock) -> void:
        """
        Register with a trader.

        向交易者注册。

        Parameters:
        参数：
            portfolio (PortfolioFacade) – The read-only portfolio for the actor.
            portfolio (PortfolioFacade) - actor 的只读投资组合。
            msgbus (MessageBus) – The message bus for the actor.
            msgbus (MessageBus) - actor 的消息总线。
            cache (CacheFacade) – The read-only cache for the actor.
            cache (CacheFacade) - actor 的只读缓存。
            clock (Clock) – The clock for the actor.
            clock (Clock) - actor 的时钟。

        Warning:
            System method (not intended to be called by user code).
            系统方法（不打算由用户代码调用）。
        """
        ...

    def register_executor(self, loop, executor: Executor) -> void:
        """
        Register the given Executor for the actor.

        为 actor 注册给定的 Executor。

        Parameters:
        参数：
            loop (asyncio.AsbtractEventLoop) – The event loop of the application.
```python
           loop (asyncio.AsbtractEventLoop) - 应用程序的事件循环。
            executor (concurrent.futures.Executor) – The executor to register.
            executor (concurrent.futures.Executor) - 要注册的执行器。

        Raises: TypeError – If executor is not of type concurrent.futures.Executor
        引发：TypeError - 如果 executor 的类型不是 concurrent.futures.Executor。
        """
        ...

    def register_indicator_for_bars(self, bar_type: BarType, indicator: Indicator) -> void:
        """
        Register the given indicator with the actor/strategy to receive bar data for the given bar type.

        向 actor/strategy 注册给定的指标，以便接收给定 bar 类型的 bar 数据。

        Parameters:
        参数：
            bar_type (BarType) – The bar type for bar updates.
            bar_type (BarType) - bar 更新的 bar 类型。
            indicator (Indicator) – The indicator to register.
            indicator (Indicator) - 要注册的指标。
        """
        ...

    def register_indicator_for_quote_ticks(self, instrument_id: InstrumentId, indicator: Indicator) -> void:
        """
        Register the given indicator with the actor/strategy to receive quote tick data for the given instrument ID.

        向 actor/strategy 注册给定的指标，以便接收给定Instrument ID 的报价 tick 数据。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The instrument ID for tick updates.
            instrument_id (InstrumentId) - tick 更新的Instrument ID。
            indicator (Indicator) – The indicator to register.
            indicator (Indicator) - 要注册的指标。
        """
        ...

    def register_indicator_for_trade_ticks(self, instrument_id: InstrumentId, indicator) -> void:
        """
        Register the given indicator with the actor/strategy to receive trade tick data for the given instrument ID.

        向 actor/strategy 注册给定的指标，以便接收给定Instrument ID 的交易 tick 数据。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The instrument ID for tick updates.
            instrument_id (InstrumentId) - tick 更新的Instrument ID。
            indicator (indicator) – The indicator to register.
            indicator (indicator) - 要注册的指标。
        """
        ...

    def register_warning_event(self,  event) -> void:
        """
        Register the given event type for warning log levels.

        为警告日志级别注册给定的事件类型。

        Parameters: event (type) – The event class to register.
        参数：event (type) - 要注册的事件类。
        """
        ...

    def request_bars(self, bar_type: BarType, start: datetime=None, end: datetime=None, client_id: ClientId=None, callback=None) -> UUID4:
        """
        Request historical Bar data.

        请求历史 Bar 数据。

        If end is None then will request up to the most recent data.

        如果 end 为 None，则将请求最多到最新数据。

        Parameters:
        参数：
            bar_type (BarType) – The bar type for the request.
            bar_type (BarType) - 请求的 bar 类型。
            start (datetime , optional) – The start datetime (UTC) of request time range (inclusive).
            start (datetime，可选) - 请求时间范围的开始日期时间（UTC）（含）。
            end (datetime , optional) – The end datetime (UTC) of request time range. The inclusiveness depends on individual data client implementation.
            end (datetime，可选) - 请求时间范围的结束日期时间（UTC）。包含性取决于各个数据客户端的实现。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
            callback (Callable [ [UUID4 ] , None ] , optional) – The registered callback, to be called with the request ID when the response has completed processing.
            callback (Callable [ [UUID4 ] , None ]，可选) - 注册的回调函数，当响应完成处理时，将使用请求 ID 调用该回调函数。

        Returns: The request_id for the request.
        返回值：请求的 request_id。
        Return type: UUID4

        Raises:
        引发：
            ValueError – If start and end are not None and start is >= end.
            ValueError - 如果 start 和 end 不为 None 并且 start >= end。
            TypeError – If callback is not None and not of type Callable.
            TypeError - 如果 callback 不为 None 并且类型不是 Callable。
        """
        ...

    def request_data(self, data_type: DataType, client_id: ClientId, callback=None) -> UUID4:
        """
        Request custom data for the given data type from the given data client.

        从给定的数据客户端请求给定数据类型的自定义数据。

        Parameters:
        参数：
            data_type (DataType) – The data type for the request.
            data_type (DataType) - 请求的数据类型。
            client_id (ClientId) – The data client ID.
            client_id (ClientId) - 数据客户端 ID。
            callback (Callable [ [UUID4 ] , None ] , optional) – The registered callback, to be called with the request ID when the response has completed processing.
            callback (Callable [ [UUID4 ] , None ]，可选) - 注册的回调函数，当响应完成处理时，将使用请求 ID 调用该回调函数。

        Returns: The request_id for the request.
        返回值：请求的 request_id。
        Return type: UUID4

        Raises: TypeError – If callback is not None and not of type Callable.
        引发：TypeError - 如果 callback 不为 None 并且类型不是 Callable。
        """
        ...

    def request_instrument(self, instrument_id: InstrumentId, start: datetime=None, end: datetime=None, client_id: ClientId=None, callback=None) -> UUID4:
        """
        Request Instrument data for the given instrument ID.

        请求给定Instrument ID 的Instrument数据。

        If end is None then will request up to the most recent data.

        如果 end 为 None，则将请求最多到最新数据。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The instrument ID for the request.
            instrument_id (InstrumentId) - 请求的Instrument ID。
            start (datetime , optional) – The start datetime (UTC) of request time range (inclusive).
            start (datetime，可选) - 请求时间范围的开始日期时间（UTC）（含）。
            end (datetime , optional) – The end datetime (UTC) of request time range. The inclusiveness depends on individual data client implementation.
            end (datetime，可选) - 请求时间范围的结束日期时间（UTC）。包含性取决于各个数据客户端的实现。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
            callback (Callable [ [UUID4 ] , None ] , optional) – The registered callback, to be called with the request ID when the response has completed processing.
            callback (Callable [ [UUID4 ] , None ]，可选) - 注册的回调函数，当响应完成处理时，将使用请求 ID 调用该回调函数。

        Returns: The request_id for the request.
        返回值：请求的 request_id。
        Return type: UUID4

        Raises:
        引发：
            ValueError – If start and end are not None and start is >= end.
            ValueError - 如果 start 和 end 不为 None 并且 start >= end。
            TypeError – If callback is not None and not of type Callable.
            TypeError - 如果 callback 不为 None 并且类型不是 Callable。
        """
        ...

    def request_instruments(self, venue: Venue, start: datetime=None, end: datetime=None, client_id: ClientId=None, callback=None) -> UUID4:
        """
        Request all Instrument data for the given venue.

        请求给定平台的所有Instrument数据。

        If end is None then will request up to the most recent data.

        如果 end 为 None，则将请求最多到最新数据。

        Parameters:
        参数：
            venue (Venue) – The venue for the request.
            venue (Venue) - 请求的平台。
            start (datetime , optional) – The start datetime (UTC) of request time range (inclusive).
            start (datetime，可选) - 请求时间范围的开始日期时间（UTC）（含）。
            end (datetime , optional) – The end datetime (UTC) of request time range. The inclusiveness depends on individual data client implementation.
            end (datetime，可选) - 请求时间范围的结束日期时间（UTC）。包含性取决于各个数据客户端的实现。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
            callback (Callable [ [UUID4 ] , None ] , optional) – The registered callback, to be called with the request ID when the response has completed processing.
            callback (Callable [ [UUID4 ] , None ]，可选) - 注册的回调函数，当响应完成处理时，将使用请求 ID 调用该回调函数。

        Returns: The request_id for the request.
        返回值：请求的 request_id。
        Return type: UUID4

        Raises:
        引发：
            ValueError – If start and end are not None and start is >= end.
            ValueError - 如果 start 和 end 不为 None 并且 start >= end。
            TypeError – If callback is not None and not of type Callable.
            TypeError - 如果 callback 不为 None 并且类型不是 Callable。
        """
        ...

    def request_order_book_snapshot(self, instrument_id: InstrumentId, limit: int, client_id: ClientId=None, callback=None) -> UUID4:
        """
        Request an order book snapshot.

        请求订单簿快照。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The instrument ID for the order book snapshot request.
            instrument_id (InstrumentId) - 订单簿快照请求的Instrument ID。
            limit (int , optional) – The limit on the depth of the order book snapshot (default is None).
            limit (int，可选) - 订单簿快照深度的限制（默认为 None）。
            client_id (ClientId , optional) – The specific client ID for the command. If None, it will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
            callback (Callable [ [UUID4 ] , None ] , optional) – The registered callback, to be called with the request ID when the response has completed processing.
            callback (Callable [ [UUID4 ] , None ]，可选) - 注册的回调函数，当响应完成处理时，将使用请求 ID 调用该回调函数。

        Returns: The request_id for the request.
        返回值：请求的 request_id。
        Return type: UUID4

        Raises:
        引发：
            ValueError – If the instrument_id is None.
            ValueError - 如果 instrument_id 为 None。
            TypeError – If callback is not None and not of type Callable.
            TypeError - 如果 callback 不为 None 并且类型不是 Callable。
        """
        ...

    def request_quote_ticks(self, instrument_id: InstrumentId, start: datetime=None, end: datetime=None, client_id: ClientId=None, callback=None) -> UUID4:
        """
        Request historical QuoteTick data.

        请求历史报价 Tick 数据。

        If end is None then will request up to the most recent data.

        如果 end 为 None，则将请求最多到最新数据。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The tick instrument ID for the request.
            instrument_id (InstrumentId) - 请求的 tick Instrument ID。
            start (datetime , optional) – The start datetime (UTC) of request time range (inclusive).
            start (datetime，可选) - 请求时间范围的开始日期时间（UTC）（含）。
            end (datetime , optional) – The end datetime (UTC) of request time range. The inclusiveness depends on individual data client implementation.
            end (datetime，可选) - 请求时间范围的结束日期时间（UTC）。包含性取决于各个数据客户端的实现。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
            callback (Callable [ [UUID4 ] , None ] , optional) – The registered callback, to be called with the request ID when the response has completed processing.
            callback (Callable [ [UUID4 ] , None ]，可选) - 注册的回调函数，当响应完成处理时，将使用请求 ID 调用该回调函数。

        Returns: The request_id for the request.
        返回值：请求的 request_id。
        Return type: UUID4

        Raises:
        引发：
            ValueError – If start and end are not None and start is >= end.
            ValueError - 如果 start 和 end 不为 None 并且 start >= end。
            TypeError – If callback is not None and not of type Callable.
            TypeError - 如果 callback 不为 None 并且类型不是 Callable。
        """
        ...

    def request_trade_ticks(self, instrument_id: InstrumentId, start: datetime=None, end: datetime=None, client_id: ClientId=None, callback=None) -> UUID4:
        """
        Request historical TradeTick data.

        请求历史交易 Tick 数据。

        If end is None then will request up to the most recent data.

        如果 end 为 None，则将请求最多到最新数据。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The tick instrument ID for the request.
            instrument_id (InstrumentId) - 请求的 tick Instrument ID。
            start (datetime , optional) – The start datetime (UTC) of request time range (inclusive).
            start (datetime，可选) - 请求时间范围的开始日期时间（UTC）（含）。
            end (datetime , optional) – The end datetime (UTC) of request time range. The inclusiveness depends on individual data client implementation.
            end (datetime，可选) - 请求时间范围的结束日期时间（UTC）。包含性取决于各个数据客户端的实现。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
            callback (Callable [ [UUID4 ] , None ] , optional) – The registered callback, to be called with the request ID when the response has completed processing.
            callback (Callable [ [UUID4 ] , None ]，可选) - 注册的回调函数，当响应完成处理时，将使用请求 ID 调用该回调函数。

        Returns: The request_id for the request.
        返回值：请求的 request_id。
        Return type: UUID4

        Raises:
        引发：
            ValueError – If start and end are not None and start is >= end.
            ValueError - 如果 start 和 end 不为 None 并且 start >= end。
            TypeError – If callback is not None and not of type Callable.
            TypeError - 如果 callback 不为 None 并且类型不是 Callable。
        """
        ...

    def reset(self) -> void:
        """
        Reset the component.

        All stateful fields are reset to their initial value.

        While executing on_reset() any exception will be logged and reraised, then the component will remain in a RESETTING state.

        警告：
            不要覆盖。

        If the component is not in a valid state from which to execute this method, then the component state will not change, and an error will be logged.

        如果组件未处于可执行此方法的有效状态，则组件状态将不会更改，并且将记录错误。
        """
        ...

    def resume(self) -> void:
        """
        Resume the component.

        While executing on_resume() any exception will be logged and reraised, then the component will remain in a RESUMING state.

        警告：
            不要覆盖。

        If the component is not in a valid state from which to execute this method, then the component state will not change, and an error will be logged.

        如果组件未处于可执行此方法的有效状态，则组件状态将不会更改，并且将记录错误。
        """
        ...

    def run_in_executor(self, func: Callable, args: tuple=None, kwargs: dict=None):
        """
        Schedules the callable func to be executed as fn(*args, **kwargs).

        计划可调用函数 func 以 fn(*args, **kwargs) 的形式执行。

        Parameters:
        参数：
            func (Callable) – The function to be executed.
            func (Callable) - 要执行的函数。
            args (positional arguments) – The positional arguments for the call to func.
            args（位置参数) - 对 func 的调用的位置参数。
            kwargs (arbitrary keyword arguments) – The keyword arguments for the call to func.
            kwargs（任意关键字参数) - 对 func 的调用的关键字参数。

        Returns: The unique task identifier for the execution. This also corresponds to any future objects memory address.
        返回值：执行的唯一 task 标识符。这也对应于任何 future 对象的内存地址。
        Return type: TaskId

        Raises: TypeError – If func is not of type Callable.
        引发：TypeError - 如果 func 的类型不是 Callable。
        """
        ...

    def save(self) -> dict:
        """
        Return the actor/strategy state dictionary to be saved.

        返回要保存的 actor/strategy 状态字典。

        Calls on_save.

        调用 on_save。

        Raises: RuntimeError – If actor/strategy is not registered with a trader.
        引发：RuntimeError - 如果 actor/strategy 未在交易者处注册。

        Warning:
            Exceptions raised will be caught, logged, and reraised.
            引发的异常将被捕获、记录并重新引发。
        """
        ...

    def start(self) -> void:
        """
        Start the component.

        While executing on_start() any exception will be logged and reraised, then the component will remain in a STARTING state.

        警告：
            不要覆盖。

        If the component is not in a valid state from which to execute this method, then the component state will not change, and an error will be logged.

        如果组件未处于可执行此方法的有效状态，则组件状态将不会更改，并且将记录错误。
        """
        ...

    def stop(self) -> void:
        """
        Stop the component.

        While executing on_stop() any exception will be logged and reraised, then the component will remain in a STOPPING state.

        警告：
            不要覆盖。

        If the component is not in a valid state from which to execute this method, then the component state will not change, and an error will be logged.

        如果组件未处于可执行此方法的有效状态，则组件状态将不会更改，并且将记录错误。
        """
        ...

    def subscribe_bars(self, bar_type: BarType, client_id: ClientId=None, await_partial: bool=False) -> void:
        """
        Subscribe to streaming Bar data for the given bar type.

        订阅给定 bar 类型的流式 Bar 数据。

        Parameters:
        参数：
            bar_type (BarType) – The bar type to subscribe to.
            bar_type (BarType) - 要订阅的 bar 类型。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
            await_partial (bool , default False) – If the bar aggregator should await the arrival of a historical partial bar prior to actively aggregating new bars.
            await_partial (bool，默认 False) - bar 聚合器是否应在主动聚合新 bar 之前等待历史部分 bar 的到来。
        """
        ...

    def subscribe_data(self, data_type: DataType, client_id: ClientId=None) -> void:
        """
        Subscribe to data of the given data type.

        订阅给定数据类型的数据。

        Parameters:
        参数：
            data_type (DataType) – The data type to subscribe to.
            data_type (DataType) - 要订阅的数据类型。
            client_id (ClientId , optional) – The data client ID. If supplied then a Subscribe command will be sent to the corresponding data client.
            client_id (ClientId，可选) - 数据客户端 ID。如果提供，则将向相应的数据客户端发送 Subscribe 命令。
        """
        ...

    def subscribe_instrument(self, instrument_id: InstrumentId, client_id: ClientId=None) -> void:
        """
        Subscribe to update Instrument data for the given instrument ID.

        订阅给定Instrument ID 的更新Instrument数据。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The instrument ID for the subscription.
            instrument_id (InstrumentId) - 订阅的Instrument ID。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
        """
        ...

    def subscribe_instrument_close(self, instrument_id: InstrumentId, client_id: ClientId=None) -> void:
        """
        Subscribe to close updates for the given instrument ID.

        订阅给定Instrument ID 的收盘价更新。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The instrument to subscribe to status updates for.
            instrument_id (InstrumentId) - 要订阅状态更新的Instrument。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
        """
        ...

    def subscribe_instrument_status(self, instrument_id: InstrumentId, client_id: ClientId=None) -> void:
        """
        Subscribe to status updates for the given instrument ID.

        订阅给定Instrument ID 的状态更新。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The instrument to subscribe to status updates for.
            instrument_id (InstrumentId) - 要订阅状态更新的Instrument。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
        """
        ...

    def subscribe_instruments(self, venue: Venue, client_id: ClientId=None) -> void:
        """
        Subscribe to update Instrument data for the given venue.

        订阅给定平台的更新Instrument数据。

        Parameters:
        参数：
            venue (Venue) – The venue for the subscription.
            venue (Venue) - 订阅的平台。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从平台推断出来。
        """
        ...

    def subscribe_order_book_at_interval(self, instrument_id: InstrumentId, book_type=BookType.L2_MBP, depth: int=0, interval_ms: int=1000, kwargs: dict=None, client_id: ClientId=None, managed: bool=True) -> void:
        """
        Subscribe to an OrderBook at a specified interval for the given instrument ID.

        以指定的间隔订阅给定Instrument ID 的订单簿。

        The DataEngine will only maintain one order book for each instrument. Because of this - the level, depth and kwargs for the stream will be set as per the last subscription request (this will also affect all subscribers).

        数据引擎将只为每个Instrument维护一个订单簿。因此，流的级别、深度和 kwargs 将根据最后一个订阅请求进行设置（这也会影响所有订阅者）。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The order book instrument ID to subscribe to.
            instrument_id (InstrumentId) - 要订阅的订单簿Instrument ID。
            book_type (BookType {L1_MBP, L2_MBP, L3_MBO}) – The order book type.
            book_type (BookType {L1_MBP, L2_MBP, L3_MBO}) - 订单簿类型。
            depth (int , optional) – The maximum depth for the order book. A depth of 0 is maximum depth.
            depth (int，可选) - 订单簿的最大深度。深度为 0 表示最大深度。
            interval_ms (int) – The order book snapshot interval in milliseconds (must be positive).
            interval_ms (int) - 订单簿快照间隔（以毫秒为单位）（必须为正数）。
            kwargs (dict , optional) – The keyword arguments for exchange specific parameters.
            kwargs (dict，可选) - 交换特定参数的关键字参数。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
            managed (bool , default True) – If an order book should be managed by the data engine based on the subscribed feed.
            managed (bool，默认 True) - 是否应根据订阅的源由数据引擎管理订单簿。

        Raises:
        引发：
            ValueError – If depth is negative (< 0).
            ValueError - 如果 depth 为负数（< 0）。
            ValueError – If interval_ms is not positive (> 0).
            ValueError - 如果 interval_ms 不是正数（> 0）。

        Warning:
            Consider subscribing to order book deltas if you need intervals less than 100 milliseconds.
            如果需要小于 100 毫秒的间隔，请考虑订阅订单簿增量。
        """
        ...

    def subscribe_order_book_deltas(self, instrument_id: InstrumentId, book_type=BookType.L2_MBP, depth: int=0, kwargs: dict=None, client_id: ClientId=None, managed: bool=True, pyo3_conversion: bool=False) -> void:
        """
        Subscribe to the order book data stream, being a snapshot then deltas for the given instrument ID.

        订阅订单簿数据流，即给定Instrument ID 的快照，然后是增量。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The order book instrument ID to subscribe to.
            instrument_id (InstrumentId) - 要订阅的订单簿Instrument ID。
            book_type (BookType {L1_MBP, L2_MBP, L3_MBO}) – The order book type.
            book_type (BookType {L1_MBP, L2_MBP, L3_MBO}) - 订单簿类型。
            depth (int , optional) – The maximum depth for the order book. A depth of 0 is maximum depth.
            depth (int，可选) - 订单簿的最大深度。深度为 0 表示最大深度。
            kwargs (dict , optional) – The keyword arguments for exchange specific parameters.
            kwargs (dict，可选) - 交换特定参数的关键字参数。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
            managed (bool , default True) – If an order book should be managed by the data engine based on the subscribed feed.
            managed (bool，默认 True) - 是否应根据订阅的源由数据引擎管理订单簿。
            pyo3_conversion (bool , default False) – If received deltas should be converted to nautilus_pyo3.OrderBookDeltas prior to being passed to the on_order_book_deltas handler.
            pyo3_conversion (bool，默认 False) - 在传递给 on_order_book_deltas 处理程序之前，是否应将接收到的增量转换为 nautilus_pyo3.OrderBookDeltas。
        """
        ...

    def subscribe_quote_ticks(self, instrument_id: InstrumentId, client_id: ClientId=None) -> void:
        """
        Subscribe to streaming QuoteTick data for the given instrument ID.

        订阅给定Instrument ID 的流式报价 Tick 数据。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The tick instrument to subscribe to.
            instrument_id (InstrumentId) - 要订阅的 tick Instrument。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
        """
        ...

    def subscribe_signal(self, name: str='') -> void:
        """
        Subscribe to a specific signal by name, or to all signals if no name is provided.

        按名称订阅特定信号，或者如果没有提供名称，则订阅所有信号。

        Parameters: name (str , optional) – The name of the signal to subscribe to. If not provided or an empty string is passed, the subscription will include all signals. The signal name is case-insensitive and will be capitalized (e.g., ‘example’ becomes ‘SignalExample*’).
        参数：name (str，可选) - 要订阅的信号的名称。如果没有提供或传递空字符串，则订阅将包含所有信号。信号名称不区分大小写，并且将大写（例如，“example”变为“SignalExample*”）。
        """
        ...

    def subscribe_trade_ticks(self, instrument_id: InstrumentId, client_id: ClientId=None) -> void:
        """
        Subscribe to streaming TradeTick data for the given instrument ID.

        订阅给定Instrument ID 的流式交易 Tick 数据。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The tick instrument to subscribe to.
            instrument_id (InstrumentId) - 要订阅的 tick Instrument。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
        """
        ...

    def to_importable_config(self) -> ImportableActorConfig:
        """
        Returns an importable configuration for this actor.

        返回此 actor 的可导入配置。

        Return type: ImportableActorConfig
        """
        ...

    def unsubscribe_bars(self, bar_type: BarType, client_id: ClientId=None) -> void:
        """
        Unsubscribe from streaming Bar data for the given bar type.

        取消订阅给定 bar 类型的流式 Bar 数据。

        Parameters:
        参数：
            bar_type (BarType) – The bar type to unsubscribe from.
            bar_type (BarType) - 要取消订阅的 bar 类型。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
        """
        ...

    def unsubscribe_data(self, data_type: DataType, client_id: ClientId=None) -> void:
        """
        Unsubscribe from data of the given data type.

        取消订阅给定数据类型的数据。

        Parameters:
        参数：
            data_type (DataType) – The data type to unsubscribe from.
            data_type (DataType) - 要取消订阅的数据类型。
            client_id (ClientId , optional) – The data client ID. If supplied then an Unsubscribe command will be sent to the data client.
            client_id (ClientId，可选) - 数据客户端 ID。如果提供，则将向数据客户端发送 Unsubscribe 命令。
        """
        ...

    def unsubscribe_instrument(self, instrument_id: InstrumentId, client_id: ClientId=None) -> void:
        """
        Unsubscribe from update Instrument data for the given instrument ID.

        取消订阅给定Instrument ID 的更新Instrument数据。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The instrument to unsubscribe from.
            instrument_id (InstrumentId) - 要取消订阅的Instrument。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从Instrument ID 中的平台推断出来。
        """
        ...

    def unsubscribe_instrument_status(self, instrument_id: InstrumentId, client_id: ClientId=None) -> void:
        """
        Unsubscribe to status updates of the given venue.

        取消订阅给定平台的状态更新。

        Parameters:
        参数：
            instrument_id (InstrumentId) – The instrument to unsubscribe to status updates for.
            instrument_id (InstrumentId) - 要取消订阅状态更新的Instrument。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue.
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从平台推断出来。
        """
        ...

    def unsubscribe_instruments(self, venue: Venue, client_id: ClientId=None) -> void:
        """
        Unsubscribe from update Instrument data for the given venue.

        取消订阅给定平台的更新Instrument数据。

        Parameters:
        参数：
            venue (Venue) – The venue for the subscription.
            venue (Venue) - 订阅的