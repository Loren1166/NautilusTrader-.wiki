## Instruments  金融工具

Defines tradable asset/contract instruments with specific properties dependent on the asset class and instrument class.  
定义可交易资产/合约工具，其具体属性取决于资产类别和工具类别。

## class Instrument 金融工具
```python
class Instrument(Data):
    """
    Instrument(InstrumentId instrument_id, Symbol raw_symbol, AssetClass asset_class, InstrumentClass instrument_class, Currency quote_currency, bool is_inverse, int price_precision, int size_precision, Quantity size_increment, Quantity multiplier, margin_init: Decimal, margin_maint: Decimal, maker_fee: Decimal, taker_fee: Decimal, uint64_t ts_event, uint64_t ts_init, Price price_increment: Price | None = None, Quantity lot_size: Quantity | None = None, Quantity max_quantity: Quantity | None = None, Quantity min_quantity: Quantity | None = None, Money max_notional: Money | None = None, Money min_notional: Money | None = None, Price max_price: Price | None = None, Price min_price: Price | None = None, unicode tick_scheme_name=None, dict info=None)

    The base class for all instruments. 
    所有金融工具的基类。

    Represents a tradable instrument. This class can be used to define an instrument, or act as a parent class for more specific instruments. 
    表示一个可交易的金融工具。此类可用于定义金融工具，或作为更特定金融工具的父类。

    Parameters:
        instrument_id (InstrumentId) – The instrument ID for the instrument. 
        instrument_id (InstrumentId) - 金融工具的 ID。
        raw_symbol (Symbol) – The raw/local/native symbol for the instrument, assigned by the venue. 
        raw_symbol (Symbol) - 金融工具的原始/本地/原生代码，由交易场所分配。
        asset_class (AssetClass) – The instrument asset class. 
        asset_class (AssetClass) - 金融工具的资产类别。
        instrument_class (InstrumentClass) – The instrument class. 
        instrument_class (InstrumentClass) - 金融工具的类别。
        quote_currency (Currency) – The quote currency. 
        quote_currency (Currency) - 报价货币。
        is_inverse (bool) – If the instrument costing is inverse (quantity expressed in quote currency units). 
        is_inverse (bool) - 如果金融工具的成本是反向的（数量以报价货币单位表示）。
        price_precision (int) – The price decimal precision. 
        price_precision (int) - 价格的小数精度。
        size_precision (int) – The trading size decimal precision. 
        size_precision (int) - 交易规模的小数精度。
        size_increment (Price) – The minimum size increment. 
        size_increment (Price) - 最小规模增量。
        multiplier (Decimal) – The contract value multiplier (determines tick value). 
        multiplier (Decimal) - 合约价值乘数（决定 tick 值）。
        lot_size (Quantity , optional) – The rounded lot unit size (standard/board). 
        lot_size (Quantity，可选) - 舍入后的 lot 单位规模（标准/板）。
        margin_init (Decimal) – The initial (order) margin requirement in percentage of order value. 
        margin_init (Decimal) - 初始（订单）保证金要求，以订单价值的百分比表示。
        margin_maint (Decimal) – The maintenance (position) margin in percentage of position value. 
        margin_maint (Decimal) - 维持（头寸）保证金，以头寸价值的百分比表示。
        maker_fee (Decimal) – The fee rate for liquidity makers as a percentage of order value (where 1.0 is 100%). 
        maker_fee (Decimal) - 流动性提供者的费用率，以订单价值的百分比表示（其中 1.0 为 100%）。
        taker_fee (Decimal) – The fee rate for liquidity takers as a percentage of order value (where 1.0 is 100%). 
        taker_fee (Decimal) - 流动性接受者的费用率，以订单价值的百分比表示（其中 1.0 为 100%）。
        ts_event (uint64_t) – UNIX timestamp (nanoseconds) when the data event occurred. 
        ts_event (uint64_t) - 数据事件发生时的 UNIX 时间戳（纳秒）。
        ts_init (uint64_t) – UNIX timestamp (nanoseconds) when the data object was initialized. 
        ts_init (uint64_t) - 数据对象初始化时的 UNIX 时间戳（纳秒）。
        price_increment (Price , optional) – The minimum price increment (tick size). 
        price_increment (Price，可选) - 最小价格增量（tick 规模）。
        max_quantity (Quantity , optional) – The maximum allowable order quantity. 
        max_quantity (Quantity，可选) - 最大允许订单数量。
        min_quantity (Quantity , optional) – The minimum allowable order quantity. 
        min_quantity (Quantity，可选) - 最小允许订单数量。
        max_notional (Money , optional) – The maximum allowable order notional value. 
        max_notional (Money，可选) - 最大允许订单名义价值。
        min_notional (Money , optional) – The minimum allowable order notional value. 
        min_notional (Money，可选) - 最小允许订单名义价值。
        max_price (Price , optional) – The maximum allowable quoted price. 
        max_price (Price，可选) - 最大允许报价。
        min_price (Price , optional) – The minimum allowable quoted price. 
        min_price (Price，可选) - 最小允许报价。
        tick_scheme_name (str , optional) – The name of the tick scheme. 
        tick_scheme_name (str，可选) - tick 方案的名称。
        info (dict *[*str , object ] , optional) – The additional instrument information. 
        info