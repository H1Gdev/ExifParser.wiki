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
var data = BinaryPrimitives.ReadInt16BigEndian(new byte[] { 0x10, 0x4C });
var value = FixedPointNumberToDouble(data, 8); // 16.296875

var data = BinaryPrimitives.ReadInt16BigEndian(new byte[] { 0xF3, 0xB4 });
var value = FixedPointNumberToDouble(data, 8); // -12.296875
```