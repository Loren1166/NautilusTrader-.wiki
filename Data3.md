## Data  数据

## class Bar  柱状图

```python
class Bar(Data):
    """
    Represents an aggregated bar.

    表示聚合的柱状图。

    Parameters:
    参数：
        bar_type (BarType) – The bar type for this bar.
        bar_type (BarType) - 此柱状图的柱状图类型。
        open (Price) – The bars open price.
        open (Price) - 柱状图的开盘价。
        high (Price) – The bars high price.
        high (Price) - 柱状图的最高价。
        low (Price) – The bars low price.
        low (Price) - 柱状图的最低价。
        close (Price) – The bars close price.
        close (Price) - 柱状图的收盘价。
        volume (Quantity) – The bars volume.
        volume (Quantity) - 柱状图的成交量。
        ts_event (uint64_t) – UNIX timestamp (nanoseconds) when the data event occurred.
        ts_event (uint64_t) - 数据事件发生时的 UNIX 时间戳（纳秒）。
        ts_init (uint64_t) – UNIX timestamp (nanoseconds) when the data object was initialized.
        ts_init (uint64_t) - 数据对象初始化时的 UNIX 时间戳（纳秒）。
        is_revision (bool , default False) – If this bar is a revision of a previous bar with the same ts_event.
        is_revision (bool，默认 False) - 如果此柱状图是对具有相同 ts_event 的先前柱状图的修订。

    Raises:
    引发：
        ValueError – If high is not >= low.
        ValueError - 如果 high 不大于等于 low。
        ValueError – If high is not >= close.
        ValueError - 如果 high 不大于等于 close。
        ValueError – If low is not <= close.
        ValueError - 如果 low 不小于等于 close。
    """
    def __init__(self, bar_type: BarType, open: Price, high: Price, low: Price, close: Price, volume: Quantity, ts_event: int, ts_init: int, is_revision: bool=False) -> None:
        ...
```

### Properties 属性

```python
    @property
    def bar_type(self) -> BarType:
        """
        BarType

        Return the bar type of bar.

        返回柱状图的柱状图类型。

        Return type: BarType
        Type: Bar.bar_type
        """
        ...
    
    @property
    def close(self) -> Price:
        """
        Price

        Return the close price of the bar.

        返回柱状图的收盘价。

        Return type: Price
        Type: Bar.close
        """
        ...

    @property
    def high(self) -> Price:
        """
        Price

        Return the high price of the bar.

        返回柱状图的最高价。

        Return type: Price
        Type: Bar.high
        """
        ...
    
    @property
    def is_revision(self) -> bool:
        """
        If this bar is a revision for a previous bar with the same ts_event.

        如果此柱状图是对具有相同 ts_event 的先前柱状图的修订。

        Returns:
            bool
        """
        ...

    @property
    def low(self) -> Price:
        """
        Price

        Return the low price of the bar.

        返回柱状图的最低价。

        Return type: Price
        Type: Bar.low
        """
        ...

    @property
    def open(self) -> Price:
        """
        Price

        Return the open price of the bar.

        返回柱状图的开盘价。

        Return type: Price
        Type: Bar.open
        """
        ...

    @property
    def ts_event(self) -> int:
        """
        int

        UNIX timestamp (nanoseconds) when the data event occurred.

        数据事件发生时的 UNIX 时间戳（纳秒）。

        Return type: int
        Type: Bar.ts_event
        """
        ...

    @property
    def ts_init(self) -> int:
        """
        int

        UNIX timestamp (nanoseconds) when the object was initialized.

        对象初始化时的 UNIX 时间戳（纳秒）。

        Return type: int
        Type: Bar.ts_init
        """
        ...

    @property
    def volume(self) -> Quantity:
        """
        Quantity

        Return the volume of the bar.

        返回柱状图的成交量。

        Return type: Quantity
        Type: Bar.volume
        """
        ...
```

### Methods 方法

```python
    @staticmethod
    def from_dict(values: dict) -> Bar:
        """
        Return a bar parsed from the given values.

        从给定值解析柱状图。

        Parameters: values (dict *[*str , object ]) – The values for initialization.
        参数：values (dict *[*str , object ]) - 用于初始化的值。

        Return type: Bar
        """
        ...
    
    @staticmethod
    def from_pyo3(pyo3_bar) -> Bar:
        """
        Return a legacy Cython bar converted from the given pyo3 Rust object.

        从给定的 pyo3 Rust 对象转换旧版 Cython 柱状图。

        Parameters: pyo3_bar (nautilus_pyo3.Bar) – The pyo3 Rust bar to convert from.
        参数：pyo3_bar (nautilus_pyo3.Bar) - 要转换的 pyo3 Rust 柱状图。

        Return type: Bar
        """
        ...

    @staticmethod
    def from_pyo3_list(pyo3_bars: list) -> list[Bar]:
        """
        Return legacy Cython bars converted from the given pyo3 Rust objects.

        从给定的 pyo3 Rust 对象转换旧版 Cython 柱状图。

        Parameters: pyo3_bars (list *[*nautilus_pyo3.Bar ]) – The pyo3 Rust bars to convert from.
        参数：pyo3_bars (list *[*nautilus_pyo3.Bar ]) - 要转换的 pyo3 Rust 柱状图。

        Return type: list[Bar]
        """
        ...

    @staticmethod
    def from_raw(bar_type: BarType, open: int, high: int, low: int, close: int, price_prec: int, volume: int, size_prec: int, ts_event: int, ts_init: int) -> Bar:
        """
        Return type: Bar
        """
        ...

    @staticmethod
    def from_raw_arrays_to_list(bar_type: BarType, price_prec: int, size_prec: int, opens, highs, lows, closes, volumes, ts_events, ts_inits) -> list[Bar]:
        """
        Return type: list[Bar]
        """
        ...

    @classmethod
    def fully_qualified_name(cls) -> str:
        """
        Return the fully qualified name for the Data class.

        返回数据类的完全限定名称。

        Return type: str
        """
        ...

    @classmethod
    def is_signal(cls, name: str='') -> bool:
        """
        Determine if the current class is a signal type, optionally checking for a specific signal name.

        确定当前类是否为信号类型，可以选择检查特定的信号名称。

        Parameters: name (str , optional) – The specific signal name to check. If name not provided or if an empty string is passed, the method checks whether the class name indicates a general signal type. If name is provided, the method checks if the class name corresponds to that specific signal.
        参数：name (str，可选) - 要检查的特定信号名称。如果未提供名称或传递空字符串，则该方法将检查类名是否指示一般信号类型。如果提供了名称，则该方法将检查类名是否与该特定信号对应。

        Returns: True if the class name matches the signal type or the specific signal name, otherwise False.
        返回值：如果类名与信号类型或特定信号名称匹配，则返回 True，否则返回 False。

        Return type: bool
        """
        ...

    def is_single_price(self) -> bool:
        """
        If the OHLC are all equal to a single price.

        如果 OHLC 都等于单个价格。

        Return type: bool
        """
        ...

    @staticmethod
    def to_dict(obj: Bar):
        """
        Return a dictionary representation of this object.

        返回此对象的字典表示形式。

        Return type: dict[str, object]
        """
        ...

    def to_pyo3(self) -> 'nautilus_pyo3.Bar':
        """
        Return a pyo3 object from this legacy Cython instance.

        从此旧版 Cython 实例返回一个 pyo3 对象。

        Return type: nautilus_pyo3.Bar
        """
        ...

    @staticmethod
    def to_pyo3_list(bars: list) -> list['nautilus_pyo3.Bar']:
        """
        Return pyo3 Rust bars converted from the given legacy Cython objects.

        返回从给定的旧版 Cython 对象转换的 pyo3 Rust 柱状图。

        Parameters: bars (list [Bar ]) – The legacy Cython bars to convert from.
        参数：bars (list [Bar ]) - 要转换的旧版 Cython 柱状图。

        Return type: list[nautilus_pyo3.Bar]
        """
        ...

```



## class BarAggregation 柱状图聚合

```python
class BarAggregation(IntFlag):
    """
    conjugate()
    Returns self, the complex conjugate of any int.
    返回自身，即任何 int 的复共轭。

    bit_length()
    Number of bits necessary to represent self in binary.
    以二进制表示自身所需的位数。

    >>> bin(37)
    '0b100101'
    >>> (37).bit_length()
    6

    bit_count()
    Number of ones in the binary representation of the absolute value of self.
    自身绝对值的二进制表示中 1 的个数。

    Also known as the population count.
    也称为 population count。

    >>> bin(13)
    '0b1101'
    >>> (13).bit_count()
    3

    to_bytes(length=1, byteorder='big', *, signed=False)
    Return an array of bytes representing an integer.
    返回表示整数的字节数组。

    length : Length of bytes object to use. An OverflowError is raised if the integer is not representable with the given number of bytes. Default is length 1.
    length：要使用的字节对象的长度。如果整数无法用给定的字节数表示，则会引发 OverflowError。默认长度为 1。

    byteorder : The byte order used to represent the integer. If byteorder is ‘big’, the most significant byte is at the beginning of the byte array. If byteorder is ‘little’, the most significant byte is at the end of the byte array. To request the native byte order of the host system, use 
    byteorder：用于表示整数的字节顺序。如果 byteorder 为“big”，则最高有效字节位于字节数组的开头。如果 byteorder 为“little”，则最高有效字节位于字节数组的末尾。要请求主机系统的本机字节顺序，请使用

    `sys.byteorder` as the byte order value. Default is to use ‘big’.
    `sys.byteorder` 作为字节顺序值。默认使用“big”。

    signed : Determines whether two’s complement is used to represent the integer. If signed is False and a negative integer is given, an OverflowError is raised.
    signed：确定是否使用二进制补码来表示整数。如果 signed 为 False 且给定负整数，则会引发 OverflowError。

    from_bytes(byteorder='big', *, signed=False)
    Return the integer represented by the given array of bytes.
    返回给定字节数组表示的整数。

    bytes : Holds the array of bytes to convert. The argument must either support the buffer protocol or be an iterable object producing bytes. Bytes and bytearray are examples of built-in objects that support the buffer protocol.
    bytes：保存要转换的字节数组。参数必须支持缓冲区协议或可生成字节的可迭代对象。Bytes 和 bytearray 是支持缓冲区协议的内置对象的示例。

    byteorder : The byte order used to represent the integer. If byteorder is ‘big’, the most significant byte is at the beginning of the byte array. If byteorder is ‘little’, the most significant byte is at the end of the byte array. To request the native byte order of the host system, use
    byteorder：用于表示整数的字节顺序。如果 byteorder 为“big”，则最高有效字节位于字节数组的开头。如果 byteorder 为“little”，则最高有效字节位于字节数组的末尾。要请求主机系统的本机字节顺序，请使用

    `sys.byteorder` as the byte order value. Default is to use ‘big’.
    `sys.byteorder` 作为字节顺序值。默认使用“big”。

    signed : Indicates whether two’s complement is used to represent the integer.
    signed：指示是否使用二进制补码来表示整数。

    as_integer_ratio()
    Return integer ratio.
    返回整数比率。

    Return a pair of integers, whose ratio is exactly equal to the original int and with a positive denominator.
    返回一对整数，它们的比率正好等于原始 int，并且分母为正数。

    >>> (10).as_integer_ratio()
    (10, 1)
    >>> (-10).as_integer_ratio()
    (-10, 1)
    >>> (0).as_integer_ratio()
    (0, 1)

    real
    the real part of a complex number
    复数的实部

    imag
    the imaginary part of a complex number
    复数的虚部

    numerator
    the numerator of a rational number in lowest terms
    有理数的最简分数形式的分子

    denominator
    the denominator of a rational number in lowest terms
    有理数的最简分数形式的分母
    """
    TICK = 1
    TICK_IMBALANCE = 2
    TICK_RUNS = 3
    VOLUME = 4
    VOLUME_IMBALANCE = 5
    VOLUME_RUNS = 6
    VALUE = 7
    VALUE_IMBALANCE = 8
    VALUE_RUNS = 9
    MILLISECOND = 10
    SECOND = 11
    MINUTE = 12
    HOUR = 13
    DAY = 14
    WEEK = 15
    MONTH = 16
```

## class BarSpecification  柱状图规格

```python
class BarSpecification(object):
    """
    Represents a bar aggregation specification including a step, aggregation method/rule and price type.

    表示柱状图聚合规范，包括步长、聚合方法/规则和价格类型。

    Parameters:
    参数：
        step (int) – The step for binning samples for bar aggregation (> 0).
        step (int) - 用于对样本进行分箱以进行柱状图聚合的步长 (> 0)。
        aggregation (BarAggregation) – The type of bar aggregation.
        aggregation (BarAggregation) - 柱状图聚合的类型。
        price_type (PriceType) – The price type to use for aggregation.
        price_type (PriceType) - 用于聚合的价格类型。
    Raises: ValueError – If step is not positive (> 0).
    引发：ValueError - 如果 step 不为正数 (> 0)。
    """
    def __init__(self, step: int, aggregation: BarAggregation, price_type: PriceType) -> None:
        ...

```

### Properties 属性

```python
    @property
    def aggregation(self) -> BarAggregation:
        """
        BarAggregation

        Return the aggregation for the specification.

        返回规范的聚合。

        Return type: BarAggregation
        Type: BarSpecification.aggregation
        """
        ...

    @property
    def price_type(self) -> PriceType:
        """
        PriceType

        Return the price type for the specification.

        返回规范的价格类型。

        Return type: PriceType
        Type: BarSpecification.price_type
        """
        ...
    
    @property
    def step(self) -> int:
        """
        int

        Return the step size for the specification.

        返回规范的步长。

        Return type: int
        Type: BarSpecification.step
        """
        ...

    @property
    def timedelta(self) -> timedelta:
        """
        timedelta

        Return the timedelta for the specification.

        返回规范的时间增量。

        Return type: timedelta
        Raises: ValueError – If aggregation is not a time aggregation, or is``MONTH`` (which is ambiguous).
        引发：ValueError - 如果聚合不是时间聚合，或者是 ``MONTH``（这是不明确的）。
        Type: BarSpecification.timedelta
        """
        ...
```

### Methods 方法

```python
    @staticmethod
    def check_information_aggregated(aggregation: BarAggregation):
        """
        Check the given aggregation is a type of information aggregation.

        检查给定的聚合是否是信息聚合的一种类型。

        Parameters: aggregation (BarAggregation) – The aggregation type to check.
        参数：aggregation (BarAggregation) - 要检查的聚合类型。

        Returns: True if information aggregated, else False.
        返回值：如果信息已聚合，则返回 True，否则返回 False。

        Return type: bool
        """
        ...

    @staticmethod
    def check_threshold_aggregated(aggregation: BarAggregation):
        """
        Check the given aggregation is a type of threshold aggregation.

        检查给定的聚合是否是阈值聚合的一种类型。

        Parameters: aggregation (BarAggregation) – The aggregation type to check.
        参数：aggregation (BarAggregation) - 要检查的聚合类型。

        Returns: True if threshold aggregated, else False.
        返回值：如果阈值已聚合，则返回 True，否则返回 False。

        Return type: bool
        """
        ...

    @staticmethod
    def check_time_aggregated(aggregation: BarAggregation):
        """
        Check the given aggregation is a type of time aggregation.

        检查给定的聚合是否是时间聚合的一种类型。

        Parameters: aggregation (BarAggregation) – The aggregation type to check.
        参数：aggregation (BarAggregation) - 要检查的聚合类型。

        Returns: True if time aggregated, else False.
        返回值：如果时间已聚合，则返回 True，否则返回 False。

        Return type: bool
        """
        ...
    
    @staticmethod
    def from_str(value: str) -> BarSpecification:
        """
        Return a bar specification parsed from the given string.

        从给定字符串解析柱状图规范。

        Parameters: value (str) – The bar specification string to parse.
        参数：value (str) - 要解析的柱状图规范字符串。

        Return type: BarSpecification

        Raises: ValueError – If value is not a valid string.
        引发：ValueError - 如果 value 不是有效的字符串。
        """
        ...
    
    @staticmethod
    def from_timedelta(duration: timedelta, price_type: PriceType) -> BarSpecification:
        """
        Return a bar specification parsed from the given timedelta and price_type.

        从给定的 timedelta 和 price_type 解析柱状图规范。

        Parameters:

        参数：
            duration (timedelta) – The bar specification timedelta to parse.
            duration (timedelta) - 要解析的柱状图规范 timedelta。
            price_type (PriceType) – The bar specification price_type.
            price_type (PriceType) - 柱状图规范 price_type。
        Return type: BarSpecification

        Raises: ValueError – If duration is not rounded step of aggregation.
        引发：ValueError - 如果 duration 不是聚合的舍入步长。
        """
        ...

    def is_information_aggregated(self) -> bool:
        """
        Return a value indicating whether the aggregation method is information-driven.

        返回值指示聚合方法是否由信息驱动。

        TICK_RUNS
        VOLUME_RUNS
        VALUE_RUNS

        Return type: bool
        """
        ...

    def is_threshold_aggregated(self) -> bool:
        """
        Return a value indicating whether the bar aggregation method is threshold-driven.

        返回值指示柱状图聚合方法是否由阈值驱动。

        TICK
        TICK_IMBALANCE
        VOLUME
        VOLUME_IMBALANCE
        VALUE
        VALUE_IMBALANCE

        Return type: bool
        """
        ...

    def is_time_aggregated(self) -> bool:
        """
        Return a value indicating whether the aggregation method is time-driven.

        返回值指示聚合方法是否由时间驱动。

        SECOND
        MINUTE
        HOUR
        DAY
        WEEK
        MONTH

        Return type: bool
        """
        ...
```

## class BarType 柱状图类型

```python
class BarType(object):
    """
    Represents a bar type including the instrument ID, bar specification and aggregation source.

    表示柱状图类型，包括金融工具 ID、柱状图规范和聚合来源。

    Parameters:
    参数：
        instrument_id (InstrumentId) – The bar type’s instrument ID.
        instrument_id (InstrumentId) - 柱状图类型的金融工具 ID。
        bar_spec (BarSpecification) – The bar type’s specification.
        bar_spec (BarSpecification) - 柱状图类型的规范。
        aggregation_source (AggregationSource , default EXTERNAL) – The bar type aggregation source. If INTERNAL the DataEngine will subscribe to the necessary ticks and aggregate bars accordingly. Else if EXTERNAL then bars will be subscribed to directly from the venue / data provider.
        aggregation_source (AggregationSource，默认 EXTERNAL) - 柱状图类型聚合来源。如果为 INTERNAL，则 DataEngine 将订阅必要的 tick 并相应地聚合柱状图。否则，如果为 EXTERNAL，则将直接从交易场所/数据提供者订阅柱状图。
    """
    def __init__(self, instrument_id: InstrumentId, bar_spec: BarSpecification, aggregation_source: AggregationSource=AggregationSource.EXTERNAL) -> None:
        ...
```

### Properties 属性

```python
    @property
    def aggregation_source(self) -> AggregationSource:
        """
        AggregationSource

        Return the aggregation source for the bar type.

        返回柱状图类型的聚合来源。

        Return type: AggregationSource
        Type: BarType.aggregation_source
        """
        ...

    @property
    def instrument_id(self) -> InstrumentId:
        """
        InstrumentId

        Return the instrument ID for the bar type.

        返回柱状图类型的金融工具 ID。

        Return type: InstrumentId
        Type: BarType.instrument_id
        """
        ...

    @property
    def spec(self) -> BarSpecification:
        """
        BarSpecification

        Return the specification for the bar type.

        返回柱状图类型的规范。

        Return type: BarSpecification
        Type: BarType.spec
        """
        ...
```

### Methods 方法

```python
    def composite(self) -> BarType:
        """
        Return type: BarType
        """
        ...

    @staticmethod
    def from_str(value: str) -> BarType:
        """
        Return a bar type parsed from the given string.

        从给定字符串解析柱状图类型。

        Parameters: value (str) – The bar type string to parse.
        参数：value (str) - 要解析的柱状图类型字符串。

        Return type: BarType

        Raises: ValueError – If value is not a valid string.
        引发：ValueError - 如果 value 不是有效的字符串。
        """
        ...
    
    def is_composite(self) -> bool:
        """
        Return a value indicating whether the bar type corresponds to BarType::Composite in rust.

        返回值指示柱状图类型是否与 rust 中的 BarType::Composite 对应。

        Return type: bool
        """
        ...

    def is_externally_aggregated(self) -> bool:
        """
        Return a value indicating whether the bar aggregation source is EXTERNAL.

        返回值指示柱状图聚合源是否为 EXTERNAL。

        Return type: bool
        """
        ...
    
    def is_internally_aggregated(self) -> bool:
        """
        Return a value indicating whether the bar aggregation source is INTERNAL.

        返回值指示柱状图聚合源是否为 INTERNAL。

        Return type: bool
        """
        ...

    def is_standard(self) -> bool:
        """
        Return a value indicating whether the bar type corresponds to BarType::Standard in rust.

        返回值指示柱状图类型是否与 rust 中的 BarType::Standard 对应。

        Return type: bool
        """
        ...

    @staticmethod
    def new_composite(instrument_id: InstrumentId, bar_spec: BarSpecification, aggregation_source: AggregationSource, composite_step: int, composite_aggregation: BarAggregation, composite_aggregation_source: AggregationSource) -> BarType:
        """
        Return type: BarType
        """
        ...

    def standard(self) -> BarType:
        """
        Return type: BarType
        """
        ...

```



## class BookOrder 订单簿订单

```python
class BookOrder(object):
    """
    Represents an order in a book.

    表示订单簿中的订单。

    Parameters:
    参数：
        side (OrderSide {BUY, SELL}) – The order side.
        side (OrderSide {BUY, SELL}) - 订单方向。
        price (Price) – The order price.
        price (Price) - 订单价格。
        size (Quantity) – The order size.
        size (Quantity) - 订单数量。
        order_id (uint64_t) – The order ID.
        order_id (uint64_t) - 订单 ID。
    """
    def __init__(self, side: OrderSide, price: Price, size: Quantity, order_id: int) -> None:
        ...

```

### Properties 属性

```python
    @property
    def order_id(self) -> int:
        """
        uint64_t

        Return the book orders side.

        返回订单簿订单方向。

        Return type: uint64_t
        Type: BookOrder.order_id
        """
        ...

    @property
    def price(self) -> Price:
        """
        Price

        Return the book orders price.

        返回订单簿订单价格。

        Return type: Price
        Type: BookOrder.price
        """
        ...

    @property
    def side(self) -> OrderSide:
        """
        OrderSide

        Return the book orders side.

        返回订单簿订单方向。

        Return type: OrderSide
        Type: BookOrder.side
        """
        ...

    @property
    def size(self) -> Quantity:
        """
        Price

        Return the book orders size.

        返回订单簿订单数量。

        Return type: Quantity
        Type: BookOrder.size
        """
        ...
```

### Methods 方法

```python
    def exposure(self) -> float:
        """
        Return the total exposure for this order (price * size).

        返回此订单的总风险敞口（价格 * 数量）。

        Return type: double
        """
        ...

    @staticmethod
    def from_dict(values: dict) -> BookOrder:
        """
        Return an order from the given dict values.

        从给定的字典值返回订单。

        Parameters: values (dict *[*str , object ]) – The values for initialization.
        参数：values (dict *[*str , object ]) - 用于初始化的值。

        Return type: BookOrder
        """
        ...

    @staticmethod
    def from_raw(side: OrderSide, price_raw: int, price_prec: int, size_raw: int, size_prec: int, order_id: int) -> BookOrder:
        """
        Return an book order from the given raw values.

        从给定的原始值返回订单簿订单。

        Parameters:
        参数：
            side (OrderSide {BUY, SELL}) – The order side.
            side (OrderSide {BUY, SELL}) - 订单方向。
            price_raw (int64_t) – The order raw price (as a scaled fixed-point integer).
            price_raw (int64_t) - 订单原始价格（作为缩放的定点整数）。
            price_prec (uint8_t) – The order price precision.
            price_prec (uint8_t) - 订单价格精度。
            size_raw (uint64_t) – The order raw size (as a scaled fixed-point integer).
            size_raw (uint64_t) - 订单原始数量（作为缩放的定点整数）。
            size_prec (uint8_t) – The order size precision.
            size_prec (uint8_t) - 订单数量精度。
            order_id (uint64_t) – The order ID.
            order_id (uint64_t) - 订单 ID。

        Return type: BookOrder
        """
        ...
    
    def signed_size(self) -> float:
        """
        Return the signed size of the order (negative for SELL).

        返回订单的带符号数量（卖出为负数）。

        Return type: double
        """
        ...

    @staticmethod
    def to_dict(obj: BookOrder):
        """
        Return a dictionary representation of this object.

        返回此对象的字典表示形式。

        Return type: dict[str, object]
        """
        ...

```



## class CustomData 自定义数据

```python
class CustomData(Data):
    """
    Provides a wrapper for custom data which includes data type information.

    为自定义数据提供包装器，其中包括数据类型信息。

    Parameters:
    参数：
        data_type (DataType) – The data type.
        data_type (DataType) - 数据类型。
        data (Data) – The data object to wrap.
        data (Data) - 要包装的数据对象。
    """
    def __init__(self, data_type: DataType, data: Data) -> None:
        ...

```

### Properties 属性

```python
    @property
    def data(self) :
        """
        The data.

        数据。

        Returns:
            Data
        """
        ...

    @property
    def data_type(self):
        """
        The data type.

        数据类型。

        Returns:
            DataType
        """
        ...

    @property
    def ts_event(self) -> int:
        """
        int

        UNIX timestamp (nanoseconds) when the data event occurred.

        数据事件发生时的 UNIX 时间戳（纳秒）。

        Return type: int
        Type: CustomData.ts_event
        """
        ...

    @property
    def ts_init(self) -> int:
        """
        int

        UNIX timestamp (nanoseconds) when the object was initialized.

        对象初始化时的 UNIX 时间戳（纳秒）。

        Return type: int
        Type: CustomData.ts_init
        """
        ...

```

### Methods 方法

```python
    @classmethod
    def fully_qualified_name(cls) -> str:
        """
        Return the fully qualified name for the Data class.

        返回数据类的完全限定名称。

        Return type: str
        """
        ...
    
    @classmethod
    def is_signal(cls, name: str='') -> bool:
        """
        Determine if the current class is a signal type, optionally checking for a specific signal name.

        确定当前类是否为信号类型，可以选择检查特定的信号名称。

        Parameters: name (str , optional) – The specific signal name to check. If name not provided or if an empty string is passed, the method checks whether the class name indicates a general signal type. If name is provided, the method checks if the class name corresponds to that specific signal.
        参数：name (str，可选) - 要检查的特定信号名称。如果未提供名称或传递空字符串，则该方法将检查类名是否指示一般信号类型。如果提供了名称，则该方法将检查类名是否与该特定信号对应。

        Returns: True if the class name matches the signal type or the specific signal name, otherwise False.
        返回值：如果类名与信号类型或特定信号名称匹配，则返回 True，否则返回 False。

        Return type: bool
        """
        ...

```



## class DataType 数据类型

```python
class DataType(object):
    """
    Represents a data type including metadata.

    表示数据类型，包括元数据。

    Parameters:
    参数：
        type (type) – The Data type of the data.
        type (type) - 数据的数据类型。
        metadata (dict) – The data types metadata.
        metadata (dict) - 数据类型的元数据。
    Raises:
    引发：
        ValueError – If type is not either a subclass of Data or meets the Data contract.
        ValueError - 如果 type 不是 Data 的子类或不符合 Data 协定。
        TypeError – If metadata contains a key or value which is not hashable.
        TypeError - 如果元数据包含不可散列的键或值。

    Warning:
        This class may be used as a key in hash maps throughout the system, thus the key and value contents of metadata must themselves be hashable.
        此类可以在整个系统的哈希映射中用作键，因此元数据的键和值内容本身必须是可散列的。
    """
    def __init__(self,  type, metadata: dict=None) -> None:
        ...
```

### Properties 属性

```python
    @property
    def metadata(self):
        """
        The data types metadata.

        数据类型的元数据。

        Returns:
            dict[str, object]
        """
        ...
    
    @property
    def topic(self) -> str:
        """
        The data types topic string.

        数据类型的主题字符串。

        Returns:
            str
        """
        ...
    
    @property
    def type(self):
        """
        The Data type of the data.

        数据的数据类型。

        Returns:
            type
        """
        ...

```



## class InstrumentClose 金融工具收盘价

```python
class InstrumentClose(Data):
    """
    Represents an instrument close at a venue.

    表示交易场所的金融工具收盘价。

    Parameters:
    参数：
        instrument_id (InstrumentId) – The instrument ID.
        instrument_id (InstrumentId) - 金融工具 ID。
        close_price (Price) – The closing price for the instrument.
        close_price (Price) - 金融工具的收盘价。
        close_type (InstrumentCloseType) – The type of closing price.