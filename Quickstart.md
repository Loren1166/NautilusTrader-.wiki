# Quick Start
# 快速入门

NautilusTrader is a high-performance algorithmic trading platform and event-driven backtester tutorial.
NautilusTrader 是一个高性能算法交易平台和事件驱动的回测器的教程。

[View the code on GitHub](https://github.com/nautechsystems/nautilus_trader)
[在 GitHub 查看源码](https://github.com/nautechsystems/nautilus_trader)

## Overview
## 概述

This quick start tutorial will walk you through how to backtest forex data with NautilusTrader. For this, some preloaded test data is provided using the standard Nautilus persistence format (Parquet).
本快速入门教程将逐步介绍如何使用 NautilusTrader 进行外汇数据回测。为此，提供了一些使用标准 Nautilus 持久化格式 (Parquet) 的预加载测试数据。

## Prerequisites
## 前提条件

- Python 3.10 or higher installed
- 已安装 Python 3.10 及以上版本
- The latest version of NautilusTrader installed (`pip install -U nautilus_trader`)
- 已安装最新的 NautilusTrader 版本 (`pip install -U nautilus_trader`)
- JupyterLab or a similar tool installed (`pip install -U jupyterlab`)
- 已安装 JupyterLab 或类似工具 (`pip install -U jupyterlab`)

### 1. Obtain Sample Data
### 1. 获取示例数据

To save time, we have prepared a script to load sample data into the Nautilus format for use in this example. First, run the next cell to download and load the data (this will take about 1-2 minutes):
为了节省时间，我们准备了一个脚本来将示例数据加载到 Nautilus 格式中，以便在此示例中使用。首先，运行下一个单元格下载并加载数据（大约需要 1-2 分钟）：

```bash
!apt-get update && apt-get install curl -y
!curl https://raw.githubusercontent.com/nautechsystems/nautilus_data/main/nautilus_data/hist_data_to_catalog.py | python -
```

For more details on how to load data into Nautilus, refer to [the loading external data guide](https://docs.nautilus_trader.io/en/latest/data_loading.html).
有关如何将数据加载到 Nautilus 的更多详细信息，请参阅 [加载外部数据指南](https://docs.nautilus_trader.io/en/latest/data_loading.html)。

```python
from nautilus_trader.backtest.node import BacktestDataConfig
from nautilus_trader.backtest.node import BacktestEngineConfig
from nautilus_trader.backtest.node import BacktestNode
from nautilus_trader.backtest.node import BacktestRunConfig
from nautilus_trader.backtest.node import BacktestVenueConfig
from nautilus_trader.config import ImportableStrategyConfig
from nautilus_trader.config import LoggingConfig
from nautilus_trader.model.data import QuoteTick
from nautilus_trader.model.objects import Quantity
from nautilus_trader.persistence.catalog import ParquetDataCatalog
```

### 2. Set up Parquet Data Directory
### 2. 设置 Parquet 数据目录

If everything is successful, you should see a EUR/USD currency pair in the directory.
如果一切顺利，您应该能够在目录中看到一个 EUR/USD 的货币对。

```python
# You can also use a relative path, e.g., `ParquetDataCatalog("./catalog")`,
# for example, if you are running this notebook after setting up the data from the docs.
# catalog = ParquetDataCatalog("./catalog")
# 您也可以使用相对路径，例如 `ParquetDataCatalog("./catalog")`，
# 例如，如果您在从文档设置数据后运行此笔记本。
catalog = ParquetDataCatalog.from_env()
catalog.instruments()
```

### 3. Write a Trading Strategy
### 3. 编写交易策略

NautilusTrader includes many built-in indicators. In this example, we will use the MACD indicator to build a simple trading strategy.
NautilusTrader 包含许多内置的指标，在本示例中我们将使用 MACD 指标来构建一个简单的交易策略。

You can read more about [MACD](https://www.investopedia.com/terms/m/macd.asp) here, which is provided just as an example and doesn't guarantee any trading profits. In this example, we manually pass the received `QuoteTick` to the indicator in the `on_quote_tick` method.
您可以在此处阅读更多关于 [MACD](https://www.investopedia.com/terms/m/macd.asp) 的内容，该指标仅作为示例，不保证任何交易收益。在本示例中，我们手动将收到的 `QuoteTick` 传递给 `on_quote_tick` 方法中的指标。

```python
from nautilus_trader.core.message import Event
from nautilus_trader.indicators.macd import MovingAverageConvergenceDivergence
from nautilus_trader.model.enums import OrderSide
from nautilus_trader.model.enums import PositionSide
from nautilus_trader.model.enums import PriceType
from nautilus_trader.model.events import PositionOpened
from nautilus_trader.model.identifiers import InstrumentId
from nautilus_trader.model.position import Position
from nautilus_trader.trading.strategy import Strategy
from nautilus_trader.trading.strategy import StrategyConfig

class MACDConfig(StrategyConfig):
    instrument_id: InstrumentId
    fast_period: int = 12
    slow_period: int = 26
    trade_size: int = 1_000_000
    entry_threshold: float = 0.00010

class MACDStrategy(Strategy):
    def __init__(self, config: MACDConfig):
        super().__init__(config=config)
        self.macd = MovingAverageConvergenceDivergence(
            fast_period=config.fast_period, slow_period=config.slow_period, price_type=PriceType.MID
        )
        self.entry_threshold = config.entry_threshold
        self.instrument_id = config.instrument_id
        self.trade_size = Quantity.from_int(config.trade_size)
        self.position: Position | None = None

    def on_start(self):
        self.subscribe_quote_ticks(instrument_id=self.instrument_id)

    def on_stop(self):
        self.close_all_positions(self.instrument_id)
        self.unsubscribe_quote_ticks(instrument_id=self.instrument_id)

    def on_quote_tick(self, tick: QuoteTick):
        self.macd.handle_quote_tick(tick)

        if not self.macd.initialized:
            return

        self.check_for_entry()
        self.check_for_exit()

    def on_event(self, event: Event):
        if isinstance(event, PositionOpened):
            self.position = self.cache.position(event.position_id)

    def check_for_entry(self):
        if self.macd.value > self.entry_threshold:
            if self.position and self.position.side == PositionSide.LONG:
                return

            order = self.order_factory.market(
                instrument_id=self.instrument_id,
                order_side=OrderSide.BUY,
                quantity=self.trade_size,
            )
            self.submit_order(order)

        elif self.macd.value < -self.entry_threshold:
            if self.position and self.position.side == PositionSide.SHORT:
                return

            order = self.order_factory.market(
                instrument_id=self.instrument_id,
                order_side=OrderSide.SELL,
                quantity=self.trade_size,
            )
            self.submit_order(order)

    def check_for_exit(self):
        if self.macd.value >= 0.0:
            if self.position and self.position.side == PositionSide.SHORT:
                self.close_position(self.position)
        else:
            if self.position and self.position.side == PositionSide.LONG:
                self.close_position(self.position)

    def on_dispose(self):
        pass
```

### Configure the Backtest
### 配置回测

Now that we have a trading strategy and data, we can start configuring the backtest run. Nautilus uses `BacktestNode` to coordinate backtest runs, which requires some setup. While this process may seem a bit complex, it is necessary for the powerful functionality that Nautilus pursues.
现在我们有了交易策略和数据，我们可以开始配置回测运行。Nautilus 使用 `BacktestNode` 来协调回测运行，这需要一些设置。这一过程可能看起来有点复杂，但这是 Nautilus 追求的强大功能所必须的。

To configure the `BacktestNode`, we first need to create an instance of `BacktestRunConfig`, setting up the following (minimal) backtest settings:
要配置 `BacktestNode`，我们首先需要创建 `BacktestRunConfig` 的实例，配置以下（最小）回测设置：

- `engine`: The engine of the backtest, representing our core system, which will also contain our strategy
- `engine`: 回测的引擎，表示我们的核心系统，它还将包含我们的策略
- `venues`: The simulated venues (exchanges or brokers) available during the backtest
- `venues`: 回测中可用的模拟场所（交易所或经纪商）
- `data`: The input data we wish to use in the backtest
- `data`: 我们希望在回测中使用的输入数据

This setup will now allow us to

 run a backtest using the `BacktestNode` with the provided configuration.
这个设置现在允许我们使用提供的配置通过 `BacktestNode` 运行回测。

```python
engine = BacktestEngineConfig(
    strategies=[
        ImportableStrategyConfig(
            dotted_path="MACDStrategy",
            config=MACDConfig(
                instrument_id=InstrumentId("EUR_USD"),
            ),
        )
    ],
    logging=LoggingConfig(log_level="ERROR"),
)

venue = BacktestVenueConfig(
    venue_id=Venue("SIM"),
    account_balance=Quantity.from_float(1_000_000),
)
data = BacktestDataConfig(
    catalog=catalog,
    instrument_id=InstrumentId("EUR_USD"),
    events=[
        QuoteTick,
    ],
    start_time=pd.Timestamp("2023-01-01"),
    end_time=pd.Timestamp("2023-02-01"),
)

config = BacktestRunConfig(
    engine=engine,
    venues=[venue],
    data=[data],
    logging=LoggingConfig(log_level="ERROR"),
)
```

### 7. Run the Backtest
### 7. 运行回测

Now we can pass various configurations to `BacktestRunConfig`. This object now contains the full configuration for our backtest.
现在我们可以将各种配置传递给 `BacktestRunConfig`。此对象现在包含了我们回测的完整配置。

```python
config = BacktestRunConfig(
    engine=engine,
    venues=[venue],
    data=[data],
)
```

The `BacktestNode` class will coordinate the backtest runs. This separation of configuration and execution allows `BacktestNode` to run multiple configurations (with different parameters or data batches). Now we're ready to run some backtests.
`BacktestNode` 类将协调回测的运行。配置与执行的这种分离使得 `BacktestNode` 可以运行多个配置（不同的参数或数据批次）。现在我们准备运行一些回测。

```python
from nautilus_trader.backtest.results import BacktestResult

node = BacktestNode(configs=[config])

results: list[BacktestResult] = node.run()
```

### 8. Analyze Results
### 8. 分析结果

Once the run is complete, we can also query the `BacktestEngine` used internally by the backtest node directly by using the run configuration ID.
运行完成后，我们还可以通过使用运行配置 ID 直接查询回测节点内部使用的 `BacktestEngine`。

The `BacktestEngine` can provide additional reporting and information.
`BacktestEngine` 可以提供额外的报告和信息。

```python
from nautilus_trader.backtest.engine import BacktestEngine
from nautilus_trader.model.identifiers import Venue

engine: BacktestEngine = node.get_engine(config.id)

engine.trader.generate_order_fills_report()

engine.trader.generate_positions_report()

engine.trader.generate_account_report(Venue("SIM"))
```

---

Previous step: [Installation](installation.md)  
Next step: [Advanced Backtesting API](high-level-backtest.md)
上一步: [安装](installation.md)  
下一步: [回测（高级API）](high-level-backtest.md)