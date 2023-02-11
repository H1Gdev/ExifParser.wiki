```cs
static double FixedPointNumberToDouble(uint data, int decimalBits)
{
    var value = (double)(data >> decimalBits);

    var mask = (uint)(0x1 << decimalBits);
    var digit = 1.0;
    for (var i = 0; i < decimalBits; ++i)
    {
        mask >>= 1;
        digit /= 2.0;
        if ((data & mask) != 0x0)
            value += digit;
    }

    return value;
}

static double FixedPointNumberToDouble(int data, int decimalBits)
{
    var abs = Math.Abs(data);
    var value = (double)(abs >> decimalBits);

    var mask = 0x1 << decimalBits;
    var digit = 1.0;
    for (var i = 0; i < decimalBits; ++i)
    {
        mask >>= 1;
        digit /= 2.0;
        if ((abs & mask) != 0x0)
            value += digit;
    }
    if (data < 0)
        value *= -1;

    return value;
}
```

```cs
static uint DoubleToFixedPointNumber(double value, int decimalBits)
{
    var abs = Math.Abs(value);
    var data = (uint)abs << decimalBits;
    var decimalValue = abs % 1.0;

    var mask = (uint)(0x1 << decimalBits);
    for (var i = 0; i < decimalBits; ++i)
    {
        mask >>= 1;
        decimalValue *= 2.0;
        if (decimalValue >= 1.0)
            data |= mask;
        decimalValue %= 1;
    }
    if (value < 0.0)
        data = ~data + 1;

    return data;
}
```

```cs
var data = BinaryPrimitives.ReadInt16BigEndian(new byte[] { 0x10, 0x4C });
var value = FixedPointNumberToDouble(data, 8); // 16.296875

var data = BinaryPrimitives.ReadInt16BigEndian(new byte[] { 0xF3, 0xB4 });
var value = FixedPointNumberToDouble(data, 8); // -12.296875
```