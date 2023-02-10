```cs
static double FixedPointNumberToDouble(int data, int decimalBits)
{
    var value = (double)(data >> decimalBits);

    var mask = 0x1 << decimalBits;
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

var data = 0x104C;
var value = FixedPointNumberToDouble(data, 8); // 16.296875
```