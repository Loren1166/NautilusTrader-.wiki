# Strategies
## 策略
The heart of the NautilusTrader user experience is in writing and working with trading strategies. Defining a trading strategy is achieved by inheriting the Strategy class, and implementing the methods required by the users trading strategy logic.

NautilusTrader用户体验的核心在于编写和使用交易策略。定义交易策略通过继承Strategy类并实现用户交易策略逻辑所需的方法来完成。

Strategies can be added to Nautilus systems with any environment context and will start sending commands and receiving events based on their logic as soon as the system starts.

策略可以在任何环境上下文中添加到Nautilus系统，并将在系统启动后立即根据其逻辑开始发送命令和接收事件。

Using the basic building blocks of data ingest, event handling, and order management (which we will discuss below), it's possible to implement any type of trading strategy including directional, momentum, re-balancing, pairs, market making etc.

利用数据获取、事件处理和订单管理的基本构建块（我们将在下面讨论），可以实现任何类型的交易策略，包括方向性、动量、再平衡、配对、做市等。

### info
See the Strategy API Reference for a complete description of all available methods.

### 信息
请参阅策略API参考以获取所有可用方法的完整描述。

There are two main parts of a Nautilus trading strategy:

Nautilus交易策略主要由两个部分组成：

- The strategy implementation itself, defined by inheriting the Strategy class
- 策略实现本身，通过继承Strategy类定义
- The optional strategy configuration, defined by inheriting the StrategyConfig class
- 可选的策略配置，通过继承StrategyConfig类定义

### tip
Once a strategy is defined, the same source can be used for backtesting and live trading.

### 提示
一旦定义了策略，可以使用相同的源进行回测和实盘交易。

The main capabilities of a strategy include:

策略的主要功能包括：

- Historical data requests
- 历史数据请求
- Live data feed subscriptions
- 实时数据订阅
- Setting time alerts or timers
- 设置时间提醒或定时器
- Cache access
- 缓存访问
- Portfolio access
- 投资组合访问
- Creating and managing orders and positions
- 创建和管理订单和头寸

## Strategy implementation
### 策略实现
Since a trading strategy is a class which inherits from Strategy, you must define a constructor where you can handle initialization. Minimally the base/super class needs to be initialized:

由于交易策略是一个继承自Strategy的类，您必须定义一个构造函数来处理初始化。最少需要初始化基类/超类：

```python
from nautilus_trader.trading.strategy import Strategy

class MyStrategy(Strategy):
    def __init__(self) -> None:
        super().__init__()  # <-- the super class must be called to initialize the strategy
```

从这里，您可以根据状态转换和事件的需要实现处理程序。

### warning
Do not call components such as clock and logger in the __init__ constructor (which is prior to registration). This is because the systems clock and logging system have not yet been initialized.

### 警告
请勿在__init__构造函数中调用时钟和日志记录器等组件（该构造函数是在注册之前）。这是因为系统的时钟和日志记录系统尚未初始化。

## Handlers
### 处理程序
Handlers are methods within the Strategy class which may perform actions based on different types of events or on state changes. These methods are named with the prefix on_*. You can choose to implement any or all of these handler methods depending on the specific goals and needs of your strategy.

处理程序是Strategy类中的方法，可以根据不同类型的事件或状态变化执行操作。这些方法以前缀on_*命名。您可以根据策略的具体目标和需求选择实现其中任何或所有处理程序方法。

The purpose of having multiple handlers for similar types of events is to provide flexibility in handling granularity. This means that you can choose to respond to specific events with a dedicated handler, or use a more generic handler to react to a range of related events (using typical switch statement logic). The handlers are called in sequence from the most specific to the most general.

为类似类型事件设置多个处理程序的目的是提供处理粒度的灵活性。这意味着您可以选择使用专用处理程序响应特定事件，或使用更通用的处理程序来响应一系列相关事件（使用典型的switch语句逻辑）。处理程序按从最具体到最一般的顺序调用。

### Stateful actions
These handlers are triggered by lifecycle state changes of the Strategy. It's recommended to:

### 状态动作
这些处理程序由策略的生命周期状态变化触发。建议：

- Use the on_start method to initialize your strategy (e.g., fetch instruments, subscribe to data)
- 使用on_start方法初始化您的策略（例如，获取工具、订阅数据）
- Use the on_stop method for cleanup tasks (e.g., cancel open orders, close open positions, unsubscribe from data)
- 使用on_stop方法进行清理任务（例如，取消未完成的订单、关闭未平仓位、取消数据订阅）

```python
def on_start(self) -> None:
def on_stop(self) -> None:
def on_resume(self) -> None:
def on_reset(self) -> None:
def on_dispose(self) -> None:
def on_degrade(self) -> None:
def on_fault(self) -> None:
def on_save(self) -> dict[str, bytes]:  # Returns user-defined dictionary of state to be saved
def on_load(self, state: dict[str, bytes]) -> None:
```

## Data handling
### 数据处理
These handlers receive data updates, including built-in market data and custom user-defined data. You can use these handlers to define actions upon receiving data object instances.

这些处理程序接收数据更新，包括内置市场数据和用户自定义数据。您可以使用这些处理程序在接收数据对象实例时定义操作。

```python
from nautilus_trader.core.data import Data
from nautilus_trader.model.book import OrderBook
from nautilus_trader.model.data import Bar
from nautilus_trader.model.data import QuoteTick
from nautilus_trader.model.data import TradeTick
from nautilus_trader.model.data import OrderBookDeltas
from nautilus_trader.model.data import InstrumentClose
from nautilus_trader.model.data import InstrumentStatus
from nautilus_trader.model.instruments import Instrument

def on_order_book_deltas(self, deltas: OrderBookDeltas) -> None:
def on_order_book(self, order_book: OrderBook) -> None:
def on_quote_tick(self, tick: QuoteTick) -> None:
def on_trade_tick(self, tick: TradeTick) -> None:
def on_bar(self, bar: Bar) -> None:
def on_instrument(self, instrument: Instrument) -> None:
def on_instrument_status(self, data: InstrumentStatus) -> None:
def on_instrument_close(self, data: InstrumentClose) -> None:
def on_historical_data(self, data: Data) -> None:
def on_data(self, data: Data) -> None:  # Custom data passed to this handler
```

## Order management
### 订单管理
These handlers receive events related to orders. OrderEvent type messages are passed to handlers in the following sequence:

这些处理程序接收与订单相关的事件。OrderEvent类型消息按以下顺序传递给处理程序：

- Specific handler (e.g., on_order_accepted, on_order_rejected, etc.)
- 特定处理程序（例如，on_order_accepted、on_order_rejected等）
- on_order_event(...)
- on_event(...)

```python
from nautilus_trader.model.events import OrderAccepted
from nautilus_trader.model.events import OrderCanceled
from nautilus_trader.model.events import OrderCancelRejected
from nautilus_trader.model.events import OrderDenied
from nautilus_trader.model.events import OrderEmulated
from nautilus_trader.model.events import OrderEvent
from nautilus_trader.model.events import OrderExpired
from nautilus_trader.model.events import OrderFilled
from nautilus_trader.model.events import OrderInitialized
from nautilus_trader.model.events import OrderModifyRejected
from nautilus_trader.model.events import OrderPendingCancel
from nautilus_trader.model.events import OrderPendingUpdate
from nautilus_trader.model.events import OrderRejected
from nautilus_trader.model.events import OrderReleased
from nautilus_trader.model.events import OrderSubmitted
from nautilus_trader.model.events import OrderTriggered
from nautilus_trader.model.events import OrderUpdated

def on_order_initialized(self, event: OrderInitialized) -> None:
def on_order_denied(self, event: OrderDenied) -> None:
def on_order_emulated(self, event: OrderEmulated) -> None:
def on_order_released(self, event: OrderReleased) -> None:
def on_order_submitted(self, event: OrderSubmitted) -> None:
def on_order_rejected(self, event: OrderRejected) -> None:
def on_order_accepted(self, event: OrderAccepted) -> None:
def on_order_canceled(self, event: OrderCanceled) -> None:
def on_order_expired(self, event: OrderExpired) ->



 None:
def on_order_filled(self, event: OrderFilled) -> None:
def on_order_pending_update(self, event: OrderPendingUpdate) -> None:
def on_order_pending_cancel(self, event: OrderPendingCancel) -> None:
def on_order_modify_rejected(self, event: OrderModifyRejected) -> None:
def on_order_triggered(self, event: OrderTriggered) -> None:
def on_order_event(self, event: OrderEvent) -> None:
def on_event(self, event: OrderEvent) -> None:  # Generic handler for all order events
```

## Summary
### 摘要
When writing a trading strategy in NautilusTrader, you have the ability to implement a wide range of event handlers that react to lifecycle state changes, data updates, and order events. Understanding the purpose and usage of these handlers is key to building effective and responsive trading strategies.

在NautilusTrader中编写交易策略时，您可以实现广泛的事件处理程序，以响应生命周期状态变化、数据更新和订单事件。理解这些处理程序的目的和用法是构建有效和响应迅速的交易策略的关键。