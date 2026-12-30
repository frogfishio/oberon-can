# Limits

## bits-of-a-signal
- Value: 64, 18446744073709551616.0
- Why: a raw number is an INTEGER, which has 64 bits with a sign. A longer number could not be handed over. The second value is 2^64, the
  first number that does not fit in 64 bits without a sign.
- At the limit: a signal of more bits is a `BadSignal`. A signal of 64 bits without a sign is read and written, but `GetRaw` returns `TooLarge`
  for a number from 2^63 on, which is not in INTEGER. Nothing is cut.

## fixed-by-the-standard
- Value: 0.5, 8, 11, 12, 16, 18, 20, 24, 29, 32, 48, 64, 511
- Why: ISO 11898-1 gives an identifier 11 bits, or 29 (18 more), a classic frame up to 8 bytes, and a frame of CAN FD 0 to 8, 12, 16, 20,
  24, 32, 48 or 64. A byte has 8 bits, so the last bit of the longest frame is 511. With other numbers no bus of classic CAN
  or CAN FD would take the frame. CAN XL has other sizes and is not supported. And
  0.5 is the middle between two steps, from which `Put` goes to the even one.
- At the limit: `CAN.Valid` and `CAN.Signals.Valid` say `FALSE`, and the calls return `BadFrame`, `BadSignal` or `OutsideFrame`.
