<a id="rom2-session-wire-frame--header-survey"></a>

# ROM2 session record header

The client and server receive an eight-byte header before each socket payload.
The four named fields below have the same header-relative offsets in both
programs. Payload and opcode grammar remain Unknown. — R2-SESSION-003

<a id="result"></a>

## Header

| Offset | Type | Field | Rule |
|---:|---|---|---|
| 0 | u16 LE | Payload length | Socket receive continuation accepts 1..142 |
| 2 | raw 2 | Unknown | No meaning assigned by this reference |
| 4 | u8 | Codec selector | Zero skips decoding |
| 5 | u16 LE | Codec input size | Passed as the codec input-length argument |
| 7 | u8 | Passthrough | Copied into the post-decode record; not read by the codec |

The DirectPlay handler accepts total lengths 8..150. Its maximum is
`8+142`; its total-length test does not establish that a zero payload passes
the socket path. The codec call and returned decoded size are bounded by
142 bytes. — R2-SESSION-003

<a id="not-yet-surveyed"></a>

## Receive sequence

1. Accumulate the eight header bytes.
2. Apply the transport's length rule and read the payload.
3. If the codec selector is nonzero, pass the codec input size to decoding.
4. Preserve the passthrough byte in the record sent to the next queue.

No complete sending/encoding procedure is established: the two unnamed
header bytes, codec grammar, queue payload, possible opcode fields and any
ROM1 counterpart remain Unknown. — R2-SESSION-003

## Header fields on the send and receive paths

| Offset | Written by the sender | Read after receipt | Claim |
|---:|---|---|---|
| 0 | `SendData` stores record size minus 8 as u16 | receive thread checks it against 142 | R2-SESSION-531, R2-SESSION-003 |
| 2, 3 | No store found in the windows read | No read found in the windows read; Unknown | R2-SESSION-531 |
| 4 | Sender state byte `+0x298`; zero when the codec does not shrink the payload | Nonzero selects the codec | R2-SESSION-531 |
| 5 | Receives the `L2.09382` encode result word (a bit count, low 16 bits; Medium); zero on the raw fallback | Codec input size (R2-SESSION-003) | R2-SESSION-531, R2-SESSION-532, R2-SESSION-003 |
| 7 | Copied from the slot's header byte | Copied to the decoded record | R2-SESSION-531 |

## Transform and codec (RU `allods2.exe`)

The payload bytes after the header are XORed with an 80-byte program table in chunks of 80 by the transport, on the
receive thread and on send when the driver state is 4. With a codec selector of 1 or 2 the payload is then decoded by
a bit-walk decoder using one of two model objects. The sender calls the encode entry `L2.09382`, which calls the
compressor `L2.09384` and returns a bit count; `L2.09416` converts it to bytes, and the raw payload is sent when those
bytes are not below the raw size. Medium: the model data, the compressor body and the accessor helpers were not read;
the XOR call arguments are Medium. — R2-SESSION-532, R2-SESSION-005

## Message dispatch

The client getter `L2.09386` returns a message object and the receivers read its byte +9. In the RU client (read
here, High) byte +9 minus 3 selects the handler through a byte table and an arm table; the EN client has the same
shape at the grade of R2-ENGINE-1910. The RU `allods2.exe` and RU `a2server.exe` dispatcher heads compare message
byte +4 with 1 and then use a table; EN is at the grade of R2-ENGINE-413. The header selects nothing in the receive
path to the queue, the dispatcher heads and the getter that were read; the dequeue `L2.09398` and the factory
`L2.09399` read a byte of the record, and which header byte it is was not decided. — R2-SESSION-530

## Message construction

ROM2 messages are filled into a global message object by builders and inline senders (a join message by an allocated
object; opcode at +9, word at +7, dwords at +0xa and +0xe in the two builders read) and passed to a virtual method of
the object by the bus send (RU `L2.00459`, EN `L2.00871`; Medium, EN vtable `L2.09471` read). The builders and two
inline stores are read, not every sender. The payload layout per message type is Unknown. — R2-SESSION-533,
R2-SESSION-534

## Exchange from connection to map entry

The EN routine `L2.03115` stores type 4 and calls `L2.00871`; the next routine `L2.09385` stores type 0x39 and calls
`L2.00871`; the callers and their order are not read. The server's join routine sends type 6 before it tests the
client's hero; the window ends before a return is shown, so the refusal is read as the log and message calls only. The
order of the whole exchange is Unknown. — R2-SESSION-534
