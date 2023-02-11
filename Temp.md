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

            var mask = (uint)(0x1 << decimalBits);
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
var data = 0x104CU;
var value = FixedPointNumberToDouble(data, 8); // 16.296875
```