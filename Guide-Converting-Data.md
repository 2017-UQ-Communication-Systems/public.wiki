## Characters to bits

Let's consider the ascii character `W` in this example.

```
    input = 'W';
```

We know that in Hexadecimal this is represented as `0x57` and in decimal as `87`. However, when we want to convert this into bits, the bit ordering is very important. We can have least significant bit (LSB) ordering which means we first send the "least significant bit" and most significant bit ordering (MSB).

## LSB bit ordering

In Matlab/Octave we can use the `bitget` function to convert the ASCII character into bits.

```
    bits = bitget(input + 0, 1:8);
```

Note that we needed to convert the string into a number by adding `0` to it, and we want to output bits 1 to 8 in that order. Matlab/Octave always indexes arrays and bits from 1, therefore what normally would be called bit 0-7 is called 1-8. Here is a diagram of the meaning of each of those bits:

![ASCII Character W](img/howto-bit-ordering-ascii-char-W.png)

If we want to send BPSK information, then this is all we need. However if we want to send QPSK, or 16-QAM data, then we need to group bits into symbols.

For QPSK, we have 2 bits per symbol, and therefore we would send: `3 1 1 1`.

For 16-QAM we would have 4 bits per symbol and therefore we would send: `7 5`.

## MSB bit ordering

Similarly for MSB ordering we can use the following functions:

```
    bits = bitget(input + 0, 8:-1:1);
```

and for the character `W` the following outputs will occur:

2 bits per symbol: `1 1 1 3`

4 bits per symbol: `5 7`

## Bits to characters

Again, with the example 'W', which in decimal is `87`, you can use the `char()` function. This also works with an array of bytes, if you need to convert a whole word.