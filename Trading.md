## Trading  交易

The trading subpackage groups all trading domain specific components and tooling.  
交易子包将所有特定于交易领域的组件和工具分组在一起。

This is a top-level package where the majority of users will interface with the framework. Custom trading strategies can be implemented by inheriting from the Strategy base class.  
这是一个顶级包，大多数用户将通过它与框架进行交互。自定义交易策略可以通过继承策略基类来实现。

## class Controller 控制器
```python
class Controller(Actor):
    """
    The base class for all trader controllers. 
    所有交易者控制器的基类。

    Parameters:
        trader (Trader) – The reference to the trader instance to control. 
        trader (Trader) - 要控制的交易者实例的引用。
        config (ActorConfig , optional) – The configuration for the controller 
        config (ActorConfig，可选) - 控制器的配置
    Raises:
        TypeError – If config is not of type ActorConfig. 
        TypeError - 如果 config 的类型不是 ActorConfig。
    """

    def create_actor(self, actor: "Actor", start: bool = True) -> None:
        """
        Add the given actor to the controlled trader. 
        将给定的 actor 添加到受控交易者。

        Parameters:
            actor (Actor) – The actor to add. 
            actor (Actor) - 要添加的 actor。
            start (bool , default True) – If the actor should be started immediately. 
            start (bool，默认 True) - 如果 actor 应立即启动。
        Raises:
            ValueError – If actor.state is RUNNING or DISPOSED. 
            ValueError - 如果 actor.state 为 RUNNING 或 DISPOSED。
            RuntimeError – If actor is already registered with the trader. 
            RuntimeError - 如果 actor 已在交易者处注册。
        """
        ...

    def create_strategy(self, strategy: "Strategy", start: bool = True) -> None:
        """
        Add the given strategy to the controlled trader. 
        将给定的策略添加到受控交易者。

        Parameters:
            strategy (Strategy) – The strategy to add. 
            strategy (Strategy) - 要添加的策略。
            start (bool , default True) – If the strategy should be started immediately. 
            start (bool，默认 True) - 如果策略应立即启动。
        Raises:
            ValueError – If strategy.state is RUNNING or DISPOSED. 
            ValueError - 如果 strategy.state 为 RUNNING 或 DISPOSED。
            RuntimeError – If strategy is already registered with the trader. 
            RuntimeError - 如果策略已在交易者处注册。
        """
        ...

    def start_actor(self, actor: "Actor") -> None:
        """
        Start the given actor. 
        启动给定的 actor。

        Will log a warning if the actor is already RUNNING. 
        如果 actor 已经在运行，将记录一条警告。

        Raises:
            ValueError – If actor is not already registered with the trader. 
            ValueError - 如果 actor 尚未在交易者处注册。
        """
        ...

    def start_strategy(self, strategy: "Strategy") -> None:
        """
        Start the given strategy. 
        启动给定的策略。

        Will log a warning if the strategy is already RUNNING. 
        如果策略已经在运行，将记录一条警告。

        Raises:
            ValueError – If strategy is not already registered with the trader. 
            ValueError - 如果策略尚未在交易者处注册。
        """
        ...

    def stop_actor(self, actor: "Actor") -> None:
        """
        Stop the given actor. 
        停止给定的 actor。

        Will log a warning if the actor is not RUNNING. 
        如果 actor 未在运行，将记录一条警告。

        Parameters:
            actor (Actor) – The actor to stop. 
            actor (Actor) - 要停止的 actor。
        Raises:
            ValueError – If actor is not already registered with the trader. 
            ValueError - 如果 actor 尚未在交易者处注册。
        """
        ...

    def stop_strategy(self, strategy: "Strategy") -> None:
        """
        Stop the given strategy. 
        停止给定的策略。

        Will log a warning if the strategy is not RUNNING. 
        如果策略未在运行，将记录一条警告。

        Parameters:
            strategy (Strategy) – The strategy to stop. 
            strategy (Strategy) - 要停止的策略。
        Raises:
            ValueError – If strategy is not already registered with the trader. 
            ValueError - 如果策略尚未在交易者处注册。
        """
        ...

    def remove_actor(self, actor: "Actor") -> None:
        """
        Remove the given actor. 
        移除给定的 actor。

        Will stop the actor first if state is RUNNING. 
        如果状态为 RUNNING，将首先停止 actor。

        Parameters:
            actor (Actor) – The actor to remove. 
            actor (Actor) - 要移除的 actor。
        Raises:
            ValueError – If actor is not already registered with the trader. 
            ValueError - 如果 actor 尚未在交易者处注册。
        """
        ...

    def remove_strategy(self, strategy: "Strategy") -> None:
        """
        Remove the given strategy. 
        移除给定的策略。

        Will stop the strategy first if state is RUNNING. 
        如果状态为 RUNNING，将首先停止策略。

        Parameters:
            strategy (Strategy) – The strategy to remove. 
            strategy (Strategy) - 要移除的策略。
        Raises:
            ValueError – If strategy is not already registered with the trader. 
            ValueError - 如果策略尚未在交易者处注册。
        """
        ...
```

## class Strategy 策略
```python
class Strategy(Actor):
    """
    Strategy(config: StrategyConfig | None = None)

    The base class for all trading strategies. 
    所有交易策略的基类。

    This class allows traders to implement their own customized trading strategies. A trading strategy can configure its own order management system type, which determines how positions are handled by the ExecutionEngine. 
    此类允许交易者实现自己的自定义交易策略。交易策略可以配置自己的订单管理系统类型，该类型决定了 ExecutionEngine 如何处理头寸。

    Strategy OMS (Order Management System) types: : 
    策略 OMS（订单管理系统）类型：：
     - UNSPECIFIED: No specific type has been configured, will therefore default to the native OMS type for each venue. 

    HEDGING: A position ID will be assigned for each new position which is opened per instrument. 
    HEDGING：每个金融工具的每个新开仓头寸都将分配一个头寸 ID。
    NETTING: There will only be a single position for the strategy per instrument. The position ID naming convention is {instrument_id}-{strategy_id}. 
    NETTING：每个金融工具的每个策略只有一个头寸。头寸 ID 的命名约定为 {instrument_id}-{strategy_id}。
    Parameters:
        config (StrategyConfig , optional) – The trading strategy configuration. 
        config (StrategyConfig，可选) - 交易策略配置。
    Raises:
        TypeError – If config is not of type StrategyConfig. 
        TypeError - 如果 config 的类型不是 StrategyConfig。
    WARNING
        This class should not be used directly, but through a concrete subclass. 
        此类不应直接使用，而应通过具体的子类使用。
        Do not call components such as clock and logger in the __init__ prior to registration. 
        在注册之前，不要在 __init__ 中调用时钟和日志记录器等组件。
    """

    def cancel_all_orders(
        self,
        instrument_id: "InstrumentId",
        order_side: "OrderSide" = OrderSide.NO_ORDER_SIDE,
        client_id: "ClientId" = None,
    ) -> None:
        """
        Cancel all orders for this strategy for the given instrument ID. 
        取消此策略针对给定金融工具 ID 的所有订单。

        A CancelAllOrders command will be created and then sent to both the OrderEmulator and the ExecutionEngine. 
        将创建一个 CancelAllOrders 命令，然后将其发送到 OrderEmulator 和 ExecutionEngine。

        Parameters:
            instrument_id (InstrumentId) – The instrument for the orders to cancel. 
            instrument_id (InstrumentId) - 要取消订单的金融工具。
            order_side (OrderSide, default NO_ORDER_SIDE (both sides)) – The side of the orders to cancel. 
            order_side (OrderSide，默认 NO_ORDER_SIDE（双边）) - 要取消订单的方向。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID. 
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从金融工具 ID 中的交易场所推断出来。
        """
        ...

    def cancel_gtd_expiry(self, order: "Order") -> None:
        """
        Cancel the managed GTD expiry for the given order. 
        取消给定订单的托管 GTD 到期。

        If there is no current GTD expiry timer, then an error will be logged. 
        如果没有当前的 GTD 到期计时器，则会记录一个错误。

        Parameters:
            order (Order) – The order to cancel the GTD expiry for. 
            order (Order) - 要取消 GTD 到期的订单。
        """
        ...

    def cancel_order(self, order: "Order", client_id: "ClientId" = None) -> None:
        """
        Cancel the given order with optional routing instructions. 
        取消给定订单，并使用可选的路由指令。

        A CancelOrder command will be created and then sent to either the OrderEmulator or the ExecutionEngine (depending on whether the order is emulated). 
        将创建一个 CancelOrder 命令，然后将其发送到 OrderEmulator 或 ExecutionEngine（取决于订单是否被模拟）。

        Parameters:
            order (Order) – The order to cancel. 
            order (Order) - 要取消的订单。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID. 
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从金融工具 ID 中的交易场所推断出来。
        """
        ...

    def cancel_orders(self, orders: list, client_id: "ClientId" = None) -> None:
        """
        Batch cancel the given list of orders with optional routing instructions. 
        批量取消给定的订单列表，并使用可选的路由指令。

        For each order in the list, a CancelOrder command will be created and added to a BatchCancelOrders command. This command is then sent to the ExecutionEngine. 
        对于列表中的每个订单，将创建一个 CancelOrder 命令并将其添加到 BatchCancelOrders 命令中。然后将此命令发送到 ExecutionEngine。

        Logs an error if the orders list contains local/emulated orders. 
        如果 orders 列表包含本地/模拟订单，则会记录一个错误。

        Parameters:
            orders (list [Order ]) – The orders to cancel. 
            orders (list [Order ]) - 要取消的订单。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID. 
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从金融工具 ID 中的交易场所推断出来。
        Raises:
            ValueError – If orders is empty. 
            ValueError - 如果 orders 为空。
            TypeError – If orders contains a type other than Order. 
            TypeError - 如果 orders 包含 Order 以外的类型。
        """
        ...

    def change_id(self, strategy_id: "StrategyId") -> None:
        """
        Change the strategies identifier to the given strategy_id. 
        将策略标识符更改为给定的 strategy_id。

        Parameters:
            strategy_id (StrategyId) – The new strategy ID to change to. 
            strategy_id (StrategyId) - 要更改为的新策略 ID。
        """
        ...

    def change_order_id_tag(self, order_id_tag: str) -> None:
        """
        Change the order identifier tag to the given order_id_tag. 
        将订单标识符标签更改为给定的 order_id_tag。

        Parameters:
            order_id_tag (str) – The new order ID tag to change to. 
            order_id_tag (str) - 要更改为的新订单 ID 标签。
        """
        ...

    def close_all_positions(
        self,
        instrument_id: "InstrumentId",
        position_side: "PositionSide" = PositionSide.NO_POSITION_SIDE,
        client_id: "ClientId" = None,
        tags: list = None,
    ) -> None:
        """
        Close all positions for the given instrument ID for this strategy. 
        平仓此策略针对给定金融工具 ID 的所有头寸。

        Parameters:
            instrument_id (InstrumentId) – The instrument for the positions to close. 
            instrument_id (InstrumentId) - 要平仓头寸的金融工具。
            position_side (PositionSide, default NO_POSITION_SIDE (both sides)) – The side of the positions to close. 
            position_side (PositionSide，默认 NO_POSITION_SIDE（双边）) - 要平仓头寸的方向。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID. 
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从金融工具 ID 中的交易场所推断出来。
            tags (list *[*str ] , optional) – The tags for the market orders closing the positions. 
            tags (list *[*str ]，可选) - 平仓头寸的市价单的标签。
        """
        ...

    def close_position(self, position: "Position", client_id: "ClientId" = None, tags: list = None) -> None:
        """
        Close the given position. 
        平仓给定的头寸。

        A closing MarketOrder for the position will be created, and then sent to the ExecutionEngine via a SubmitOrder command. 
        将为该头寸创建一个平仓市价单，然后通过 SubmitOrder 命令将其发送到 ExecutionEngine。

        Parameters:
            position (Position) – The position to close. 
            position (Position) - 要平仓的头寸。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID. 
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从金融工具 ID 中的交易场所推断出来。
            tags (list *[*str ] , optional) – The tags for the market order closing the position. 
            tags (list *[*str ]，可选) - 平仓头寸的市价单的标签。
        """
        ...

    @property
    def external_order_claims(self) -> list["InstrumentId"]:
        """
        The external order claims instrument IDs for the strategy. 
        策略的外部订单声明金融工具 ID。

        Returns:
            list[InstrumentId]
        """
        ...

    def handle_event(self, event: "Event") -> None:
        """
        Handle the given event. 
        处理给定的事件。

        If state is RUNNING then passes to on_event. 
        如果状态为 RUNNING，则传递给 on_event。

        Parameters:
            event (Event) – The event received. 
            event (Event) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    @property
    def manage_contingent_orders(self) -> bool:
        """
        If contingent orders should be managed automatically by the strategy. 
        如果策略应自动管理条件单。

        Returns:
            bool
        """
        ...

    @property
    def manage_gtd_expiry(self) -> bool:
        """
        If all order GTD time in force expirations should be managed automatically by the strategy. 
        如果策略应自动管理所有订单的 GTD 有效时间到期。

        Returns:
            bool
        """
        ...

    def modify_order(
        self,
        order: "Order",
        quantity: "Quantity" = None,
        price: "Price" = None,
        trigger_price: "Price" = None,
        client_id: "ClientId" = None,
    ) -> None:
        """
        Modify the given order with optional parameters and routing instructions. 
        修改给定的订单，并使用可选的参数和路由指令。

        An ModifyOrder command will be created and then sent to either the OrderEmulator or the RiskEngine (depending on whether the order is emulated). 
        将创建一个 ModifyOrder 命令，然后将其发送到 OrderEmulator 或 RiskEngine（取决于订单是否被模拟）。

        At least one value must differ from the original order for the command to be valid. 
        至少有一个值必须与原始订单不同，命令才有效。

        Will use an Order Cancel/Replace Request (a.k.a Order Modification) for FIX protocols, otherwise if order update is not available for the API, then will cancel and replace with a new order using the original ClientOrderId. 
        将对 FIX 协议使用订单取消/替换请求（也称为订单修改），否则，如果 API 不支持订单更新，则将使用原始 ClientOrderId 取消并替换为新订单。

        Parameters:
            order (Order) – The order to update. 
            order (Order) - 要更新的订单。
            quantity (Quantity , optional) – The updated quantity for the given order. 
            quantity (Quantity，可选) - 给定订单的更新数量。
            price (Price , optional) – The updated price for the given order (if applicable). 
            price (Price，可选) - 给定订单的更新价格（如果适用）。
            trigger_price (Price , optional) – The updated trigger price for the given order (if applicable). 
            trigger_price (Price，可选) - 给定订单的更新触发价格（如果适用）。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID. 
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从金融工具 ID 中的交易场所推断出来。
        Raises:
            ValueError – If price is not None and order does not have a price. 
            ValueError - 如果 price 不为 None 且订单没有价格。
            ValueError – If trigger is not None and order does not have a trigger_price. 
            ValueError - 如果 trigger 不为 None 且订单没有 trigger_price。
        WARNING
            If the order is already closed or at PENDING_CANCEL status then the command will not be generated, and a warning will be logged. 
            如果订单已平仓或处于 PENDING_CANCEL 状态，则不会生成命令，并将记录一条警告。
        """
        ...

    @property
    def oms_type(self) -> "OmsType":
        """
        The order management system for the strategy. 
        策略的订单管理系统。

        Returns:
            OmsType
        """
        ...

    def on_order_accepted(self, event: "OrderAccepted") -> None:
        """
        Actions to be performed when running and receives an order accepted event. 
        运行并收到订单接受事件时要执行的操作。

        Parameters:
            event (OrderAccepted) – The event received. 
            event (OrderAccepted) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_cancel_rejected(self, event: "OrderCancelRejected") -> None:
        """
        Actions to be performed when running and receives an order cancel rejected event. 
        运行并收到订单取消拒绝事件时要执行的操作。

        Parameters:
            event (OrderCancelRejected) – The event received. 
            event (OrderCancelRejected) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_canceled(self, event: "OrderCanceled") -> None:
        """
        Actions to be performed when running and receives an order canceled event. 
        运行并收到订单取消事件时要执行的操作。

        Parameters:
            event (OrderCanceled) – The event received. 
            event (OrderCanceled) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_denied(self, event: "OrderDenied") -> None:
        """
        Actions to be performed when running and receives an order denied event. 
        运行并收到订单拒绝事件时要执行的操作。

        Parameters:
            event (OrderDenied) – The event received. 
            event (OrderDenied) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_emulated(self, event: "OrderEmulated") -> None:
        """
        Actions to be performed when running and receives an order initialized event. 
        运行并收到订单初始化事件时要执行的操作。

        Parameters:
            event (OrderEmulated) – The event received. 
            event (OrderEmulated) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_event(self, event: "OrderEvent") -> None:
        """
        Actions to be performed when running and receives an order event. 
        运行并收到订单事件时要执行的操作。

        Parameters:
            event (OrderEvent) – The event received. 
            event (OrderEvent) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_expired(self, event: "OrderExpired") -> None:
        """
        Actions to be performed when running and receives an order expired event. 
        运行并收到订单过期事件时要执行的操作。

        Parameters:
            event (OrderExpired) – The event received. 
            event (OrderExpired) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_filled(self, event: "OrderFilled") -> None:
        """
        Actions to be performed when running and receives an order filled event. 
        运行并收到订单成交事件时要执行的操作。

        Parameters:
            event (OrderFilled) – The event received. 
            event (OrderFilled) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_initialized(self, event: "OrderInitialized") -> None:
        """
        Actions to be performed when running and receives an order initialized event. 
        运行并收到订单初始化事件时要执行的操作。

        Parameters:
            event (OrderInitialized) – The event received. 
            event (OrderInitialized) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_modify_rejected(self, event: "OrderModifyRejected") -> None:
        """
        Actions to be performed when running and receives an order modify rejected event. 
        运行并收到订单修改拒绝事件时要执行的操作。

        Parameters:
            event (OrderModifyRejected) – The event received. 
            event (OrderModifyRejected) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_pending_cancel(self, event: "OrderPendingCancel") -> None:
        """
        Actions to be performed when running and receives an order pending cancel event. 
        运行并收到订单待取消事件时要执行的操作。

        Parameters:
            event (OrderPendingCancel) – The event received. 
            event (OrderPendingCancel) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_pending_update(self, event: "OrderPendingUpdate") -> None:
        """
        Actions to be performed when running and receives an order pending update event. 
        运行并收到订单待更新事件时要执行的操作。

        Parameters:
            event (OrderPendingUpdate) – The event received. 
            event (OrderPendingUpdate) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_rejected(self, event: "OrderRejected") -> None:
        """
        Actions to be performed when running and receives an order rejected event. 
        运行并收到订单拒绝事件时要执行的操作。

        Parameters:
            event (OrderRejected) – The event received. 
            event (OrderRejected) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_released(self, event: "OrderReleased") -> None:
        """
        Actions to be performed when running and receives an order released event. 
        运行并收到订单释放事件时要执行的操作。

        Parameters:
            event (OrderReleased) – The event received. 
            event (OrderReleased) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_submitted(self, event: "OrderSubmitted") -> None:
        """
        Actions to be performed when running and receives an order submitted event. 
        运行并收到订单提交事件时要执行的操作。

        Parameters:
            event (OrderSubmitted) – The event received. 
            event (OrderSubmitted) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_triggered(self, event: "OrderTriggered") -> None:
        """
        Actions to be performed when running and receives an order triggered event. 
        运行并收到订单触发事件时要执行的操作。

        Parameters:
            event (OrderTriggered) – The event received. 
            event (OrderTriggered) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_order_updated(self, event: "OrderUpdated") -> None:
        """
        Actions to be performed when running and receives an order updated event. 
        运行并收到订单更新事件时要执行的操作。

        Parameters:
            event (OrderUpdated) – The event received. 
            event (OrderUpdated) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_position_changed(self, event: "PositionChanged") -> None:
        """
        Actions to be performed when running and receives a position changed event. 
        运行并收到头寸更改事件时要执行的操作。

        Parameters:
            event (PositionChanged) – The event received. 
            event (PositionChanged) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_position_closed(self, event: "PositionClosed") -> None:
        """
        Actions to be performed when running and receives a position closed event. 
        运行并收到头寸平仓事件时要执行的操作。

        Parameters:
            event (PositionClosed) – The event received. 
            event (PositionClosed) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_position_event(self, event: "PositionEvent") -> None:
        """
        Actions to be performed when running and receives a position event. 
        运行并收到头寸事件时要执行的操作。

        Parameters:
            event (PositionEvent) – The event received. 
            event (PositionEvent) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_position_opened(self, event: "PositionOpened") -> None:
        """
        Actions to be performed when running and receives a position opened event. 
        运行并收到头寸开仓事件时要执行的操作。

        Parameters:
            event (PositionOpened) – The event received. 
            event (PositionOpened) - 收到的事件。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def on_reset(self) -> None:
        ...

    def on_resume(self) -> None:
        ...

    def on_start(self) -> None:
        ...

    def on_stop(self) -> None:
        ...

    @property
    def order_factory(self) -> "OrderFactory":
        """
        The order factory for the strategy. 
        策略的订单工厂。

        Returns:
            OrderFactory
        """
        ...

    @property
    def order_id_tag(self) -> str:
        """
        The order ID tag for the strategy. 
        策略的订单 ID 标签。

        Returns:
            str
        """
        ...

    def query_order(self, order: "Order", client_id: "ClientId" = None) -> None:
        """
        Query the given order with optional routing instructions. 
        查询给定的订单，并使用可选的路由指令。

        A QueryOrder command will be created and then sent to the ExecutionEngine. 
        将创建一个 QueryOrder 命令，然后将其发送到 ExecutionEngine。

        Logs an error if no VenueOrderId has been assigned to the order. 
        如果订单没有分配 VenueOrderId，则会记录一个错误。

        Parameters:
            order (Order) – The order to query. 
            order (Order) - 要查询的订单。
            client_id (ClientId , optional) – The specific client ID for the command. If None then will be inferred from the venue in the instrument ID. 
            client_id (ClientId，可选) - 命令的特定客户端 ID。如果为 None，则将从金融工具 ID 中的交易场所推断出来。
        """
        ...

    def register(
        self,
        trader_id: "TraderId",
        portfolio: "PortfolioFacade",
        msgbus: "MessageBus",
        cache: "CacheFacade",
        clock: "Clock",
    ) -> None:
        """
        Register the strategy with a trader. 
        将策略注册到交易者。

        Parameters:
            trader_id (TraderId) – The trader ID for the strategy. 
            trader_id (TraderId) - 策略的交易者 ID。
            portfolio (PortfolioFacade) – The read-only portfolio for the strategy. 
            portfolio (PortfolioFacade) - 策略的只读投资组合。
            msgbus (MessageBus) – The message bus for the strategy. 
            msgbus (MessageBus) - 策略的消息总线。
            cache (CacheFacade) – The read-only cache for the strategy. 
            cache (CacheFacade) - 策略的只读缓存。
            clock (Clock) – The clock for the strategy. 
            clock (Clock) - 策略的时钟。
        WARNING
            System method (not intended to be called by user code). 
            系统方法（不打算由用户代码调用）。
        """
        ...

    def submit_order(
        self,
        order: "Order",
        position_id: "PositionId" = None,
        client_id: "ClientId" = None,
    ) -> None:
        """
        Submit the given order with optional position ID, execution algorithm and routing instructions. 
        提交给定订单，并使用可选的头寸 ID、执行算法和路由指令。

        A SubmitOrder command will be created and sent to either an ExecAlgorithm, the OrderEmulator or the RiskEngine (depending whether the order is emulated and/or has an exec_algorithm_id specified). 
        将创建一个 SubmitOrder 命令，并将其发送到 ExecAlgorithm、OrderEmulator 或 RiskEngine（取决于订单是否被模拟和/或是否指定了 exec_algorithm_id）。

        If the client order ID is duplicate, then the order will be denied. 
        如果客户端订单 ID 重复，则订单将被拒绝。

        Parameters:
            order (Order) – The order to submit. 
            order (Order) - 要提交的订单。
            position_id (PositionId , optional) – The position ID to submit the order against. If a position does not yet exist, then any position opened will have this identifier assigned. 
            position_id (PositionId，可选) - 要提交订单的头寸 ID。如果头寸尚不存在，则任何开仓的头寸都将分配此标识符。
            client_id (ClientId , optional) – The specific execution client ID for the command. If None then will be inferred from the venue in the instrument ID. 
            client_id (ClientId，可选) - 命令的特定执行客户端 ID。如果为 None，则将从金融工具 ID 中的交易场所推断出来。
        Raises:
            ValueError – If order.status is not INITIALIZED. 
            ValueError - 如果 order.status 不为 INITIALIZED。
        WARNING
            If a position_id is passed and a position does not yet exist, then any position opened by the order will have this position ID assigned. This may not be what you intended. 
            如果传递了 position_id 并且头寸尚不存在，则该订单开仓的任何头寸都将分配此