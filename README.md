# CAN for Oberon

The numbers in the messages of a CAN bus: take temperatures, speeds and switches out of the bytes of a frame, and put them in, as the DBC
file of the car or machine describes them. Classic CAN and CAN FD.

This is no driver. It does not send or receive: the bytes come from a log, a file, or whatever connects you to the bus.

```oberon
MODULE Main;
IMPORT CAN, D := CAN.DBC, S := CAN.Signals, Text, Con := IO.Console;

(* An engine reports in frame 496. How its signals lie in the 8 bytes is copied from its DBC file. *)
PROCEDURE main(): INTEGER;
VAR frame: CAN.Frame; temperature, radius: S.Signal; value: REAL; at, status: INTEGER;
BEGIN
  ASSERT(D.Parse("0|12@0- (0.01,250)", temperature, at) = D.Ok);
  ASSERT(D.Parse("6|6@0+ (0.1,0)", radius, at) = D.Ok);
  (* A message as it came from the bus: C0 06 E0 00 00 00 00 00. *)
  frame.id := 496; frame.length := 8;
  frame.data[0] := 0C0H; frame.data[1] := 6; frame.data[2] := 0E0H;
  ASSERT(S.Get(frame, temperature, value) = S.Ok);
  status := Con.PrintLine("temperature " + Text.FromReal(value));
  ASSERT(S.Get(frame, radius, value) = S.Ok);
  status := Con.PrintLine("radius " + Text.FromReal(value));
  (* The answer: a new radius. The temperature in the same frame stays. *)
  ASSERT(S.Put(frame, radius, 4.5) = S.Ok);
  status := Con.PrintLine("byte 0 is now " + Text.FromInt(frame.data[0]));
  status := S.Put(frame, radius, 7.0);
  IF status # S.Ok THEN status := Con.PrintLine("a radius of 7: " + D.Describe(status)) END;
  RETURN 0
END main;
END Main.
```

It prints:

```text
temperature 250.55
radius 3.2
byte 0 is now 218
a radius of 7: the number does not fit
```

## Install

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/can 1.0.0
gritpack add @oberon/stdlib 1.0.0
```

Then put the program above in `src/main.ob` and run it with `oberon run`.

## A frame

`CAN.Frame` is one message. Set its fields by name:

| Field | Meaning | In a new frame |
| --- | --- | --- |
| `id` | the identifier, below 2048, or below 536870912 with `extended` | 0 |
| `length` | how many bytes of `data` count: 0 to 8, with `fd` also 12, 16, 20, 24, 32, 48 and 64 | 0 |
| `extended` | an identifier of 29 bits | `FALSE` |
| `fd` | a frame of CAN FD | `FALSE` |
| `remote` | a request for data. It has a length but no data, and there is none in CAN FD | `FALSE` |
| `data` | the bytes | all 0 |

```oberon
PROCEDURE Valid*(frame: Frame): BOOLEAN;
PROCEDURE SetData*(VAR frame: Frame; src: ARRAY OF BYTE; part: Bytes.Range): INTEGER;
```

**`Valid`** says whether there can be such a frame on a bus.

**`SetData`** copies a part of an array into the frame, sets its length, and sets the bytes behind it to 0. `part` has two fields, `start` and
`count`; `Bytes.Prefix(src, 8, part)` makes one for the first 8 bytes. `src` may be the data of the same frame.

`length` counts bytes. It is not the code of 4 bits, the DLC, that stands for a length on the bus: 12 bytes are `length` 12, not 9.
A frame of CAN FD cannot have 9, 10 or 11 bytes. `SetData` does not add any for you; set `length` to 12, or give it 12 bytes.

## A signal

A line in a DBC file looks like this:

```text
SG_ Temperature : 0|12@0- (0.01,250) [229.53|270.47] "degK" Vector__XXX
```

Give `CAN.DBC.Parse` the part behind the colon. It reads

- `0|12`: the first bit, and the number of bits,
- `@0`: big-endian, also called Motorola; `@1` is little-endian, or Intel,
- `-`: with a sign; `+` is without,
- `(0.01,250)`: value = number in the bits * 0.01 + 250.

```oberon
PROCEDURE Parse*(text: STRING; VAR s: Signals.Signal; VAR errorAt: INTEGER): INTEGER;
PROCEDURE Describe*(status: INTEGER): STRING;
```

The rest of the line may follow and is not read. **The range in square brackets is not checked**, neither by `Get` nor by `Put`.
A factor or an offset needs a digit on both sides of its point: `0.5` and `5.0`, while `.5` and `5.` are `Syntax`.
`Describe` tells in words what a status of any of the three modules means.

The identifier stands in the line of the message, after `BO_`. For an identifier of 29 bits a DBC file adds 2147483648 to it (bit 31), which is not
a part of the identifier: a frame with `id` 2364540158 is a `BadFrame`. Take it apart like this:

```text
BO_ 2364540158 EngineData: 8 Vector__XXX
```

```oberon
  number := 2364540158;
  frame.extended := number >= 2147483648;
  frame.id := number MOD 2147483648;        (* 217056510, or 0CF004FEH *)
```

Without a DBC file, or without a heap, set the fields of a `CAN.Signals.Signal` by name: `start`, `length`, `bigEndian`, `signed`, `factor`,
`offset`. Set at least `length` and `factor`. Bits are counted as in a DBC file: bit 0 is the lowest of byte 0, bit 7 its highest, bit 8 the
lowest of byte 1. `start` is the lowest bit of a little-endian number, but the highest of a big-endian one.

This program does so, with frames of CAN FD:

```oberon
MODULE Main;
(* A battery reports in frames of CAN FD: its voltage in steps of 0.001, and a serial number of 64 bits. *)
IMPORT CAN, S := CAN.Signals, Bytes, Text, Con := IO.Console;

VAR voltage, serial: S.Signal; frame: CAN.Frame; log: ARRAY 64 OF BYTE;

PROCEDURE Describe;
BEGIN
  voltage.start := 0; voltage.length := 16; voltage.factor := 0.001;
  serial.start := 16; serial.length := 64; serial.factor := 1.0
END Describe;

PROCEDURE Write;
VAR i: INTEGER;
BEGIN
  frame.id := 18FF50E5H; frame.extended := TRUE; frame.fd := TRUE;
  frame.length := 12;                       (* 10 bytes are used, but there is no such frame: 12 is the next length *)
  ASSERT(CAN.Valid(frame));
  ASSERT(S.Put(frame, voltage, 12.6) = S.Ok);
  ASSERT(S.PutRaw(frame, serial, 9007199254740993) = S.Ok);
  FOR i := 0 TO frame.length - 1 DO log[i] := frame.data[i] END
END Write;

PROCEDURE Read;
VAR part: Bytes.Range; value: REAL; raw: INTEGER;
BEGIN
  ASSERT(Bytes.Prefix(log, 12, part));      (* the first 12 bytes of the array *)
  ASSERT(CAN.SetData(frame, log, part) = CAN.Ok);
  ASSERT((S.Get(frame, voltage, value) = S.Ok) & (S.GetRaw(frame, serial, raw) = S.Ok));
  ASSERT(Con.PrintLine(Text.FromReal(value) + " volts, number " + Text.FromInt(raw)) = 0)
END Read;

PROCEDURE main(): INTEGER;
BEGIN
  Describe; Write; Read;
  RETURN 0
END main;
END Main.
```

```text
12.6 volts, number 9007199254740993
```

## Values in and out

These are in `CAN.Signals`:

```oberon
PROCEDURE Get*(frame: CAN.Frame; s: Signal; VAR value: REAL): INTEGER;
PROCEDURE Put*(VAR frame: CAN.Frame; s: Signal; value: REAL): INTEGER;
PROCEDURE GetRaw*(frame: CAN.Frame; s: Signal; VAR raw: INTEGER): INTEGER;
PROCEDURE PutRaw*(VAR frame: CAN.Frame; s: Signal; raw: INTEGER): INTEGER;
PROCEDURE Valid*(s: Signal): BOOLEAN;
```

**`Get`** and **`Put`** work with the value, with factor and offset. **`GetRaw`** and **`PutRaw`** work with the whole number in the bits.
**`Valid`** says whether there can be such a signal.

If both the signal and the frame are wrong, the status is `BadSignal`.
`Put` and `PutRaw` change only the bits of the signal. A number that does not fit is refused with `TooLarge`; it is never cut or limited.

Where numbers are rounded:

- A signal holds only whole steps. `Put` takes the nearest one, and from the middle between two the even one: with a factor of 0.1, 3.14
  becomes 3.1. Call `Get` afterwards to see what the frame says now.
- `Get` and `Put` calculate in REAL, which holds 15 digits. A number of more than 53 bits is rounded to that. `GetRaw` and `PutRaw` are
  exact, so use them for serial numbers and long counters, as the program above does.

## What can go wrong

Every call that can fail returns a status, and unless it is `Ok`, nothing has changed. A status has the same number in all three modules.

| Status | Meaning | From |
| --- | --- | --- |
| `Ok` | done | all |
| `BadFrame` | `CAN.Valid` says no to the frame, or it cannot hold so many bytes | `Get`, `Put`, `GetRaw`, `PutRaw`, `SetData` |
| `BadSignal` | a length, start, factor or offset that cannot be, or a signal that was never filled | `Get`, `Put`, `GetRaw`, `PutRaw`, `Parse` |
| `OutsideFrame` | the frame has too few bytes for the signal, or is a remote frame. Did you set its `length`? | `Get`, `Put`, `GetRaw`, `PutRaw` |
| `TooLarge` | the number does not fit in the bits, or not in an INTEGER | `Put`, `PutRaw`, `GetRaw` |
| `BadNumber` | the value is infinite or not a number, or would become so | `Put`, `Get` |
| `InvalidRange` | the part is not inside the array | `SetData` |
| `Syntax` | the text has another form; `errorAt` is the first wrong character | `Parse` |

## Limits

- Signals have 1 to 64 bits. A number of 64 bits without a sign does not fit in an INTEGER from 2^63 on: `GetRaw` then returns `TooLarge`.
  `Get` takes it, or set `signed` to get the same 64 bits as a negative number.
- [LIMITS.md](LIMITS.md) names every number in the code that could be a limit, and why it has its value.

What the library does not do:

- It knows classic CAN and CAN FD, but not CAN XL.
- It does not read whole DBC files: no messages, names, ranges, units or lists of values.
- It does not read signals that hold an IEEE number, which a DBC file marks with `SIG_VALTYPE_`. `Get` would take their bits for a whole number.
- Signals whose meaning depends on another one (multiplexed signals) need no special call: get the switch first, then the signal that
  belongs to its value.
- It has no checksums or counters of car makers, and no messages that are spread over several frames.

`CAN` and `CAN.Signals` work with `--heap none`; `CAN.DBC` needs a heap.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-can.git
cd oberon-can
gritpack sync
oberon run --member tests
oberon run --member tests/layout
oberon run --member tests/dbc
```

Exit status 0 means that every test passed. A failure names the line that failed.

- `tests` holds frames worked out by hand, everything that is refused, and the largest and smallest numbers.
- `tests/layout` tries every start and every length in a frame of 8 bytes, in both orders, with and without a sign, and random signals in
  frames of CAN FD. The other side goes bit by bit, straight from the definition above.
- `tests/dbc` holds texts with a mistake and its place, and random texts.

The library has not been tried with a real bus.

## Learn more

- [oberonlang.org](https://oberonlang.org) teaches the language and has its reference.
- [gritpack.org](https://gritpack.org/install/) explains the package manager.

## Licence

[MIT](LICENSE). Copyright (c) 2026 Alexander R. Croft. Published by Frogfish LLC.
