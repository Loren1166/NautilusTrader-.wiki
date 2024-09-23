# Backtest 回溯测试

> The backtest subpackage groups components relating to backtesting.
>
> 回溯测试子包将与回溯测试相关的组件分组。

> This module provides a data client for backtesting.
>
> 此模块提供用于回溯测试的数据客户端。

## class BacktestDataClient 回溯测试数据客户端

```python
class BacktestDataClient(DataClient)
```

> Provides an implementation of `DataClient` for backtesting.
>
> 提供 `DataClient` 的回溯测试实现。

> Parameters:
>
> *   `client_id` (`ClientId`): The data client ID.  `client_id` (`ClientId`)：数据客户端 ID。
> *   `msgbus` (`MessageBus`): The message bus for the client.  `msgbus` (`MessageBus`)：客户端的消息总线。
> *   `cache` (`Cache`): The cache for the client.  `cache` (`Cache`)：客户端的缓存。
> *   `clock` (`Clock`): The clock for the client.  `clock` (`Clock`)：客户端的时钟。
> *   `config` (`NautilusConfig`, optional): The configuration for the instance.  `config` (`NautilusConfig`，可选）：实例的配置。

```python
def degrade(self) -> void:
    """
    Degrade the component.

    While executing on_degrade() any exception will be logged and reraised, then the component will remain in a DEGRADING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

def dispose(self) -> void:
    """
    Dispose of the component.

    While executing on_dispose() any exception will be logged and reraised, then the component will remain in a DISPOSING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

def fault(self) -> void:
    """
    Fault the component.

    Calling this method multiple times has the same effect as calling it once (it is idempotent). Once called,
    it cannot be reversed, and no other methods should be called on this instance.

    While executing on_fault() any exception will be logged and reraised, then the component will remain in a FAULTING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

@classmethod
def fully_qualified_name(cls) -> str:
    """
    Return the fully qualified name for the components class.

    Returns
    -------
    str

    """
    ...

@property
def id(self) -> ComponentId:
    """
    The components ID.

    Returns
    -------
    ComponentId

    """
    ...

@property
def is_connected(self) -> bool:
    """
    If the client is connected.

    Returns
    -------
    bool

    """
    ...

@property
def is_degraded(self) -> bool:
    """
    bool

    Return whether the current component state is DEGRADED.
    # 返回当前组件状态是否为 DEGRADED。

    Returns
    -------
    bool

    """
    ...

@property
def is_disposed(self) -> bool:
    """
    bool

    Return whether the current component state is DISPOSED.
    # 返回当前组件状态是否为 DISPOSED。

    Returns
    -------
    bool

    """
    ...

@property
def is_faulted(self) -> bool:
    """
    bool

    Return whether the current component state is FAULTED.
    # 返回当前组件状态是否为 FAULTED。

    Returns
    -------
    bool

    """
    ...

@property
def is_initialized(self) -> bool:
    """
    bool

    Return whether the component has been initialized (component.state >= INITIALIZED).
    # 返回组件是否已初始化 (component.state >= INITIALIZED)。

    Returns
    -------
    bool

    """
    ...

@property
def is_running(self) -> bool:
    """
    bool

    Return whether the current component state is RUNNING.
    # 返回当前组件状态是否为 RUNNING。

    Returns
    -------
    bool

    """
    ...

@property
def is_stopped(self) -> bool:
    """
    bool

    Return whether the current component state is STOPPED.
    # 返回当前组件状态是否为 STOPPED。

    Returns
    -------
    bool

    """
    ...

def request(self, data_type: DataType, correlation_id: UUID4) -> void:
    ...

def reset(self) -> void:
    """
    Reset the component.

    All stateful fields are reset to their initial value.

    While executing on_reset() any exception will be logged and reraised, then the component will remain in a RESETTING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

def resume(self) -> void:
    """
    Resume the component.

    While executing on_resume() any exception will be logged and reraised, then the component will remain in a RESUMING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

def start(self) -> void:
    """
    Start the component.

    While executing on_start() any exception will be logged and reraised, then the component will remain in a STARTING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

@property
def state(self) -> ComponentState:
    """
    ComponentState

    Return the components current state.
    # 返回组件的当前状态。

    Returns
    -------
    ComponentState

    """
    ...

def stop(self) -> void:
    """
    Stop the component.

    While executing on_stop() any exception will be logged and reraised, then the component will remain in a STOPPING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

def subscribe(self, data_type: DataType) -> void:
    ...

def subscribed_custom_data(self) -> list:
    """
    Return the custom data types subscribed to.

    Returns
    -------
    list[DataType]

    """
    ...

@property
def trader_id(self) -> TraderId:
    """
    The trader ID associated with the component.

    Returns
    -------
    TraderId

    """
    ...

@property
def type(self) -> type:
    """
    The components type.

    Returns
    -------
    type

    """
    ...

def unsubscribe(self, data_type: DataType) -> void:
    ...

@property
def venue(self) -> Venue | None:
    """
    The clients venue ID (if applicable).

    Returns
    -------
    Venue or None

    """
    ...
```

## class BacktestMarketDataClient 回溯测试市场数据客户端

```python
class BacktestMarketDataClient(MarketDataClient)
```

> Provides an implementation of `MarketDataClient` for backtesting.
>
> 提供 `MarketDataClient` 的回溯测试实现。

> Parameters:
>
> *   `client_id` (`ClientId`): The data client ID.  `client_id` (`ClientId`)：数据客户端 ID。
> *   `msgbus` (`MessageBus`): The message bus for the client.  `msgbus` (`MessageBus`)：客户端的消息总线。
> *   `cache` (`Cache`): The cache for the client.  `cache` (`Cache`)：客户端的缓存。
> *   `clock` (`Clock`): The clock for the client.  `clock` (`Clock`)：客户端的时钟。

```python
def degrade(self) -> void:
    """
    Degrade the component.

    While executing on_degrade() any exception will be logged and reraised, then the component will remain in a DEGRADING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

def dispose(self) -> void:
    """
    Dispose of the component.

    While executing on_dispose() any exception will be logged and reraised, then the component will remain in a DISPOSING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

def fault(self) -> void:
    """
    Fault the component.

    Calling this method multiple times has the same effect as calling it once (it is idempotent). Once called,
    it cannot be reversed, and no other methods should be called on this instance.

    While executing on_fault() any exception will be logged and reraised, then the component will remain in a FAULTING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

@classmethod
def fully_qualified_name(cls) -> str:
    """
    Return the fully qualified name for the components class.

    Returns
    -------
    str

    """
    ...

@property
def id(self) -> ComponentId:
    """
    The components ID.

    Returns
    -------
    ComponentId

    """
    ...

@property
def is_connected(self) -> bool:
    """
    If the client is connected.

    Returns
    -------
    bool

    """
    ...

@property
def is_degraded(self) -> bool:
    """
    bool

    Return whether the current component state is DEGRADED.
    # 返回当前组件状态是否为 DEGRADED。

    Returns
    -------
    bool

    """
    ...

@property
def is_disposed(self) -> bool:
    """
    bool

    Return whether the current component state is DISPOSED.
    # 返回当前组件状态是否为 DISPOSED。

    Returns
    -------
    bool

    """
    ...

@property
def is_faulted(self) -> bool:
    """
    bool

    Return whether the current component state is FAULTED.
    # 返回当前组件状态是否为 FAULTED。

    Returns
    -------
    bool

    """
    ...

@property
def is_initialized(self) -> bool:
    """
    bool

    Return whether the component has been initialized (component.state >= INITIALIZED).
    # 返回组件是否已初始化 (component.state >= INITIALIZED)。

    Returns
    -------
    bool

    """
    ...

@property
def is_running(self) -> bool:
    """
    bool

    Return whether the current component state is RUNNING.
    # 返回当前组件状态是否为 RUNNING。

    Returns
    -------
    bool

    """
    ...

@property
def is_stopped(self) -> bool:
    """
    bool

    Return whether the current component state is STOPPED.
    # 返回当前组件状态是否为 STOPPED。

    Returns
    -------
    bool

    """
    ...

def request(self, data_type: DataType, correlation_id: UUID4) -> void:
    """
    Request data for the given data type.

    Parameters
    ----------
    data_type : DataType
        The data type for the subscription.
        # 订阅的数据类型。
    correlation_id : UUID4
        The correlation ID for the response.
        # 响应的相关性 ID。

    """
    ...

def request_bars(self, bar_type: BarType, limit: int, correlation_id: UUID4, start: datetime | None = None, end: datetime | None = None) -> void:
    ...

def request_instrument(self, instrument_id: InstrumentId, correlation_id: UUID4, start: datetime | None = None, end: datetime | None = None) -> void:
    ...

def request_instruments(self, venue: Venue, correlation_id: UUID4, start: datetime | None = None, end: datetime | None = None) -> void:
    ...

def request_order_book_snapshot(self, instrument_id: InstrumentId, limit: int, correlation_id: UUID4) -> void:
    ...

def request_quote_ticks(self, instrument_id: InstrumentId, limit: int, correlation_id: UUID4, start: datetime | None = None, end: datetime | None = None) -> void:
    ...

def request_trade_ticks(self, instrument_id: InstrumentId, limit: int, correlation_id: UUID4, start: datetime | None = None, end: datetime | None = None) -> void:
    ...

def reset(self) -> void:
    """
    Reset the component.

    All stateful fields are reset to their initial value.

    While executing on_reset() any exception will be logged and reraised, then the component will remain in a RESETTING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

def resume(self) -> void:
    """
    Resume the component.

    While executing on_resume() any exception will be logged and reraised, then the component will remain in a RESUMING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

def start(self) -> void:
    """
    Start the component.

    While executing on_start() any exception will be logged and reraised, then the component will remain in a STARTING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

@property
def state(self) -> ComponentState:
    """
    ComponentState

    Return the components current state.
    # 返回组件的当前状态。

    Returns
    -------
    ComponentState

    """
    ...

def stop(self) -> void:
    """
    Stop the component.

    While executing on_stop() any exception will be logged and reraised, then the component will remain in a STOPPING state.

    Warnings
    --------
    Do not override.

    If the component is not in a valid state from which to execute this method, then the component state will not change,
    and an error will be logged.

    """
    ...

def subscribe(self, data_type: DataType) -> void:
    """
    Subscribe to data for the given data type.

    Parameters
    ----------
    data_type : DataType
        The data type for the subscription.
        # 订阅的数据类型。

    """
    ...

def subscribe_bars(self, bar_type: BarType) -> void:
    ...

def subscribe_instrument(self, instrument_id: InstrumentId) -> void:
    ...

def subscribe_instrument_close(self, instrument_id: InstrumentId) -> void:
    ...

def subscribe_instrument_status(self, instrument_id: InstrumentId) -> void:
    ...

def subscribe_instruments(self) -> void:
    ...

def subscribe_order_book_deltas(self, instrument_id: InstrumentId, book_type: BookType, depth: int = 0, kwargs: dict = None) -> void:
    ...

def subscribe_order_book_snapshots(self, instrument_id: InstrumentId, book_type: BookType, depth: int = 0, kwargs: dict = None) -> void:
    ...

def subscribe_quote_ticks(self, instrument_id: InstrumentId) -> void:
    ...

def subscribe_trade_ticks(self, instrument_id: InstrumentId) -> void:
    ...

def subscribed_bars(self) -> list:
    """
    Return the bar types subscribed to.

    Returns
    -------
    list[BarType]

    """
    ...

def subscribed_custom_data(self) -> list:
    """
    Return the custom data types subscribed to.

    Returns
    -------
    list[DataType]

    """
    ...

def subscribed_instrument_close(self) -> list:
    """
    Return the instrument closes subscribed to.

    Returns
    -------
    list[InstrumentId]

    """
    ...

def subscribed_instrument_status(self) -> list:
    """
    Return the status update instruments subscribed to.

    Returns
    -------
    list[InstrumentId]

    """
    ...

def subscribed_instruments(self) -> list:
    """
    Return the instruments subscribed to.

    Returns
    -------
    list[InstrumentId]

    """
    ...

def subscribed_order_book_deltas(self) -> list:
    """
    Return the order book delta instruments subscribed to.

    Returns
    -------
    list[InstrumentId]

    """
    ...

def subscribed_order_book_snapshots(self) -> list:
    """
    Return the order book snapshot instruments subscribed to.

    Returns
    -------
    list[InstrumentId]

    """
    ...

def subscribed_quote_ticks(self) -> list:
    """
    Return the quote tick instruments subscribed to.

    Returns
    -------
    list[InstrumentId]

    """
    ...

def subscribed_trade_ticks(self) -> list:
    """
    Return the trade tick instruments subscribed to.

    Returns
    -------
    list[InstrumentId]

    """
    ...

@property
def trader_id(self) -> TraderId:
    """
    The trader ID associated with the component.

    Returns
    -------
    TraderId

    """
    ...

@property
def type(self) -> type:
    """
    The components type.

    Returns
    -------
    type

    """
    ...

def unsubscribe(self, data_type: DataType) -> void:
    """
    Unsubscribe from data for the given data type.

    Parameters
    ----------
    data_type : DataType
        The data type for the subscription.
        # 订阅的数据类型。

    """
    ...

def unsubscribe_bars(self, bar_type: BarType) -> void:
    ...

def unsubscribe_instrument(self, instrument_id: InstrumentId) -> void:
    ...

def unsubscribe_instrument_close(self, instrument_id: InstrumentId) -> void:
    ...

def unsubscribe_instrument_status(self, instrument_id: InstrumentId) -> void:
    ...

def unsubscribe_instruments(self) -> void:
    ...

def unsubscribe_order_book_deltas(self, instrument_id: InstrumentId) -> void:
    ...

def unsubscribe_order_book_snapshots(self, instrument_id: InstrumentId) -> void:
    ...

def unsubscribe_quote_ticks(self, instrument_id: InstrumentId) -> void:
    ...

def unsubscribe_trade_ticks(self, instrument_id: InstrumentId) -> void:
    ...

@property
def venue(self) -> Venue | None:
    """
    The clients venue ID (if applicable).

    Returns
    -------
    Venue or None

    """
    ...
```

## class BacktestEngine 回溯测试引擎

```python
class BacktestEngine
```

> Provides a backtest engine to run a portfolio of strategies over historical data.
>
> 提供回溯测试引擎，用于在历史数据上运行策略组合。

> Parameters:
>
> *   `config` (`BacktestEngineConfig`, optional): The configuration for the instance.  `config` (`BacktestEngineConfig`，可选）：实例的配置。

> Raises:
>
> *   `TypeError`: If `config` is not of type `BacktestEngineConfig`.  `TypeError`：如果 `config` 不是 `BacktestEngineConfig` 类型。

```python
def add_actor(self, actor: Actor) -> None:
    """
    Add the given actor to the backtest engine.

    Parameters
    ----------
    actor : Actor
        The actor to add.
        # 要添加的参与者。

    """
    ...

def add_actors(self, actors: list[Actor]) -> None:
    """
    Add the given list of actors to the backtest engine.

    Parameters
    ----------
    actors : list[Actor]
        The actors to add.
        # 要添加的参与者。

    """
    ...

def add_data(self, data: list, client_id: ClientId = None, validate: bool = True, sort: bool = True) -> None:
    """
    Add the given custom data to the backtest engine.

    Parameters
    ----------
    data : list[*Data]
        The data to add.
        # 要添加的数据。
    client_id : ClientId, optional
        The data client ID to associate with custom data.
        # 与自定义数据关联的数据客户端 ID。
    validate : bool, default True
        If data should be validated (recommended when adding data directly to the engine).
        # 是否应验证数据（建议直接向引擎添加数据时使用）。
    sort : bool, default True
        If data should be sorted by ts_init with the rest of the stream after adding
        (recommended when adding data directly to the engine).
        # 是否应在添加后按 ts_init 对数据进行排序（建议直接向引擎添加数据时使用）。

    Raises
    ------
    ValueError
        If data is empty.
    ValueError
        If data contains objects which are not a type of Data.
    ValueError
        If instrument_id for the data is not found in the cache.
    ValueError
        If data elements do not have an instrument_id and client_id is None.
    TypeError
        If data is a type provided by Rust pyo3 (cannot add directly to engine yet).
        # 如果数据是由 Rust pyo3 提供的类型（尚无法直接添加到引擎）。

    Warnings
    --------
    Assumes all data elements are of the same type. Adding lists of varying data types
    could result in incorrect backtest logic.
    # 假设所有数据元素都是同一类型。添加不同数据类型的列表可能会导致不正确的回溯测试逻辑。

    Caution if adding data without sort being True, as this could lead to running backtests
    on a stream which does not have monotonically increasing timestamps.
    # 如果添加数据时 sort 不为 True，请注意，因为这可能会导致在时间戳并非单调递增的流上运行回溯测试。

    """
    ...

def add_exec_algorithm(self, exec_algorithm: ExecAlgorithm) -> None:
    """
    Add the given execution algorithm to the backtest engine.

    Parameters
    ----------
    exec_algorithm : ExecAlgorithm
        The execution algorithm to add.
        # 要添加的执行算法。

    """
    ...

def add_exec_algorithms(self, exec_algorithms: list[ExecAlgorithm]) -> None:
    """
    Add the given list of execution algorithms to the backtest engine.

    Parameters
    ----------
    exec_algorithms : list[ExecAlgorithm]
        The execution algorithms to add.
        # 要添加的执行算法。

    """
    ...

def add_instrument(self, instrument: Instrument) -> None:
    """
    Add the instrument to the backtest engine.

    The instrument must be valid for its associated venue. For instance, derivative
    instruments which would trade on margin cannot be added to a venue with a CASH account.

    Parameters
    ----------
    instrument : Instrument
        The instrument to add.
        # 要添加的工具。

    Raises
    ------
    InvalidConfiguration
        If the venue for the instrument has not been added to the engine.
    InvalidConfiguration
        If instrument is invalid for its associated venue.

    """
    ...

def add_strategies(self, strategies: list[Strategy]) -> None:
    """
    Add the given list of strategies to the backtest engine.

    Parameters
    ----------
    strategies : list[Strategy]
        The strategies to add.
        # 要添加的策略。

    """
    ...

def add_strategy(self, strategy: Strategy) -> None:
    """
    Add the given strategy to the backtest engine.

    Parameters
    ----------
    strategy : Strategy
        The strategy to add.
        # 要添加的策略。

    """
    ...

def add_venue(self, venue: Venue, oms_type: OmsType, account_type: AccountType, starting_balances: list[Money], base_currency: Currency | None = None, default_leverage: Decimal | None = None, leverages: dict[InstrumentId, Decimal] | None = None, modules: list | None = None, fill_model: FillModel | None = None, fee_model: FeeModel | None = None, latency_model: LatencyModel | None = None, book_type: BookType = BookType.L1_MBP, routing: bool = False, frozen_account: bool = False, bar_execution: bool = True, reject_stop_orders: bool = True, support_gtd_orders: bool = True, support_contingent_orders: bool = True, use_position_ids: bool = True, use_random_ids: bool = False, use_reduce_only: bool = True) -> None:
    """
    Add a SimulatedExchange with the given parameters to the backtest engine.

    Parameters
    ----------
    venue : Venue
        The venue ID.
        # 交易场所 ID。
    oms_type : OmsType {HEDGING, NETTING}
        The order management system type for the exchange. If HEDGING will generate new position IDs.
        # 交易所的订单管理系统类型。如果 HEDGING 将生成新的头寸 ID。
    account_type : AccountType
        The account type for the client.
        # 客户端的账户类型。
    starting_balances : list[Money]
        The starting account balances (specify one for a single asset account).
        # 起始账户余额（为单个资产账户指定一个）。
    base_currency : Currency, optional
        The account base currency for the client. Use None for multi-currency accounts.
        # 客户端的账户基础货币。对于多币种账户，请使用 None。
    default_leverage : Decimal, optional
        The account default leverage (for margin accounts).
        # 账户默认杠杆（适用于保证金账户）。
    leverages : dict[InstrumentId, Decimal], optional
        The instrument specific leverage configuration (for margin accounts).
        # 工具特定的杠杆配置（适用于保证金账户）。
    modules : list[*SimulatedModule], optional
        The simulation modules to load into the exchange.
        # 要加载到交易所的模拟模块。
    fill_model : FillModel, optional
        The fill model for the exchange.
        # 交易所的成交模型。
    fee_model : FeeModel, optional
        The fee model for the venue.
        # 交易场所的费用模型。
    latency_model : LatencyModel, optional
        The latency model for the exchange.
        # 交易所的延迟模型。
    book_type : BookType, default BookType.L1_MBP
        The default order book type for fill modelling.
        # 用于成交建模的默认订单簿类型。
    routing : bool, default False
        If multi-venue routing should be enabled for the execution client.
        # 是否应为执行客户端启用多交易场所路由。
    frozen_account : bool, default False
        If the account for this exchange is frozen (balances will not change).
        # 如果此交易所的账户被冻结（余额不会改变）。
    bar_execution : bool, default True
        If bars should be processed by the matching engine(s) (and move the market).
        # 是否应由匹配引擎处理柱状图（并移动市场）。
    reject_stop_orders : bool, default True
        If stop orders are rejected on submission if trigger price is in the market.
        # 如果止损单在提交时触发价格在市场中，则拒绝。
    support_gtd_orders : bool, default True
        If orders with GTD time in force will be supported by the venue.
        # 交易场所是否支持 GTD 有效期的订单。
    support_contingent_orders : bool, default True
        If contingent orders will be supported/respected by the venue. If False then its
        expected the strategy will be managing any contingent orders.
        # 交易场所是否支持/尊重附带订单。如果为 False，则预期策略将管理任何附带订单。
    use_position_ids : bool, default True
        If venue position IDs will be generated on order fills.
        # 是否将在订单成交时生成交易场所头寸 ID。
    use_random_ids : bool, default False
        If all venue generated identifiers will be random UUID4’s.
        # 是否所有交易场所生成的标识符都将是随机 UUID4。
    use_reduce_only : bool, default True
        If the reduce_only execution instruction on orders will be honored.
        # 是否将遵循订单上的 reduce_only 执行指令。

    Raises
    ------
    ValueError
        If venue is already registered with the engine.

    """
    ...

@property
def backtest_end(self) -> datetime | None:
    """
    datetime | None

    Return the last backtest run time range end (if run).
    # 返回最后一次回溯测试运行时间范围的结束时间（如果已运行）。

    Returns
    -------
    datetime or None

    """
    ...

@property
def backtest_start(self) -> datetime | None:
    """
    datetime | None

    Return the last backtest run time range start (if run).
    # 返回最后一次回溯测试运行时间范围的开始时间（如果已运行）。

    Returns
    -------
    datetime or None

    """
    ...

@property
def cache(self) -> CacheFacade:
    """
    CacheFacade

    Return the engines internal read-only cache.
    # 返回引擎内部只读缓存。

    Returns
    -------
    CacheFacade

    """
    ...

def change_fill_model(self, venue: Venue, model: FillModel) -> None:
    """
    Change the fill model for the exchange of the given venue.

    Parameters
    ----------
    venue : Venue
        The venue of the simulated exchange.
        # 模拟交易所的交易场所。
    model : FillModel
        The fill model to change to.
        # 要更改为的成交模型。

    """
    ...

def clear_actors(self) -> None:
    """
    Clear all actors from the engines internal trader.
    # 从引擎内部交易者中清除所有参与者。

    """
    ...

def clear_data(self) -> None:
    """
    Clear the engines internal data stream.

    Does not clear added instruments.
    # 不清除已添加的工具。

    """
    ...

def clear_exec_algorithms(self) -> None:
    """
    Clear all execution algorithms from the engines internal trader.
    # 从引擎内部交易者中清除所有执行算法。

    """
    ...

def clear_strategies(self) -> None:
    """
    Clear all trading strategies from the engines internal trader.
    # 从引擎内部交易者中清除所有交易策略。

    """
    ...

@property
def data(self) -> list[Data]:
    """
    list[Data]

    Return the engines internal data stream.
    # 返回引擎内部数据流。

    Returns
    -------
    list[Data]

    """
    ...

def dispose(self) -> None:
    """
    Dispose of the backtest engine by disposing the trader and releasing system resources.

    Calling this method multiple times has the same effect as calling it once (it is idempotent). Once called,
    it cannot be reversed, and no other methods should be called on this instance.
    # 通过处理交易者并释放系统资源来处理回溯测试引擎。

    # 多次调用此方法与调用一次的效果相同（它是幂等的）。一旦调用，它就无法撤消，并且不应在此实例上调用其他方法。

    """
    ...

def dump_pickled_data(self) -> bytes:
    """
    Return the internal data stream pickled.

    Returns
    -------
    bytes

    """
    ...

def end(self):
    """
    Manually end the backtest.
    # 手动结束回溯测试。

    """
    ...

def get_result(self):
    """
    Return the backtest result from the last run.

    Returns
    -------
    BacktestResult

    """
    ...

@property
def instance_id(self) -> UUID4:
    """
    UUID4

    Return the engines instance ID.

    This is a unique identifier per initialized engine.
    # 返回引擎实例 ID。

    # 这是每个初始化引擎的唯一标识符。

    Returns
    -------
    UUID4

    """
    ...

@property
def iteration(self) -> int:
    """
    int

    Return the backtest engine iteration count.
    # 返回回溯测试引擎迭代次数。

    Returns
    -------
    int

    """
    ...

@property
def kernel(self) -> NautilusKernel:
    """
    NautilusKernel

    Return the internal kernel for the engine.
    # 返回引擎的内部内核。

    Returns
    -------
    NautilusKernel

    """
    ...

def list_venues(self) -> list[Venue]:
    """
    Return the venues contained within the engine.

    Returns
    -------
    list[Venue]

    """
    ...

def load_pickled_data(self, data: bytes) -> None:
    """
    Load the given pickled data directly into the internal data stream.

    It is highly advised to only pass data to this method which was obtained
    through a call to .dump_pickled_data().

    Warnings
    --------
    This low