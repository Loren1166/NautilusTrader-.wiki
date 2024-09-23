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

## class BacktestEngine 回测引擎

```python
class BacktestEngine
```

> Provides a backtest engine to run a portfolio of strategies over historical data.
>
> 提供回测引擎，用于在历史数据上运行策略组合。

> Parameters:
>
> *   `config` (`BacktestEngineConfig`, optional): The configuration for the instance.  `config` (`BacktestEngineConfig`，可选）：实例的配置。

> Raises:
>
> *   `TypeError`: If `config` is not of type `BacktestEngineConfig`.  `TypeError`：如果 `config` 的类型不是 `BacktestEngineConfig`。

```python
def __init__(self, config: BacktestEngineConfig | None = None) -> None:
    """
    Provides a backtest engine to run a portfolio of strategies over historical data.

    Parameters
    ----------
    config : BacktestEngineConfig, optional
        The configuration for the instance.
        # 实例的配置。

    Raises
    ------
    TypeError
        If config is not of type BacktestEngineConfig.

    """
    ...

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
        # 是否应验证数据（建议在将数据直接添加到引擎时）。
    sort : bool, default True
        If data should be sorted by ts_init with the rest of the stream after adding
        (recommended when adding data directly to the engine).
        # 添加后是否应按 ts_init 对数据进行排序（建议在将数据直接添加到引擎时）。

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

    Warnings
    --------
    Assumes all data elements are of the same type. Adding lists of varying data types could result in incorrect
    backtest logic.

    Caution if adding data without sort being True, as this could lead to running backtests on a stream which does
    not have monotonically increasing timestamps.
    # 假设所有数据元素都属于同一类型。添加不同数据类型的列表可能会导致不正确的回测逻辑。

    # 如果添加数据时 sort 不为 True，请谨慎，因为这可能会导致在没有单调递增时间戳的流上运行回测。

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

    The instrument must be valid for its associated venue. For instance, derivative instruments which would trade
    on margin cannot be added to a venue with a CASH account.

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
        If instrument is not valid for its associated venue.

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

def add_venue(
    self,
    venue: Venue,
    oms_type: OmsType,
    account_type: AccountType,
    starting_balances: list[Money],
    base_currency: Currency | None = None,
    default_leverage: Decimal | None = None,
    leverages: dict[InstrumentId, Decimal] | None = None,
    modules: list[SimulationModule] | None = None,
    fill_model: FillModel | None = None,
    fee_model: FeeModel | None = None,
    latency_model: LatencyModel | None = None,
    book_type: BookType = BookType.L1_MBP,
    routing: bool = False,
    frozen_account: bool = False,
    bar_execution: bool = True,
    reject_stop_orders: bool = True,
    support_gtd_orders: bool = True,
    support_contingent_orders: bool = True,
    use_position_ids: bool = True,
    use_random_ids: bool = False,
    use_reduce_only: bool = True,
) -> None:
    """
    Add a SimulatedExchange with the given parameters to the backtest engine.

    Parameters
    ----------
    venue : Venue
        The venue ID.
        # 交易场所 ID。
    oms_type : OmsType {HEDGING, NETTING}
        The order management system type for the exchange. If HEDGING will generate new position IDs.
        # 交易所的订单管理系统类型。如果为 HEDGING，将生成新的头寸 ID。
    account_type : AccountType
        The account type for the client.
        # 客户端的账户类型。
    starting_balances : list[Money]
        The starting account balances (specify one for a single asset account).
        # 期初账户余额（为单个资产账户指定一个）。
    base_currency : Currency, optional
        The account base currency for the client. Use None for multi-currency accounts.
        # 客户端的账户基础货币。对于多币种账户，请使用 None。
    default_leverage : Decimal, optional
        The account default leverage (for margin accounts).
        # 账户默认杠杆率（适用于保证金账户）。
    leverages : dict[InstrumentId, Decimal], optional
        The instrument specific leverage configuration (for margin accounts).
        # 特定于工具的杠杆率配置（适用于保证金账户）。
    modules : list[SimulationModule], optional
        The simulation modules to load into the exchange.
        # 要加载到交易所中的模拟模块。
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
        # 如果此交易所的账户被冻结（余额将不会改变）。
    bar_execution : bool, default True
        If bars should be processed by the matching engine(s) (and move the market).
        # 是否应由匹配引擎处理柱状图（并移动市场）。
    reject_stop_orders : bool, default True
        If stop orders are rejected on submission if trigger price is in the market.
        # 如果在提交时触发价在市场中，是否拒绝止损订单。
    support_gtd_orders : bool, default True
        If orders with GTD time in force will be supported by the venue.
        # 交易场所是否支持 GTD 有效期的订单。
    support_contingent_orders : bool, default True
        If contingent orders will be supported/respected by the venue. If False then its expected the strategy will be
        managing any contingent orders.
        # 交易场所是否支持/尊重附带订单。如果为 False，则预计策略将管理任何附带订单。
    use_position_ids : bool, default True
        If venue position IDs will be generated on order fills.
        # 是否将在订单成交时生成交易场所头寸 ID。
    use_random_ids : bool, default False
        If all venue generated identifiers will be random UUID4’s.
        # 如果所有交易场所生成的标识符都将是随机的 UUID4。
    use_reduce_only : bool, default True
        If the reduce_only execution instruction on orders will be honored.
        # 是否将遵守订单上的 `reduce_only` 执行指令。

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
    # 返回最后一次回测运行的时间范围结束时间（如果已运行）。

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
    # 返回最后一次回测运行的时间范围开始时间（如果已运行）。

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
    # 返回引擎内部的只读缓存。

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
        # 要更改的成交模型。

    """
    ...

def clear_actors(self) -> None:
    """
    Clear all actors from the engines internal trader.
    # 从引擎内部的交易者中清除所有参与者。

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
    # 从引擎内部的交易者中清除所有执行算法。

    """
    ...

def clear_strategies(self) -> None:
    """
    Clear all trading strategies from the engines internal trader.
    # 从引擎内部的交易者中清除所有交易策略。

    """
    ...

@property
def data(self) -> list[Data]:
    """
    list[Data]

    Return the engines internal data stream.
    # 返回引擎内部的数据流。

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
    # 通过处理交易者并释放系统资源来处理回测引擎。

    # 多次调用此方法与调用一次的效果相同（它是幂等的）。调用一次后，它不能被逆转，
    # 并且不应在此实例上调用其他任何方法。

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
    # 手动结束回测。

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
    # 返回引擎的实例 ID。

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
    # 返回回测引擎迭代计数。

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

    It is highly advised to only pass data to this method which was obtained through a call to .dump_pickled_data().

    Warnings
    --------
    This low-level direct access method makes the following assumptions: :
    - The data contains valid Nautilus objects only, which inherit from Data.
    - The data was successfully pickled from a call to pickle.dumps().
    - The data was sorted prior to pickling.
    - All required instruments have been added to the engine.
    # 将给定的腌制数据直接加载到内部数据流中。

    # 强烈建议仅将通过调用 .dump_pickled_data() 获得的数据传递给此方法。

    # 警告
    # 此低级直接访问方法做出以下假设：：
    # - 数据仅包含有效的 Nautilus 对象，这些对象继承自 Data。
    # - 数据已通过调用 pickle.dumps() 成功腌制。
    # - 数据在腌制之前已排序。
    # - 所有必需的工具都已添加到引擎中。

    """
    ...

@property
def logger(self) -> Logger:
    """
    Logger

    Return the internal logger for the engine.
    # 返回引擎的内部记录器。

    Returns
    -------
    Logger

    """
    ...

@property
def machine_id(self) -> str:
    """
    str

    Return the engines machine ID.
    # 返回引擎的机器 ID。

    Returns
    -------
    str

    """
    ...

@property
def portfolio(self) -> PortfolioFacade:
    """
    PortfolioFacade

    Return the engines internal read-only portfolio.
    # 返回引擎内部的只读投资组合。

    Returns
    -------
    PortfolioFacade

    """
    ...

def reset(self) -> None:
    """
    Reset the backtest engine.

    All stateful fields are reset to their initial value.

    Note: instruments and data are not dropped/reset, this can be done through a separate call to
    .clear_data() if desired.
    # 重置回测引擎。

    # 所有有状态字段都重置为其初始值。

    # 注意：工具和数据不会被删除/重置，如果需要，可以通过单独调用 .clear_data() 来完成此操作。

    """
    ...

def run(self, start: datetime | str | int | None = None, end: datetime | str | int | None = None, run_config_id: str | None = None, streaming: bool = False) -> None:
    """
    Run a backtest.

    At the end of the run the trader and strategies will be stopped, then post-run analysis performed.

    If more data than can fit in memory is to be run through the backtest engine, then streaming mode can be utilized.
    The expected sequence is as follows:

    1. Add initial data batch and strategies.
    2. Call run(streaming=True).
    3. Call clear_data().
    4. Add next batch of data stream.
    5. Call either run(streaming=False) or end(). When there is no more data to run on.

    Parameters
    ----------
    start : datetime or str or int, optional
        The start datetime (UTC) for the backtest run. If None engine runs from the start of the data.
        # 回测运行的开始日期时间（UTC）。如果为 None，则引擎从数据开始运行。
    end : datetime or str or int, optional
        The end datetime (UTC) for the backtest run. If None engine runs to the end of the data.
        # 回测运行的结束日期时间（UTC）。如果为 None，则引擎运行到数据结束。
    run_config_id : str, optional
        The tokenized BacktestRunConfig ID.
        # 标记化的 BacktestRunConfig ID。
    streaming : bool, default False
        If running in streaming mode. If False then will end the backtest following the run iterations.
        # 是否以流模式运行。如果为 False，则将在运行迭代后结束回测。

    Raises
    ------
    ValueError
        If no data has been added to the engine.
    ValueError
        If the start is >= the end datetime.

    """
    ...

@property
def run_config_id(self) -> str | None:
    """
    str

    Return the last backtest engine run config ID.
    # 返回最后一次回测引擎运行的配置 ID。

    Returns
    -------
    str or None

    """
    ...

@property
def run_finished(self) -> datetime | None:
    """
    datetime | None

    Return when the last backtest run finished (if run).
    # 返回最后一次回测运行完成的时间（如果已运行）。

    Returns
    -------
    datetime or None

    """
    ...

@property
def run_id(self) -> UUID4 | None:
    """
    UUID4

    Return the last backtest engine run ID (if run).
    # 返回最后一次回测引擎运行的 ID（如果已运行）。

    Returns
    -------
    UUID4 or None

    """
    ...

@property
def run_started(self) -> datetime | None:
    """
    datetime | None

    Return when the last backtest run started (if run).
    # 返回最后一次回测运行开始的时间（如果已运行）。

    Returns
    -------
    datetime or None

    """
    ...

@property
def trader(self) -> Trader:
    """
    Trader

    Return the engines internal trader.
    # 返回引擎内部的交易者。

    Returns
    -------
    Trader

    """
    ...

@property
def trader_id(self) -> TraderId:
    """
    TraderId

    Return the engines trader ID.
    # 返回引擎的交易者 ID。

    Returns
    -------
    TraderId

    """
    ...

```

### class BacktestExecClient 回溯测试执行客户端

```python
class BacktestExecClient(ExecutionClient)
```

> Provides an execution client for the `BacktestEngine`.
>
> 为 `BacktestEngine` 提供执行客户端。

> Parameters:
>
> *   `exchange` (`SimulatedExchange`): The simulated exchange for the backtest.  `exchange` (`SimulatedExchange`)：用于回溯测试的模拟交易所。
> *   `msgbus` (`MessageBus`): The message bus for the client.  `msgbus` (`MessageBus`)：客户端的消息总线。
> *   `cache` (`Cache`): The cache for the client.  `cache` (`Cache`)：客户端的缓存。
> *   `clock` (`TestClock`): The clock for the client.  `clock` (`TestClock`)：客户端的时钟。
> *   `routing` (`bool`): If multi-venue routing is enabled for the client.  `routing` (`bool`)：是否为客户端启用多交易场所路由。
> *   `frozen_account` (`bool`): If the backtest run account is frozen.  `frozen_account` (`bool`)：如果回溯测试运行账户被冻结。

```python
@property
def account_id(self) -> AccountId | None:
    """
    The clients account ID.

    Returns
    -------
    AccountId or None

    """
    ...

@property
def account_type(self) -> AccountType:
    """
    The clients account type.

    Returns
    -------
    AccountType

    """
    ...

@property
def base_currency(self) -> Currency | None:
    """
    The clients account base currency (None for multi-currency accounts).

    Returns
    -------
    Currency or None

    """
    ...

def batch_cancel_orders(self, command: BatchCancelOrders) -> void:
    ...

def cancel_all_orders(self, command: CancelAllOrders) -> void:
    ...

def cancel_order(self, command: CancelOrder) -> void:
    ...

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

def generate_account_state(self, balances: list, margins: list, reported: bool, ts_event: int, info: dict = None) -> void:
    """
    Generate an AccountState event and publish on the message bus.

    Parameters
    ----------
    balances : list[AccountBalance]
        The account balances.
        # 账户余额。
    margins : list[MarginBalance]
        The margin balances.
        # 保证金余额。
    reported : bool
        If the balances are reported directly from the exchange.
        # 如果余额是直接从交易所报告的。
    ts_event : uint64_t
        UNIX timestamp (nanoseconds) when the account state event occurred.
        # 账户状态事件发生时的 UNIX 时间戳（纳秒）。
    info : dict[*str, object]
        The additional implementation specific account information.
        # 附加的特定于实现的账户信息。

    """
    ...

def generate_order_accepted(self, strategy_id: StrategyId, instrument_id: InstrumentId, client_order_id: ClientOrderId, venue_order_id: VenueOrderId, ts_event: int) -> void:
    """
    Generate an OrderAccepted event and send it to the ExecutionEngine.

    Parameters
    ----------
    strategy_id : StrategyId
        The strategy ID associated with the event.
        # 与事件关联的策略 ID。
    instrument_id : InstrumentId
        The instrument ID.
        # 工具 ID。
    client_order_id : ClientOrderId
        The client order ID.
        # 客户端订单 ID。
    venue_order_id : VenueOrderId
        The venue order ID (assigned by the venue).
        # 交易场所订单 ID（由交易场所分配）。
    ts_event : uint64_t
        UNIX timestamp (nanoseconds) when the order accepted event occurred.
        # 订单接受事件发生时的 UNIX 时间戳（纳秒）。

    """
    ...

def generate_order_cancel_rejected(self, strategy_id: StrategyId, instrument_id: InstrumentId, client_order_id: ClientOrderId, venue_order_id: VenueOrderId, reason: str, ts_event: int) -> void:
    """
    Generate an OrderCancelRejected event and send it to the ExecutionEngine.

    Parameters
    ----------
    strategy_id : StrategyId
        The strategy ID associated with the event.
        # 与事件关联的策略 ID。
    instrument_id : InstrumentId
        The instrument ID.
        # 工具 ID。
    client_order_id : ClientOrderId
        The client order ID.
        # 客户端订单 ID。
    venue_order_id : VenueOrderId
        The venue order ID (assigned by the venue).
        # 交易场所订单 ID（由交易场所分配）。
    reason : str
        The order cancel rejected reason.
        # 订单取消被拒绝的原因。
    ts_event : uint64_t
        UNIX timestamp (nanoseconds) when the order cancel rejected event occurred.
        # 订单取消被拒绝事件发生时的 UNIX 时间戳（纳秒）。

    """
    ...

def generate_order_canceled(self, strategy_id: StrategyId, instrument_id: InstrumentId, client_order_id: ClientOrderId, venue_order_id: VenueOrderId, ts_event: int) -> void:
    """
    Generate an OrderCanceled event and send it to the ExecutionEngine.

    Parameters
    ----------
    strategy_id : StrategyId
        The strategy ID associated with the event.
        # 与事件关联的策略 ID。
    instrument_id : InstrumentId
        The instrument ID.
        # 工具 ID。
    client_order_id : ClientOrderId
        The client order ID.
        # 客户端订单 ID。
    venue_order_id : VenueOrderId
        The venue order ID (assigned by the venue).
        # 交易场所订单 ID（由交易场所分配）。
    ts_event : uint64_t
        UNIX timestamp (nanoseconds) when order canceled event occurred.
        # 订单取消事件发生时的 UNIX 时间戳（纳秒）。

    """
    ...

def generate_order_expired(self, strategy_id: StrategyId, instrument_id: InstrumentId, client_order_id: ClientOrderId, venue_order_id: VenueOrderId, ts_event: int) -> void:
    """
    Generate an OrderExpired event and send it to the ExecutionEngine.

    Parameters
    ----------
    strategy_id : StrategyId
        The strategy ID associated with the event.
        # 与事件关联的策略 ID。
    instrument_id : InstrumentId
        The instrument ID.
        # 工具 ID。
    client_order_id : ClientOrderId
        The client order ID.
        # 客户端订单 ID。
    venue_order_id : VenueOrderId
        The venue order ID (assigned by the venue).
        # 交易场所订单 ID（由交易场所分配）。
    ts_event : uint64_t
        UNIX timestamp (nanoseconds) when the order expired event occurred.
        # 订单过期事件发生时的 UNIX 时间戳（纳秒）。

    """
    ...

def generate_order_filled(self, strategy_id: StrategyId, instrument_id: InstrumentId, client_order_id: ClientOrderId, venue_order_id: VenueOrderId, venue_position_id: PositionId | None, trade_id: TradeId, order_side: OrderSide, order_type: OrderType, last_qty: Quantity, last_px: Price, quote_currency: Currency, commission: Money, liquidity_side: LiquiditySide, ts_event: int) -> void:
    """
    Generate an OrderFilled event and send it to the ExecutionEngine.

    Parameters
    ----------
    strategy_id : StrategyId
        The strategy ID associated with the event.
        # 与事件关联的策略 ID。
    instrument_id : InstrumentId
        The instrument ID.
        # 工具 ID。
    client_order_id : ClientOrderId
        The client order ID.
        # 客户端订单 ID。
    venue_order_id : VenueOrderId
        The venue order ID (assigned by the venue).
        # 交易场所订单 ID（由交易场所分配）。
    trade_id : TradeId
        The trade ID.
        # 交易 ID。
    venue_position_id : PositionId, optional with no default so None must be passed explicitly
        The venue position ID associated with the order. If the trading venue has assigned a position ID / ticket
        then pass that here, otherwise pass None and the execution engine OMS will handle position ID resolution.
        # 与订单关联的交易场所头寸 ID。如果交易场所已分配头寸 ID/票证，则在此处传递，
        # 否则传递 None，执行引擎 OMS 将处理头寸 ID 解析。
    order_side : OrderSide {BUY, SELL}
        The execution order side.
        # 执行订单方向。
    order_type : OrderType
        The execution order type.
        # 执行订单类型。
    last_qty : Quantity
        The fill quantity for this execution.
        # 此执行的成交数量。
    last_px : Price
        The fill price for this execution (not average price).
        # 此执行的成交价格（非平均价格）。
    quote_currency : Currency
        The currency of the price.
        # 价格的货币。
    commission : Money
        The fill commission.
        # 成交佣金。
    liquidity_side : LiquiditySide {NO_LIQUIDITY_SIDE, MAKER, TAKER}
        The execution liquidity side.
        # 执行流动性方向。
    ts_event : uint64_t
        UNIX timestamp (nanoseconds) when the order filled event occurred.
        # 订单成交事件发生时的 UNIX 时间戳（纳秒）。

    """
    ...

def generate_order_modify_rejected(self, strategy_id: StrategyId, instrument_id: InstrumentId, client_order_id: ClientOrderId, venue_order_id: VenueOrderId, reason: str, ts_event: int) -> void:
    """
    Generate an OrderModifyRejected event and send it to the ExecutionEngine.

    Parameters
    ----------
    strategy_id : StrategyId
        The strategy ID associated with the event.
        # 与事件关联的策略 ID。
    instrument_id : InstrumentId
        The instrument ID.
        # 工具 ID。
    client_order_id : ClientOrderId
        The client order ID.
        # 客户端订单 ID。
    venue_order_id : VenueOrderId
        The venue order ID (assigned by the venue).
        # 交易场所订单 ID（由交易场所分配）。
    reason : str
        The order update rejected reason.
        # 订单更新被拒绝的原因。
    ts_event : uint64_t
        UNIX timestamp (nanoseconds) when the order update rejection event occurred.
        # 订单更新拒绝事件发生时的 UNIX 时间戳（纳秒）。

    """
    ...

def generate_order_rejected(self, strategy_id: StrategyId, instrument_id: InstrumentId, client_order_id: ClientOrderId, reason: str, ts_event: int) -> void:
    """
    Generate an OrderRejected event and send it to the ExecutionEngine.

    Parameters
    ----------
    strategy_id : StrategyId
        The strategy ID associated with the event.
        # 与事件关联的策略 ID。
    instrument_id : InstrumentId
        The instrument ID.
        # 工具 ID。
    client_order_id : ClientOrderId
        The client order ID.
        # 客户端订单 ID。
    reason : datetime
        The order rejected reason.
        # 订单被拒绝的原因。
    ts_event : uint64_t
        UNIX timestamp (nanoseconds) when the order rejected event occurred.
        # 订单拒绝事件发生时的 UNIX 时间戳（纳秒）。

    """
    ...

def generate_order_submitted(self, strategy_id: StrategyId, instrument_id: InstrumentId, client_order_id: ClientOrderId, ts_event: int) -> void:
    """
    Generate an OrderSubmitted event and send it to the ExecutionEngine.

    Parameters
    ----------
    strategy_id : StrategyId
        The strategy ID associated with the event.
        # 与事件关联的策略 ID。
    instrument_id : InstrumentId
        The instrument ID.
        # 工具 ID。
    client_order_id : ClientOrderId
        The client order ID.
        # 客户端订单 ID。
    ts_event : uint64_t
        UNIX timestamp (nanoseconds) when the order submitted event occurred.
        # 订单提交事件发生时的 UNIX 时间戳（纳秒）。

    """
    ...

def generate_order_triggered(self, strategy_id: StrategyId, instrument_id: InstrumentId, client_order_id: ClientOrderId, venue_order_id: VenueOrderId, ts_event: int) -> void:
    """
    Generate an OrderTriggered event and send it to the ExecutionEngine.

    Parameters
    ----------
    strategy_id : StrategyId
        The strategy ID associated with the event.
        # 与事件关联的策略 ID。
    instrument_id : InstrumentId
        The instrument ID.
        # 工具 ID。
    client_order_id : ClientOrderId
        The client order ID.
        # 客户端订单 ID。
    venue_order_id : VenueOrderId
        The venue order ID (assigned by the venue).
        # 交易场所订单 ID（由交易场所分配）。
    ts_event : uint64_t
        UNIX timestamp (nanoseconds) when the order triggered event occurred.
        # 订单触发事件发生时的 UNIX 时间戳（纳秒）。

    """
    ...

def generate_order_updated(self, strategy_id: StrategyId, instrument_id: InstrumentId, client_order_id: ClientOrderId, venue_order_id: VenueOrderId, quantity: Quantity, price: Price, trigger_price: Price, ts_event: int, venue_order_id_modified: bool = False) -> void:
    """
    Generate an OrderUpdated event and send it to the ExecutionEngine.

    Parameters
    ----------
    strategy_id : StrategyId
        The strategy ID associated with the event.
        # 与事件关联的策略 ID。
    instrument_id : InstrumentId
        The instrument ID.
        # 工具 ID。
    client_order_id : ClientOrderId
        The client order ID.
        # 客户端订单 ID。
    venue_order_id : VenueOrderId
        The venue order ID (assigned by the venue).
        # 交易场所订单 ID（由交易场所分配）。
    quantity : Quantity
        The orders current quantity.
        # 订单的当前数量。
    price : Price
        The orders current price.
        # 订单的当前价格。
    trigger_price : Price, optional with no default so None must be passed explicitly
        The orders current trigger price.
        # 订单的当前触发价格。
    ts_event : uint64_t
        UNIX timestamp (nanoseconds) when the order update event occurred.
        # 订单更新事件发生时的 UNIX 时间戳（纳秒）。
    venue_order_id_modified : bool
        If the ID was modified for this event.
        # 如果此事件的 ID 已被修改。

    """
    ...

def get_account(self) -> Account | None:
    """
    Return the account for the client (if registered).

    Returns
    -------
    Account or None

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

def modify_order(self, command: ModifyOrder) -> void:
    ...

@property
def oms_type(self) -> OmsType:
    """
    The venues order management system type.

    Returns
    -------
    OmsType

    """
    ...

def query_order(self, command: QueryOrder) -> void:
    """
    Initiate a reconciliation for the queried order which will generate an OrderStatusReport.

    Parameters
    ----------
    command : QueryOrder
        The command to execute.
        # 要执行的命令。

    """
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

def submit_order(self, command: SubmitOrder) -> void:
    ...

def submit_order_list(self, command: SubmitOrderList) -> void:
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

@property
def venue(self) -> Venue | None:
    """
    The clients venue ID (if not a routing client).

    Returns
    -------
    Venue or None

    """
    ...
```

### class FeeModel 费用模型

```python
class FeeModel
```

> Provides an abstract fee model for trades.
>
> 为交易提供抽象费用模型。

```python
def get_commission(self, order: Order, fill_qty: Quantity, fill_px: Price, instrument: Instrument) -> Money:
    """
    Return the commission for a trade.

    Parameters
    ----------
    order : Order
        The order to calculate the commission for.
        # 要计算佣金的订单。
    fill_qty : Quantity
        The fill quantity of the order.
        # 订单的成交数量。
    fill_px : Price
        The fill price of the order.
        # 订单的成交价格。
    instrument : Instrument
        The instrument for the order.
        # 订单的工具。

    Returns
    -------
    Money

    """
    ...
```

### class FillModel 成交模型

```python
class FillModel
```

> Provides probabilistic modeling for order fill dynamics including probability of fills and slippage by order type.
>
> 为订单成交动态提供概率建模，包括按订单类型划分的成交概率和滑点。

> Parameters:
>
> *   `prob_fill_on_limit` (`double`): The probability of limit order filling if the market rests on its price.  `prob_fill_on_limit` (`double`)：如果市场停留在其价格上，限价单成交的概率。
> *   `prob_fill_on_stop` (`double`): The probability of stop orders filling if the market rests on its price.  `prob_fill_on_stop` (`double`)：如果市场停留在其价格上，止损单成交的概率。
> *   `prob_slippage` (`double`): The probability of order fill prices slipping by one tick.  `prob_slippage` (`double`)：订单成交价格滑点一个刻度的概率。
> *   `random_seed` (`int`, optional): The random seed (if `None` then no random seed).  `random_seed` (`int`，可选）：随机种子（如果为 `None` 则没有随机种子）。

> Raises:
>
> *   `ValueError`: If any probability argument is not within range \[0, 1].  `ValueError`：如果任何概率参数不在 \[0, 1] 范围内。
> *   `TypeError`: If `random_seed` is not `None` and not of type `int`.  `TypeError`：如果 `random_seed` 不是 `None` 并且不是 `int` 类型。

```python
def is_limit_filled(self) -> bool:
    """
    Return a value indicating whether a LIMIT order filled.
    # 返回一个值，指示限价单是否已成交。

    Returns
    -------
    bool

    """
    ...

def is_slipped(self) -> bool:
    """
    Return a value indicating whether an order fill slipped.
    # 返回一个值，指示订单成交是否滑点。

    Returns
    -------
    bool

    """
    ...

def is_stop_filled(self) -> bool:
    """
    Return a value indicating whether a STOP-MARKET order filled.
    # 返回一个值，指示市价止损单是否已成交。

    Returns
    -------
    bool

    """
    ...

@property
def prob_fill_on_limit(self) -> bool:
    """
    The probability of limit orders filling on the limit price.
    # 限价单以限价成交的概率。

    Returns
    -------
    bool

    """
    ...

@property
def prob_fill_on_stop(self) -> bool:
    """
    The probability of stop orders filling on the stop price.
    # 止损单以止损价成交的概率。

    Returns
    -------
    bool

    """
    ...

@property
def prob_slippage(self) -> bool:
    """
    The probability of aggressive order execution slipping.
    # 激进订单执行滑点的概率。

    Returns
    -------
    bool

    """
    ...
```

### class FixedFeeModel 固定费用模型

```python
class FixedFeeModel(FeeModel)
```

> Provides a fixed fee model for trades.
>
> 为交易提供固定费用模型。

> Parameters:
>
> *   `commission` (`Money`): The fixed commission amount for trades.  `commission` (`Money`)：交易的固定佣金金额。
> *   `charge_commission_once` (`bool`, default `True`): Whether to charge the commission once per order or per fill.  `charge_commission_once` (`bool`，默认值 `True`)：是否对每个订单或每个成交收取一次佣金。

> Raises:
>
> *   `ValueError`: If `commission` is not a positive amount.  `ValueError`：如果 `commission` 不是正数。

```python
def get_commission(self, order: Order, fill_qty: Quantity, fill_px: Price, instrument: Instrument) -> Money:
    ...
```

### class LatencyModel 延迟模型

```python
class LatencyModel
```

> Provides a latency model for simulated exchange message I/O.
>
> 为模拟交易所消息 I/O 提供延迟模型。

> Parameters:
>
> *   `base_latency_nanos` (`int`, default `1_000_000_000`): The base latency (nanoseconds) for the model.  `base_latency_nanos` (`int`，默认值 `1_000_000_000`)：模型的基本延迟（纳秒）。
> *   `insert_latency_nanos` (`int`, default `0`): The order insert latency (nanoseconds) for the model.  `insert_latency_nanos` (`int`，默认值 `0`)：模型的订单插入延迟（纳秒）。
> *   `update_latency_nanos` (`int`, default `0`): The order update latency (nanoseconds) for the model.  `update_latency_nanos` (`int`，默认值 `0`)：模型的订单更新延迟（纳秒）。
> *   `cancel_latency_nanos` (`int`, default `0`): The order cancel latency (nanoseconds) for the model.  `cancel_latency_nanos` (`int`，默认值 `0`)：模型的订单取消延迟（纳秒）。

> Raises:
>
> *   `ValueError`: If `base_latency_nanos` is negative (&lt; 0).  `ValueError`：如果 `base_latency_nanos` 为负数（&lt; 0）。
> *   `ValueError`: If `insert_latency_nanos` is negative (&lt; 0).  `ValueError`：如果 `insert_latency_nanos` 为负数（&lt; 0）。
> *   `ValueError`: If `update_latency_nanos` is negative (&lt; 0).  `ValueError`：如果 `update_latency_nanos` 为负数（&lt; 0）。
> *   `ValueError`: If `cancel_latency_nanos` is negative (&lt; 0).  `ValueError`：如果 `cancel_latency_nanos` 为负数（&lt; 0）。

```python
@property
def base_latency_nanos(self) -> int:
    """
    The default latency to the exchange.
    # 与交易所的默认延迟。

    Returns
    -------
    int

    """
    ...

@property
def cancel_latency_nanos(self) -> int:
    """
    The latency (nanoseconds) for order cancel messages to reach the exchange.
    # 订单取消消息到达交易所的延迟（纳秒）。

    Returns
    -------
    int

    """
    ...

@property
def insert_latency_nanos(self) -> int:
    """
    The latency (nanoseconds) for order insert messages to reach the exchange.
    # 订单插入消息到达交易所的延迟（纳秒）。

    Returns
    -------
    int

    """
    ...

@property
def update_latency_nanos(self) -> int:
    """
    The latency (nanoseconds) for order update messages to reach the exchange.
    # 订单更新消息到达交易所的延迟（纳秒）。

    Returns
    -------
    int

    """
    ...
```

### class MakerTakerFeeModel 做市商/吃单者费用模型

```python
class MakerTakerFeeModel(FeeModel)
```

> Provide a fee model for trades based on a maker/taker fee schedule and notional value of the trade.
>
> 提供基于做市商/吃单者费用计划和交易名义价值的交易费用模型。

```python
def get_commission(self, order: Order, fill_qty: Quantity, fill_px: Price, instrument: Instrument) -> Money:
    ...
```

## Providers 提供程序

### class DatabentoInstrumentProvider Databento 工具提供程序

```python
class DatabentoInstrumentProvider(InstrumentProvider)
```

> Provides a means of loading `Instrument` objects from Databento.
>
> 提供从 Databento 加载 `Instrument` 对象的方法。

> Parameters:
>
> *   `http_client` (`nautilus_pyo3.DatabentoHistoricalClient`): The Databento historical HTTP client for the provider.  `http_client` (`nautilus_pyo3.DatabentoHistoricalClient`)：提供程序的 Databento 历史 HTTP 客户端。
> *   `clock` (`LiveClock`): The clock for the provider.  `clock` (`LiveClock`)：提供程序的时钟。
> *   `live_api_key` (`str`, optional): The specific API secret key for Databento live clients. If not provided then will use the historical HTTP client API key.  `live_api_key` (`str`，可选）：Databento 实时客户端的特定 API 密钥。如果未提供，则将使用历史 HTTP 客户端 API 密钥。
> *   `live_gateway` (`str`, optional): The live gateway override for Databento live clients.  `live_gateway` (`str`，可选）：Databento 实时客户端的实时网关覆盖。
> *   `loader` (`DatabentoDataLoader`, optional): The loader for the provider.  `loader` (`DatabentoDataLoader`，可选）：提供程序的加载器。
> *   `config` (`InstrumentProviderConfig`, optional): The configuration for the provider.  `config` (`InstrumentProviderConfig`，可选）：提供程序的配置。

```python
async def load_all_async(self, filters: dict | None = None) -> None:
    """
    Load the latest instruments into the provider asynchronously, optionally applying the given filters.
    # 异步加载最新的工具到提供程序中，可选地应用给定的过滤器。

    """
    ...

async def load_ids_async(self, instrument_ids: list[InstrumentId], filters: dict | None = None) -> None:
    """
    Load the latest instrument definitions for the given instrument IDs into the provider by requesting
    the latest instrument definition messages from Databento.

    You must only request instrument definitions from one dataset at a time. The Databento dataset will be
    determined from either the filters, or the venues for the instrument IDs.

    Parameters
    ----------
    instrument_ids : list[InstrumentId]
        The instrument IDs to load.
        # 要加载的工具 ID。
    filters : dict, optional
        The optional filters for the instrument definition request.
        # 工具定义请求的可选过滤器。

    Raises
    ------
    ValueError
        If all venues in instrument_ids are not equal.

    Warnings
    --------
    Calling this method will incur a cost to your Databento account in USD.
    # 调用此方法将导致您的 Databento 账户产生美元成本。

    """
    ...

async def load_async(self, instrument_id: InstrumentId, filters: dict | None = None) -> None:
    """
    Load the latest instrument definition for the given instrument ID into the provider by requesting
    the latest instrument definition message from Databento.

    The Databento dataset will be determined from either the filters, or the venue for the instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The instrument ID to load.
        # 要加载的工具 ID。
    filters : dict, optional
        The optional filters for the instrument definition request.
        # 工具定义请求的可选过滤器。

    Warnings
    --------
    Calling this method will incur a cost to your Databento account in USD.
    # 调用此方法将导致您的 Databento 账户产生美元成本。

    """
    ...

async def get_range(self, instrument_ids: list[InstrumentId], start: Timestamp | date | str | int, end: Timestamp | date | str | int | None = None, filters: dict | None = None) -> list[Instrument]:
    """
    Request a time series of instrument definitions for the given instrument IDs by making a
    /timeseries.get_range(...) request from Databento.

    Parameters
    ----------
    instrument_ids : list[InstrumentId]
        The instrument IDs for the request.
        # 请求的工具 ID。
    start : pd.Timestamp or date or str or int
        The start datetime of the request time range (inclusive). Assumes UTC as timezone
        unless passed a tz-aware object. If an integer is passed, then this represents
        nanoseconds since the UNIX epoch.
        # 请求时间范围的开始日期时间（包括）。除非传递了时区感知对象，否则假定时区为 UTC。
        # 如果传递了整数，则表示自 UNIX 纪元以来的纳秒数。
    end : pd.Timestamp or date or str or int, optional
        The end datetime of the request time range (exclusive). Assumes UTC as timezone
        unless passed a tz-aware object. If an integer is passed, then this represents
        nanoseconds since the UNIX epoch. Values are forward-filled based on the resolution
        provided. Defaults to the same value as start.
        # 请求时间范围的结束日期时间（不包括）。除非传递了时区感知对象，否则假定时区为 UTC。
        # 如果传递了整数，则表示自 UNIX 纪元以来的纳秒数。根据提供的分辨率向前填充值。
        # 默认为与开始相同的值。
    filters : dict, optional
        The optional filters for the instrument definition request.
        # 工具定义请求的可选过滤器。

    Warnings
    --------
    Calling this method will incur a cost to your Databento account in USD.
    # 调用此方法将导致您的 Databento 账户产生美元成本。

    """
    ...

def add(self, instrument: Instrument) -> None:
    """
    Add the given instrument to the provider.

    Parameters
    ----------
    instrument : Instrument
        The instrument to add.
        # 要添加的工具。

    """
    ...

def add_bulk(self, instruments: list[Instrument]) -> None:
    """
    Add the given instruments bulk to the provider.

    Parameters
    ----------
    instruments : list[Instrument]
        The instruments to add.
        # 要添加的工具。

    """
    ...

def add_currency(self, currency: Currency) -> None:
    """
    Add the given currency to the provider.

    Parameters
    ----------
    currency : Currency
        The currency to add.
        # 要添加的货币。

    """
    ...

@property
def count(self) -> int:
    """
    Return the count of instruments held by the provider.

    Returns
    -------
    int

    """
    ...

def currencies(self) -> dict[str, Currency]:
    """
    Return all currencies held by the instrument provider.

    Returns
    -------
    dict[str, Currency]

    """
    ...

def currency(self, code: str) -> Currency | None:
    """
    Return the currency with the given code (if found).

    Parameters
    ----------
    code : str
        The currency code.
        # 货币代码。

    Returns
    -------
    Currency or None

    Raises
    ------
    ValueError
        If code is not a valid string.

    """
    ...

def find(self, instrument_id: InstrumentId) -> Instrument | None:
    """
    Return the instrument for the given instrument ID (if found).

    Parameters
    ----------
    instrument_id : InstrumentId
        The ID for the instrument
        # 工具的 ID

    Returns
    -------
    Instrument or None

    """
    ...

def get_all(self) -> dict[InstrumentId, Instrument]:
    """
    Return all loaded instruments as a map keyed by instrument ID.

    If no instruments loaded, will return an empty dict.

    Returns
    -------
    dict[InstrumentId, Instrument]

    """
    ...

async def initialize(self) -> None:
    """
    Initialize the instrument provider.

    If initialize() then will immediately return.
    # 如果 initialize() 则将立即返回。

    """
    ...

def list_all(self) -> list[Instrument]:
    """
    Return all loaded instruments.

    Returns
    -------
    list[Instrument]

    """
    ...

def load(self, instrument_id: InstrumentId, filters: dict | None = None) -> None:
    """
    Load the instrument for the given ID into the provider, optionally applying the given filters.

    Parameters
    ----------
    instrument_id : InstrumentId
        The instrument ID to load.
        # 要加载的工具 ID。
    filters : frozendict[*str, Any] or dict[*str, Any], optional
        The venue specific instrument loading filters to apply.
        # 要应用的特定于交易场所的工具加载过滤器。

    """
    ...

def load_all(self, filters: dict | None = None) -> None:
    """
    Load the latest instruments into the provider, optionally applying the given filters.

    Parameters
    ----------
    filters : frozendict[*str, Any] or dict[*str, Any], optional
        The venue specific instrument loading filters to apply.
        # 要应用的特定于交易场所的工具加载过滤器。

    """
    ...

def load_ids(self, instrument_ids: list[InstrumentId], filters: dict | None = None) -> None:
    """
    Load the instruments for the given IDs into the provider, optionally applying the given filters.

    Parameters
    ----------
    instrument_ids : list[InstrumentId]
        The instrument IDs to load.
        # 要加载的工具 ID。
    filters : frozendict[*str, Any] or dict[*str, Any], optional
        The venue specific instrument loading filters to apply.
        # 要应用的特定于交易场所的工具加载过滤器。

    """
    ...
```

## Data 数据

### class DatabentoDataClient Databento 数据客户端

```python
class DatabentoDataClient(LiveMarketDataClient)
```

> Provides a data client for the Databento API.
>
> 为 Databento API 提供数据客户端。

> Both Historical and Live APIs are leveraged to provide historical data for requests, and live data feeds based on subscriptions.
>
> 利用历史和实时 API 来提供请求的历史数据和基于订阅的实时数据馈送。

> Parameters:
>
> *   `loop` (`asyncio.AbstractEventLoop`): The event loop for the client.  `loop` (`asyncio.AbstractEventLoop`)：客户端的事件循环。
> *   `http_client` (`nautilus_pyo3.DatabentoHistoricalClient`): The Databento historical HTTP client.  `http_client` (`nautilus_pyo3.DatabentoHistoricalClient`)：Databento 历史 HTTP 客户端。
> *   `msgbus` (`MessageBus`): The message bus for the client.  `msgbus` (`MessageBus`)：客户端的消息总线。
> *   `cache` (`Cache`): The cache for the client.  `cache` (`Cache`)：客户端的缓存。
> *   `clock` (`LiveClock`): The clock for the client.  `clock` (`LiveClock`)：客户端的时钟。
> *   `instrument_provder` (`DatabentoInstrumentProvider`): The instrument provider for the client.  `instrument_provder` (`DatabentoInstrumentProvider`)：客户端的工具提供程序。
> *   `loader` (`DatabentoDataLoader`, optional): The loader for the client.  `loader` (`DatabentoDataLoader`，可选）：客户端的加载器。
> *   `config` (`DatabentoDataClientConfig`, optional): The configuration for the client.  `config` (`DatabentoDataClientConfig`，可选）：客户端的配置。
> *   `name` (`str`, optional): The custom client ID.  `name` (`str`，可选）：自定义客户端 ID。

```python
def subscribe_order_book_deltas(self, instrument_id: InstrumentId, book_type: BookType, depth: int = 0, kwargs: dict = None) -> void:
    """
    Subscribe to OrderBookDeltas data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The order book instrument to subscribe to.
        # 要订阅的订单簿工具。
    book_type : BookType {L1_MBP, L2_MBP, L3_MBO}
        The order book type.
        # 订单簿类型。
    depth : int, optional, default None
        The maximum depth for the subscription.
        # 订阅的最大深度。
    kwargs : dict, optional
        The keyword arguments for exchange specific parameters.
        # 交易所特定参数的关键字参数。

    """
    ...

def connect(self) -> None:
    """
    Connect the client.
    # 连接客户端。

    """
    ...

def create_task(self, coro: Coroutine, log_msg: str | None = None, actions: Callable | None = None, success_msg: str | None = None, success_color: LogColor = LogColor.NORMAL) -> Task:
    """
    Run the given coroutine with error handling and optional callback actions when done.

    Parameters
    ----------
    coro : Coroutine
        The coroutine to run.
        # 要运行的协程。
    log_msg : str, optional
        The log message for the task.
        # 任务的日志消息。
    actions : Callable, optional
        The actions callback to run when the coroutine is done.
        # 协程完成后要运行的操作回调。
    success_msg : str, optional
        The log message to write on actions success.
        # 操作成功时要写入的日志消息。
    success_color : LogColor, default NORMAL
        The log message color for actions success.
        # 操作成功的日志消息颜色。

    Returns
    -------
    asyncio.Task

    """
    ...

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

def disconnect(self) -> None:
    """
    Disconnect the client.
    # 断开客户端连接。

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

def request_bars(self, bar_type: BarType, limit: int, correlation_id: UUID4, start: datetime = None, end: datetime = None) -> void:
    """
    Request historical Bar data.

    Parameters
    ----------
    bar_type : BarType
        The bar type for the request.
        # 请求的柱状图类型。
    limit : int
        The limit for the number of returned bars.
        # 返回的柱状图数量限制。
    correlation_id : UUID4
        The correlation ID for the request.
        # 请求的相关性 ID。
    start : datetime, optional
        The start datetime (UTC) of request time range (inclusive).
        # 请求时间范围的开始日期时间（UTC）（包括）。
    end : datetime, optional
        The end datetime (UTC) of request time range. The inclusiveness depends on
        individual data client implementation.
        # 请求时间范围的结束日期时间（UTC）。包含性取决于各个数据客户端的实现。

    """
    ...

def request_instrument(self, instrument_id: InstrumentId, correlation_id: UUID4, start: datetime = None, end: datetime = None) -> void:
    """
    Request Instrument data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The instrument ID for the request.
        # 请求的工具 ID。
    correlation_id : UUID4
        The correlation ID for the request.
        # 请求的相关性 ID。
    start : datetime, optional
        The start datetime (UTC) of request time range (inclusive).
        # 请求时间范围的开始日期时间（UTC）（包括）。
    end : datetime, optional
        The end datetime (UTC) of request time range. The inclusiveness depends on
        individual data client implementation.
        # 请求时间范围的结束日期时间（UTC）。包含性取决于各个数据客户端的实现。

    """
    ...

def request_instruments(self, venue: Venue, correlation_id: UUID4, start: datetime = None, end: datetime = None) -> void:
    """
    Request all Instrument data for the given venue.

    Parameters
    ----------
    venue : Venue
        The venue for the request.
        # 请求的交易场所。
    correlation_id : UUID4
        The correlation ID for the request.
        # 请求的相关性 ID。
    start : datetime, optional
        The start datetime (UTC) of request time range (inclusive).
        # 请求时间范围的开始日期时间（UTC）（包括）。
    end : datetime, optional
        The end datetime (UTC) of request time range. The inclusiveness depends on
        individual data client implementation.
        # 请求时间范围的结束日期时间（UTC）。包含性取决于各个数据客户端的实现。

    """
    ...

def request_order_book_snapshot(self, instrument_id: InstrumentId, limit: int, correlation_id: UUID4) -> void:
    """
    Request order book snapshot data.

    Parameters
    ----------
    instrument_id : InstrumentId
        The instrument ID for the order book snapshot request.
        # 订单簿快照请求的工具 ID。
    limit : int
        The limit on the depth of the order book snapshot.
        # 订单簿快照的深度限制。
    correction_id : UUID4
        The correlation ID for the request.
        # 请求的相关性 ID。

    """
    ...

def request_quote_ticks(self, instrument_id: InstrumentId, limit: int, correlation_id: UUID4, start: datetime = None, end: datetime = None) -> void:
    """
    Request historical QuoteTick data.

    Parameters
    ----------
    instrument_id : InstrumentId
        The tick instrument ID for the request.
        # 请求的报价工具 ID。
    limit : int
        The limit for the number of returned ticks.
        # 返回的报价数量限制。
    correlation_id : UUID4
        The correlation ID for the request.
        # 请求的相关性 ID。
    start : datetime, optional
        The start datetime (UTC) of request time range (inclusive).
        # 请求时间范围的开始日期时间（UTC）（包括）。
    end : datetime, optional
        The end datetime (UTC) of request time range. The inclusiveness depends on
        individual data client implementation.
        # 请求时间范围的结束日期时间（UTC）。包含性取决于各个数据客户端的实现。

    """
    ...

def request_trade_ticks(self, instrument_id: InstrumentId, limit: int, correlation_id: UUID4, start: datetime = None, end: datetime = None) -> void:
    """
    Request historical TradeTick data.

    Parameters
    ----------
    instrument_id : InstrumentId
        The tick instrument ID for the request.
        # 请求的交易工具 ID。
    limit : int
        The limit for the number of returned ticks.
        # 返回的交易数量限制。
    correlation_id : UUID4
        The correlation ID for the request.
        # 请求的相关性 ID。
    start : datetime, optional
        The start datetime (UTC) of request time range (inclusive).
        # 请求时间范围的开始日期时间（UTC）（包括）。
    end : datetime, optional
        The end datetime (UTC) of request time range. The inclusiveness depends on
        individual data client implementation.
        # 请求时间范围的结束日期时间（UTC）。包含性取决于各个数据客户端的实现。

    """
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

async def run_after_delay(delay: float, coro: Coroutine) -> None:
    """
    Run the given coroutine after a delay.

    Parameters
    ----------
    delay : float
        The delay (seconds) before running the coroutine.
        # 运行协程之前的延迟（以秒为单位）。
    coro : Coroutine
        The coroutine to run after the initial delay.
        # 初始延迟后要运行的协程。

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
    """
    Subscribe to Bar data for the given bar type.

    Parameters
    ----------
    bar_type : BarType
        The bar type to subscribe to.
        # 要订阅的柱状图类型。

    """
    ...

def subscribe_instrument(self, instrument_id: InstrumentId) -> void:
    """
    Subscribe to the Instrument with the given instrument ID.
    # 订阅具有给定工具 ID 的工具。

    """
    ...

def subscribe_instrument_close(self, instrument_id: InstrumentId) -> void:
    """
    Subscribe to InstrumentClose updates for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The tick instrument to subscribe to.
        # 要订阅的报价工具。

    """
    ...

def subscribe_instrument_status(self, instrument_id: InstrumentId) -> void:
    """
    Subscribe to InstrumentStatus data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The tick instrument to subscribe to.
        # 要订阅的报价工具。

    """
    ...

def subscribe_instruments(self) -> void:
    """
    Subscribe to all Instrument data.
    # 订阅所有工具数据。

    """
    ...

def subscribe_order_book_deltas(self, instrument_id: InstrumentId, book_type: BookType, depth: int = 0, kwargs: dict = None) -> void:
    """
    Subscribe to OrderBookDeltas data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The order book instrument to subscribe to.
        # 要订阅的订单簿工具。
    book_type : BookType {L1_MBP, L2_MBP, L3_MBO}
        The order book type.
        # 订单簿类型。
    depth : int, optional, default None
        The maximum depth for the subscription.
        # 订阅的最大深度。
    kwargs : dict, optional
        The keyword arguments for exchange specific parameters.
        # 交易所特定参数的关键字参数。

    """
    ...

def subscribe_order_book_snapshots(self, instrument_id: InstrumentId, book_type: BookType, depth: int = 0, kwargs: dict = None) -> void:
    """
    Subscribe to OrderBook snapshots data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The order book instrument to subscribe to.
        # 要订阅的订单簿工具。
    book_type : BookType {L1_MBP, L2_MBP, L3_MBO}
        The order book level.
        # 订单簿级别。
    depth : int, optional
        The maximum depth for the order book. A depth of 0 is maximum depth.
        # 订单簿的最大深度。深度为 0 表示最大深度。
    kwargs : dict, optional
        The keyword arguments for exchange specific parameters.
        # 交易所特定参数的关键字参数。

    """
    ...

def subscribe_quote_ticks(self, instrument_id: InstrumentId) -> void:
    """
    Subscribe to QuoteTick data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The tick instrument to subscribe to.
        # 要订阅的报价工具。

    """
    ...

def subscribe_trade_ticks(self, instrument_id: InstrumentId) -> void:
    """
    Subscribe to TradeTick data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The tick instrument to subscribe to.
        # 要订阅的交易工具。

    """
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
    """
    Unsubscribe from Bar data for the given bar type.

    Parameters
    ----------
    bar_type : BarType
        The bar type to unsubscribe from.
        # 要取消订阅的柱状图类型。

    """
    ...

def unsubscribe_instrument(self, instrument_id: InstrumentId) -> void:
    """
    Unsubscribe from Instrument data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The instrument to unsubscribe from.
        # 要取消订阅的工具。

    """
    ...

def unsubscribe_instrument_close(self, instrument_id: InstrumentId) -> void:
    """
    Unsubscribe from InstrumentClose data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The tick instrument to unsubscribe from.
        # 要取消订阅的报价工具。

    """
    ...

def unsubscribe_instrument_status(self, instrument_id: InstrumentId) -> void:
    """
    Unsubscribe from InstrumentStatus data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The instrument status updates to unsubscribe from.
        # 要取消订阅的工具状态更新。

    """
    ...

def unsubscribe_instruments(self) -> void:
    """
    Unsubscribe from all Instrument data.
    # 取消订阅所有工具数据。

    """
    ...

def unsubscribe_order_book_deltas(self, instrument_id: InstrumentId) -> void:
    """
    Unsubscribe from OrderBookDeltas data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The order book instrument to unsubscribe from.
        # 要取消订阅的订单簿工具。

    """
    ...

def unsubscribe_order_book_snapshots(self, instrument_id: InstrumentId) -> void:
    """
    Unsubscribe from OrderBook snapshots data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The order book instrument to unsubscribe from.
        # 要取消订阅的订单簿工具。

    """
    ...

def unsubscribe_quote_ticks(self, instrument_id: InstrumentId) -> void:
    """
    Unsubscribe from QuoteTick data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The tick instrument to unsubscribe from.
        # 要取消订阅的报价工具。

    """
    ...

def unsubscribe_trade_ticks(self, instrument_id: InstrumentId) -> void:
    """
    Unsubscribe from TradeTick data for the given instrument ID.

    Parameters
    ----------
    instrument_id : InstrumentId
        The tick instrument ID to unsubscribe from.
        # 要取消订阅的交易工具。

    """
    ...

@property
def venue(self) -> Venue | None:
    """
    The clients venue ID (if applicable).

    Returns
    -------
    