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

Server messages 0x83 and 0x84 open the shop and the inn through application messages 0x42a and 0x42b (EN, R2-ENGINE-1910). The RU arms of
0x42a and 0x42b hold the same test as the EN arms, at app +0x41c and +0x63c. — R2-ENGINE-5581

## Message construction

ROM2 messages are filled into a global message object by builders and inline senders (a join message by an allocated
object; opcode at +9, word at +7, dwords at +0xa and +0xe in the two builders read) and passed to a virtual method of
the object by the bus send (RU `L2.00459`, EN `L2.00871`; Medium, EN vtable `L2.09471` read). The builders and two
inline stores are read, not every sender. The payload layout per message type is Unknown but for the kinds named in this page. — R2-SESSION-533,
R2-SESSION-534

## Exchange from connection to map entry

The EN routine `L2.03115` stores type 4 and calls `L2.00871`; the next routine `L2.09385` stores type 0x39 and calls
`L2.00871`; the callers and their order are not read. The server's join routine sends type 6 before it tests the
client's hero; the window ends before a return is shown, so the refusal is read as the log and message calls only. The
order of the whole exchange is Unknown. — R2-SESSION-534

## Trap cell of map 53 and other divergence answers (additions)

- The one action-25 node of `53.alm` (144 x 144, one file in both roots) writes its event on cell (15, 121). That cell is outside the 8-cell ring, its type-1 bit 0x2000 and 0x200 tests are clear, its type-3 byte is 0 and its tile class is 5, and no type-4 element lies within 8 cells, so the build's stores skip it and plane-two bit 0 is clear after the build (Medium: R2-ENGINE-3243 leaves the code after the copy unread and R2-ENGINE-1214 leaves 4 terrain routines unread); that it is still clear when the trigger fires is also Medium (R2-ENGINE-3705).

- After Animate Dead places its unit the EN arm sets +0x1a0 = 1, then calls L2.04536 (id), sets the owner, lists, Group, recount and a send call L2.01056 with mask 0xa31fffff (bodies unread); the corpse's health -10001 and mask-1 send are older claims' (RU), not read in EN (R2-ENGINE-3710).

- The cast message 0x86 carries the caster id (type 0x8b with its cell in place of the id when the caster has class word 0), the spell ID 2n+8, the target id and the delay, and no power; a computer mage draws among the book slots 1..28 that its mana pays, with flag +0xa clear (uniform at divisor 0x8000, Medium) (R2-ENGINE-3714).

## Relation row 0, server map time and arena limit, hero return, purse, roster sweep and Church transport (additions)

- A registration writes, of row 0 and column 0 of the relation matrix, M[n][0] (the Player's +0x2c byte, 0 when it is
  2) and M[0][n] = 1; its loop writes row n and column n for each present i from 1 to 69, then M[n][n] = 0x12. A Player
  left at number 0 would have every store land in row 0 and column 0. RU `allods2.exe` is masked-equal to EN
  (R2-ENGINE-4580; amends R2-ENGINE-2073).
- RU `a2server.exe`, once in 16 frames: when the current `[Maps]` entry E has a value and E x 60000 minus the elapsed
  milliseconds is between 0 and one 16-frame step (unsigned) while the map is not marked ended, the index advances and
  wraps to the first entry, 0xc3 goes to every connection and the map is marked ended; the next map is the name at the
  new index. E is trunc(v x 60.0), so v counts hours (Medium) (R2-ENGINE-4581; amends R2-ENGINE-3052 and R2-SESSION-507).
- Before that change, gametypes 0 (cooperative) and 3 (arena) send message 0x92 code 0xc with the seconds left to every
  connection at each whole minute below 11 minutes and every 15 seconds in the last minute; gametypes 1 and 2 send
  none (R2-ENGINE-4582).
- Arena (gametype 3): when ArenaTimeLimit (minutes; below 1 means none) x 60000 is not above the arena's elapsed time,
  with the map not ended, the server sends 0x5c, writes and clears the score table, restarts the arena time and sets
  word +0x94 (health: Medium) to -50 on every unit of each human Player; it tests no flag of a started fight and does
  not change the `[Maps]` index (a map load from an unread part is not excluded) (R2-ENGINE-4583).
- At a fallen hero's return a Player that holds a unit gets that unit back; the RU server's producer reaches its
  new-character build only from a Player with no unit. Whether the returning Player still holds its unit is Medium
  (R2-ENGINE-4584; amends R2-ENGINE-1909).
- A Player made or reused with purse 0 gets 1000; a loaded character file then sets the stored purse, 0 included
  (load order: Medium). The RU server has one more, unconditional 1000 store in an unidentified arm (R2-ENGINE-4585;
  amends R2-SESSION-131).
- The multiplayer character list deletes no file; a "BlCh" file fails its magic test and stays unlisted. A sweep that
  deletes "BlCh" files whose dword at 0x4c has bit 0 set and bit 2 clear exists in EN and RU; neither holds a
  direct reference to it (R2-ENGINE-4586, R2-ENGINE-5614; amends R2-ENGINE-1852).
- Transport kind 4 is Winsock; the other kinds open COM objects. The Multiplayer Church acts only under kind 4, so under
  a COM provider a use does nothing after the kind test (R2-ENGINE-4587; amends R2-ENGINE-2632 and R2-ENGINE-3083).

- The target of the map 53 trap event, cell (13, 22), is open ground by its map data in both roots: outside the edge ring, no block bits, tile class 5, no type-4 element within 8 cells; the unit arrives at its centre unless something else blocks the cell (R2-ENGINE-5433, High / Medium).

- Cheat words in a hosted game: a map from the list has header dword 0x84 above 1 and shuts them. A map named by `-map"` or by a `[Maps]` line is not filtered; with a dword of 0 or 1 the unlock line works for every connection (R2-ENGINE-5434, EN, composed, Medium). The dedicated server also lets a player with the join dwords 0xf6d04773 and 4 pass the gate (R2-ENGINE-5434, R2-ENGINE-306).

## Process roles and the server key (additions)

EN `allods2.exe`, static reads.

- The application mode word +0x5d8 names the role: 0 joined client, 1 host with its own player, 2 campaign, 3 server only.
  Modes 1, 2 and 3 create the server object. Mode 1 and the mode 0 start `L2.08717` run the client handshake. Message 0x441
  also stores mode 0; its routine `L2.13378` creates no server and connects through other calls. Only a process with a server object ticks
  the session and pays experience (Medium that no other route exists). — R2-ENGINE-5220
- Message 0xe carries the server key at +0xa. The server answers message 0xf with it. The key comes from a global with no
  store found, so the value sent is 0 (Medium). — R2-ENGINE-5231


- Second game: a hosting client (EN; Medium for the RU record) reads its own character file with no length compare: past 65,538 bytes it overwrites a text array, past 66,082 the connection object; in play the EN server then ends by a fault (R2-ENGINE-5612, High / Medium, amending R2-SESSION-775 and R2-ENGINE-2631).
- Second game: a client that is removed by record 0x97 or loses its link closes its windows, ends the mission and opens the session window of its transport; no page tells why (Medium). The RU server has the arm of the Multiplayer Church (R2-ENGINE-5613, High / Medium, amending R2-ENGINE-5436 and R2-ENGINE-1913).
- Second game: no relative branch, stored address or RVA reaches the sweep of flagged character files in RU or EN; that it never runs is Medium (R2-ENGINE-5614, High / Medium, amending R2-ENGINE-4586).
- Second game: in EN and RU the number of a `[maps]` entry limits a map's time in the server-only mode to number x 57600 session ticks; its parser has no key for a game type or another time limit (R2-ENGINE-5616, High / Medium).
- Second game: the RU client shows notice codes 0xc and 0xd as a countdown for 5000 ms, keeps the arena score through 0x5a, 0x5b and 0x5c and leaves the map on 0xc3; the EN client has no arm for them (R2-ENGINE-5617, High / Medium, amending R2-ENGINE-4582 and R2-ENGINE-4583).
- Second game: Message 0x46 writes no unit health in EN, RU or the RU server (Medium for deeper callees): sub-codes 1 to 4 set retreat thresholds, formation, a player byte and a unit byte, and 0x80 is a diagnostic in EN only (R2-ENGINE-5618, High / Medium, amending R2-ENGINE-1499).
- Second game: no direct branch or stored address in the RU server reaches its own-file loader (that it never runs is Medium); a hero comes in the join record, and a bad one is refused with code 5 (R2-ENGINE-5620, High / Medium, amending R2-SESSION-775 and R2-ENGINE-2631).
- Second game: in the arena of the RU server a kill of a person by a living person gives the killer 1, allies included; a death by a monster, or by a killer who has fallen, takes 1 from the dead. The key `fraglimit` of `[settings]` sets the limit; the shipped files have none (R2-ENGINE-5760, High / Medium, amending R2-ENGINE-5617).
- Second game: the arena's result window is centred, with a title by the reason (1 score, 2 time), the players by falling score, the own row in another colour. The -50 of the round's end does not reach a hero whose fall is over (state 0x10): he left the owner's unit list; his score is cleared and he asks for the return as usual (R2-ENGINE-5761, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4583, partially retracted: when a living hero dies).
- Second game: unit word +0x94 is the current health and +0x96 its maximum: the damage object subtracts the blow from it (R2-ENGINE-5762, High, amending R2-ENGINE-4583).
- Second game: the countdown line plays `Sfx15` "message" and has the common colour of message lines, white by default (R2-ENGINE-5763, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4582).
- Second game: the RU server loads the next `[Maps]` entry by itself after the last human Player is gone, in a new session; the clients have to join again. The server-only mode of the EN `allods2.exe` goes to its main state (both Medium) (R2-ENGINE-5766, High / Medium, amending R2-ENGINE-5616, R2-ENGINE-4581).
- Second game: `allods2.exe` sends no countdown, in its server-only mode neither (R2-ENGINE-5767, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4582).
- Second game: Change Map in the menu of a multiplayer game shows a host the map choice with the first row selected and a joined client the window "Create or Join Game" (its list, where the connection kind has one, with the first row selected); Exit to Main Menu shows both the main menu (EN) (R2-ENGINE-5857, High / Medium, amending R2-ENGINE-5289).
- Second game: the map choice list marks the chosen map with `graphics\interface\server.bmp`, 20 x 18, at the start of the row; it is the same for host and joiner, and only a host's click moves it (R2-ENGINE-5862, High / Medium, amending R2-ENGINE-5289).
- Second game: in teamplay of the RU server each team has a rune (Quest RuneF, Quest RuneA) that the server lays on the team's start cell; the enemy's one is no item for its carrier but a mark in the session: it refuses him the five scroll kinds, Teleport, Stone Curse and Invisibility, and scores `flagscore` for his team when the hero of the player in the carrier word, whichever unit took the rune (R2-ENGINE-6260), comes within 2 cells of his own start cell; the shipped `srv.cfg` leave `flagscore` unset, so 0 (Medium) (R2-ENGINE-5863, High / Medium, amending R2-ENGINE-5615, R2-ENGINE-4566).
- Second game: in teamplay of the RU server the side of a player is dword +0x22 of the hat's record 0xdd, whose writer is outside the installs; at login the same side is allied both ways and the other hostile (names Medium), and `Red` and `Blue` follow (R2-ENGINE-5902, High / Medium, amending R2-ENGINE-4864, R2-ENGINE-5863).
- Second game: a dead unit leaves its owner's list for the corpse list at the next actor pass; a raised body is a new unit of the caster's player; a player who leaves takes the units of his list, not his bodies (EN) (R2-ENGINE-5905, High / Medium).
- Second game (EN): list of games: the window stays alive during the search; each game once by its identifier; a name equal to "-computer-" first, then byte order. A hosted game carries the hero's name, so the own game is normally not first (Medium) (R2-ENGINE-5990, High / Medium, amending R2-ENGINE-5857).
- Second game (EN): failed connection or refused join: a box names the reason, then "Create or Join Game" (main menu if DirectPlay cannot be made); a Winsock start ends the program. The Winsock port is fixed, 16415; none is split from the address text (R2-ENGINE-5991, High / Medium).
- Second game: slow link: the EN Winsock server drops a client whose send fails or takes over 500 ms; on DirectPlay TCP/IP the game drops at 65536 unacknowledged bytes or 16 s by default; RU's socket sender has no time test. No pause found (Medium; the drop of a DirectPlay client by the server has a waiting loop, R2-SESSION-925) (R2-ENGINE-5992, High / Medium).
- Second game (EN): MaxPlayers (1..16) bounds the connections of a session, 2 for serial and modem. A joiner without a disc needs discs in the game by the human players already listed: 1 for up to 2, 2 for 3..5, 3 for 6..9, 4 for 10 and more (R2-ENGINE-5993, High / Medium, amending R2-ENGINE-2072).
- Second game (EN): only the Winsock server checks a login, against `passbase.txt` in the start folder: four lines per record, exact match. No file, no login. Neither install ships it. In RU no direct call or stored address reaches the check (Medium) (R2-ENGINE-5994, High / Medium).
- Second game (EN): message 0xbf carries the host's map file name and a sum of its dwords. A client whose own file gives another sum, or that has none, fetches the map in 4096-byte parts, shows two lines while it loads, and replaces its file (R2-ENGINE-5995, High / Medium).
- Second game (EN): no window shows the computer's network addresses: no direct call or stored address leads one to the code that runs IPConfig (a computed call is not excluded, Medium). A TCP/IP host uses the typed address, or none (R2-ENGINE-5996, High / Medium).
- Second game (EN): the host's next map keeps every connection. Joined clients leave the mission on message 0xb8 and see the map view; on 0xb7 it goes on by itself if the hero fits the level of the row chosen in the client's own list, else closes with Cancel (the test's meaning: Medium) (R2-ENGINE-5997, High / Medium, partially retracted: whose level is tested).
- Second game (EN): `srv_send.txt` is not read: its reader has no direct call or stored address (a computed call: Medium). The server-only game reports to the `reporttowww` addresses at map start and end, join, loss, removal, every 300 s, and waits (R2-ENGINE-5998, High / Medium, amending R2-ENGINE-2142).
- Second game (EN): the routine of the text "can't Run server because Init was not successfull." has no direct call or stored address (Medium). When the data load fails, the campaign start aborts; the other four starts go on without a server (R2-ENGINE-5999, High / Medium).

- Second game: the search for network games lasts 1500 ms, 300 ms or 60 s by the connection kind, or the time-out of the connection's caps; the page works on, Escape or Cancel ends the search, and when the chosen game is gone row 0 is chosen (EN) (R2-ENGINE-6110, High / Medium).
- Second game: talk on the map choice is record 0x91 with channel 4; the server sends it to all clients, the sender too, who sees it only then; the field's width limits it, and message 0xae moves a client's row to the host's map only when the client's search finds it (EN) (R2-ENGINE-6112, High, partially retracted: the move of the row).
- Second game: login record 0x0f carries a name and a password for the server's `passbase.txt`; no sender of its trigger was found in EN (Medium), RU posts it and answers with record 0xd0 in place of the login record, and the window "Enter your name" is never opened (R2-ENGINE-6113, High / Medium).
- Second game: the server-only page shows a table of players, a line of counts and the log; a typed line reaches all players without a name, and `#disconnect N` and `#curse N` select the two arms of `L2.12665` (R2-ENGINE-6114, High, amending R2-ENGINE-2716).
- Second game: message 0x3b asks the server for 4096 bytes of the map file from an offset and record 0xc0 answers; message 0x3e would add the return of LeaveLocation to the player's gold, but that return is always 0, so it is never sent (R2-ENGINE-143); message 5 has no sender found (EN) (R2-ENGINE-6115, High / Medium).
- Second game: a text record (kinds 0x91, 0x06, 0xbf) is kind, dword, length, text and zero. In EN the length is one byte, so a text of 256 or more characters arrives cut to its length modulo 256 plus 1, without the zero (what follows: Medium); in RU it is a word (R2-ENGINE-6121, High / Medium).
- Second game: a message longer than the room left in a packet of 142 bytes is split over packets; header byte +7 counts the end marks 0x64 in the packet, and the receiver decodes nothing while no waiting packet has one. If the mark never comes, all wait (Medium) (R2-ENGINE-6122, High / Medium).
- Second game: the 159-byte record with three arrays of 26 words has no constructor call, so it is neither sent nor read (Medium: direct references) (R2-ENGINE-6123, High / Medium).
- Second game: after an arena round (reason 3) the RU client closes its connection as the window opens; after OK the mission ends and the connect window opens, where the player must press OK; no routine read joins the next map by itself (Medium) (R2-ENGINE-6141, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761, R2-ENGINE-5766).
- Second game: a player who leaves by the menu and one who loses his link get the same mark, Player +0xa50; no leave record was found (Medium). The hero is gone 14 to 29 ticks after the server sees the end of the link (Medium); over Winsock the mark is the clock + 300, about 4800 ticks more (EN) (R2-ENGINE-6142, High / Medium, amending R2-ENGINE-5992, R2-ENGINE-3083, R2-ENGINE-5613).
- Second game: in teamplay (RU a2server) side 0 starts at the map's first start cell and side 1 at the second, with no test of the count; with one cell side 1 takes the word behind the list (Medium: heap), and a zero coordinate gives random ones from 30 through 100 inclusive (R2-ENGINE-6143, High / Medium, amending R2-ENGINE-5863, R2-ENGINE-5902).
- Second game: the RU client draws score record 0xc2 in a panel at (10,20) that key W toggles in a score game from the server list; in the arena F2 or control 5 of the game menu opens the full list (R2-ENGINE-6259; the older clause on a button of the panel is retracted) (R2-ENGINE-6144, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761).
- Second game: notices 0x100 to 0x107 of the runes are rows 0xc2 to 0xc9 of patch.txt; units of the map players `Red` and `Blue` count kills for the sides; who takes a sack with a rune gets the rest of the sack (RU) (R2-ENGINE-6145, High / Medium, amending R2-ENGINE-5615, R2-ENGINE-5863, R2-ENGINE-5760).
- Second game: any unit that a player orders to pick up takes a rune, not only a hero, and loses its timed effects. The return is scored at the cell of that player's hero, whichever unit took it, and the refusals go by the player number. When any unit of that player dies, the rune falls into the sack on that unit's cell (RU a2server) (R2-ENGINE-6260, High / Medium, amending R2-ENGINE-5863 and R2-ENGINE-6145).
- Second game: a player alone on the map he hosts cannot pause: the Pause key and the stop under an open window need the campaign, and no routine of the tick chain tests the number of players (their callees: Medium) (R2-ENGINE-6262, High / Medium, amending R2-ENGINE-1181 and R2-ENGINE-5011, which is partially retracted in another clause).
- Second game: when a player connects to a running map the others read main.txt rows 0xcc, name, 0xcd (new) or 0xce, name, 0xcf (his name was still on the server) for 5000 ms, without a sound; one who returns reads rows 0xd0, name, 0xd1 (R2-ENGINE-6263, High / Medium).
- Second game: the number a player asks for at the next join is byte A +0x30 of his own `.a2c`; the server's loader does not read that byte and no client routine stores the given number (Medium: a server that keeps characters in the same folder overwrites the file) (R2-SESSION-910, High / Medium, amending R2-SESSION-514).
- Second game: `allods2.exe` (EN = RU) never packs a packet and never opens `Packer1.dat` or `Packer2.dat`: the setter of the packing mode, the writer of the files and the ratio routine have no direct call or stored address (a computed call: Medium), and neither install holds the files (R2-SESSION-922, High / Medium, amending R2-SESSION-532).
- Second game: a DirectPlay provider enters the list of connections by its identifier (modem 1, IPX 2, TCP/IP 3, serial 0; Winsock TCP/IP 4 is put first) and another provider is left out; names of providers, modems and players are copied without a length test; COM1 to COM4 are always listed; with no modem the two buttons of the modem window are disabled (EN) (R2-SESSION-923, High / Medium).
- Second game: `#show latency` prints the asker's own delay, twice the median of 128 acknowledgement times held within 50 and 2000 ms or the value of `#set latency` (0, or 50 to 10000), and packets sent again per new packet in percent; Winsock has no such counters and shows a loss of 0 (EN) (R2-SESSION-924, High / Medium).
- Second game: a DirectPlay client dropped by the server over a provider without guaranteed delivery is first sent what waits for him, in a loop with Sleep(10) under the transport lock that ends at the sender's limits (that the host stands still: Medium); a Winsock client is closed at once; received packets that are not decoded yet go back to the pool (EN) (R2-SESSION-925, High / Medium, amending R2-ENGINE-5992).
- Second game: orders, map parts, character files, word lists and item lists carry their own length, and no reader tests it against the record; the item list has room for 0x8000 bytes and a length word; the adder takes at most 253 units into one order and the rest get none (Medium: senders) (EN = RU; the kinds: EN) (R2-SESSION-926, High / Medium).
- Second game: an item takes 3 bytes in a bag message, 5 from a quantity of 64, and with effects 7 plus 2 or 4 per effect, except types 3 and 4 and quantity 0, which take the first form; the writer does not test the buffer of 0x8000 bytes, which 10,922 plain stacks fill (EN = RU). A second item form has no way in (Medium) (R2-SESSION-927, High / Medium).
- Second game: the sender word of a message is the player number, or before the join 0x4000 | (connection number & 0x3fff), the client's place in the transport table (Medium), so two connected clients do not answer to one number (EN = RU) (R2-SESSION-928, High / Medium).

- Second game EN messages: 15 of 23 classes have a fixed length, 1 to 159 bytes with the number; the line carries no length. A copy made by the class loses the body in five classes; no copy was found in play (Medium) (R2-SESSION-939, High / Medium).
- Second game (EN; RU in part): one packet can close at most 29 batches, so its one-byte count of end marks cannot wrap; no limit on the waiting list was found (Medium). Bytes and marks are taken strictly in the order of the list (R2-SESSION-940, High / Medium).
- Second game (EN = RU) unit record for other players: facing goes as one of 16 directions, rounded to the nearest; the place as a whole cell. A walking unit is given with the cell its step goes to; the place inside the cell is not in it (R2-ENGINE-6384, High / Medium).
- Second game: the RU server's sack pass removes, above its limit, only a sack whose dword +0x44 is 0, and tests no item. Sacks with a rune at its base or of a dying hero have 1 and stay; the sack of a rune that another unit drops at its death on a cell without a sack can be removed until the loss counter sends the rune home (R2-ENGINE-6438, High / Medium, amending R2-ENGINE-5621 and R2-ENGINE-6260).
- Second game (RU client): a row of the arena's full list is "place. name" at the left and the score at the right edge; the panel has one line, "own place/number of names own name", and the own score apart at its right edge, or before the start patch.txt row 0xb7 or 0xb6 (R2-ENGINE-6439, High, amending R2-ENGINE-6144 [a button of the panel and the unit under the flag partially retracted]).
- Second game EN, DirectPlay without guaranteed delivery: the game numbers packets, keeps each until its number returns, resends after a set wait or twice the mean delay, reorders early ones. Over 64 KB waiting or too old a packet drops the client (R2-SESSION-979, High / Medium).
- Second game EN, second network game in a run: a host gets new client records and tables, a joiner only new packet numbers and delay. Connection numbers go on. A joiner's unanswered DirectPlay packets are not cleared and meet the new host (Medium) (R2-SESSION-980, High / Medium).
- Second game messages: each served number has one object, EN 106 numbers, RU 136, over 22 objects. EN: an unserved number is logged and taken as one byte; its body is not skipped, so its bytes are read as next numbers (R2-SESSION-981, High / Medium).
- Second game: EN: each opening of the generator page shows the first figure and keeps the difficulty. A default name is replaced by line 20 of `npcnames`, always the same (R2-ENGINE-6791), an empty one stays. In a network game a return from the sheet loses the typed name, statistics, skill and face, not the clan line; a clan line without ":" leaves the old player number. The RU routines of the opening differ in field offsets only (R2-ENGINE-6552, High / Medium; its random name is withdrawn by R2-ENGINE-6791).
- Second game (EN = RU): every OK of the character page builds a new hero from the figure. So after a return from the sheet statistics, skill and face are the figure's first ones again; outside the campaign only the clan line and the difficulty stay (R2-ENGINE-6552, High).
- Second game: the arrow of a drop-down has two pictures, plain and pointed at, none for held or open. Its line is 24 high, the arrow 20 by 20, the list hangs below at full width. The page picks each list's row from a stored setting; an unknown speed gives the first row (R2-ENGINE-6554, High / Medium).
- Second game: `-latency` (50 to 10000 ms) is told to the server at a join; `-timeout` (1 to 120 s, else 15) limits the waits for the join, a mission's entry and the upload. Without the word a DirectPlay link's limit for a record without an answer is 3 s, raised to 16 s on modem and TCP/IP (R2-ENGINE-6555, High / Medium).
- Second game: a second game in the same run finds the rule tables and the server settings of the first, and after a LOAD may find old quest entries of the server (Medium). The world's lists are emptied at the end of a session; the loading of a new map deletes all quest entries (R2-ENGINE-6558, High / Medium).
- Second game: seven client routines have no caller in EN (Medium; RU bodies equal): a box with a free text, a colour rule that rounds instead of cutting, the removal of an aimed scroll from the pack at the client, and four helpers. None holds a text, picture or sound that a player misses (R2-ENGINE-6560, High / Medium).

- Second game EN: some messages go out with bytes left in their object by an earlier message, as the sender leaves a field unset. No receiver reads such a field (Medium), so play is the same; only the bytes on the line differ (R2-SESSION-1011, High / Medium).
- Second game EN: client and server share each program-long message object, and 13 server arms can refill the one they are handling. Each copies what it needs first and reads nothing of it afterwards, so no order is garbled (Medium) (R2-SESSION-1012, High / Medium).
- Second game EN: the game never packs a packet (Medium) but takes one marked packed. With mark 1 or 2 and bits to unpack it reads address 0, a fault (Medium: not run). Mark 3 or more gives an empty packet. The RU server never packs (Medium) (R2-SESSION-1013, High / Medium).
- Second game EN: the lists of modems, connection kinds, found games and players grow by one record, with no limit and no test for lack of memory. A repeated search frees the list of games, and until it ends the program keeps the old address (R2-SESSION-1014, High / Medium).
- Second game EN Winsock host: an ended line keeps its place until the host's next pass finds nothing left to send to it; then the place is free for a new client. The new one has another number, so old packets never count as his (R2-SESSION-1015, High / Medium).
- Second game EN: a packet is at most 142 bytes over every kind of connection, by a fixed number. The program can ask the transport what it takes, but nothing calls that routine (Medium: direct references) (R2-SESSION-1016, High / Medium).
- Second game EN: one sender serves four bare messages, given only a number: 0xb7 (map ready), 0xb8 (mission left), 0xaf (host shuts down) to all, 0xb7 and 3 to one joiner. Clients do nothing on 3; the host's own on none of them (Medium) (R2-SESSION-1017, High / Medium).
- Second game EN: another player's unit, unless of a hero's class number, has its clothes sent by 0x9c only while he does not know it; a later change is not told him (Medium). Marks 0xffb of the full state leave out worn slot 3 (+0x214) (R2-SESSION-1018, High / Medium).

- Second game (EN) `passbase.txt` is read again only when its time is later than at the last login; an older file is passed over. A login while it is missing shuts out all until the server restarts (Medium: no other setter of the name) (R2-SESSION-997, High / Medium).

- Second game: rows only come into the map list. A joined client looks for the host's map only if the host's row number is below its own count, and tests the level of its own row. OK with no row reads before the list (crash: Medium) (EN) (R2-ENGINE-6672, High / Medium, after which R2-ENGINE-5997 and R2-ENGINE-6112 are partially retracted).
- Second game: asking for the internet server list again puts the choice on row 0, so another server can be chosen; OK is tested anew for that row (EN) (R2-ENGINE-6673, High).

- Second game EN: no routine was found to ask a message for a copy of itself, so the 18 copy routines of its classes never run (Medium: 726 calls of the form register plus 4 searched, 711 of them ends of objects) (R2-SESSION-1043, High / Medium).
- Second game (EN = RU) measured delay of a DirectPlay client: every 128th answer sets it to the 65th smallest of those 128, held within 25 and 1000. Up to 63 late answers never become it; a late value needs 64 late of 128 (R2-SESSION-1044, High).
- Second game EN Winsock server: a join that comes before an accepted login is passed over without an answer or a log line. The connection keeps the login name at +0x2a0; games over DirectPlay hold -1 there and need no login (R2-SESSION-1045, High / Medium).

- Second game: closing the program inside a town writes famehall.dat and the settings, log lines only in the server-only mode, and makes no save and no character file (Medium: indirect calls were not followed); goods on the deal table or in the hand, a typed text and all since the last save are lost (R2-ENGINE-6732, High / Medium).
- Second game: the record of an order cannot be overrun by its count; a map part, a word list and an item list longer than their room (65,536, 131,072 and 32,768 bytes) reach other data of the program 2, 2 and 1 bytes further on, for the item list also the object list, the unit registry and the rules; only bytes that wait on the line are written, and no sender with such a length was found (Medium) (R2-SESSION-1035, High / Medium).
- Second game: in seven classes with a counted body the sender writes as many bytes as the receiver takes, a count of 0 included, so an empty list leaves nothing on the line; the receiver of message 0x9c takes its length from the mask of the message before (effect in play Medium); the copy routines of map part, character file and word list copy by a length field that is not set yet, and no such copy was found in play (Medium) (R2-SESSION-1036, High / Medium).
- Second game: a network connection has no packet records in store at its start, makes one whenever the store is empty and puts it back after use; the store is freed only with the connection object at the end of the program, so it never shrinks; a record holds 142 bytes of data and a longer message is parted (R2-SESSION-1037, High / Medium).
- Second game: the login file is read at each server start, and nothing of an earlier hosting stays; missing lines of a record count as empty, and an empty line after a whole last record makes a record with an empty login and password (that a client can send them: Medium) (R2-SESSION-1038, High / Medium).
- Second game: connection values are read from the registry without a test of type or result: a missing phone number repeats the one before it, any `phonebooksize` is obeyed, an over-long value is refused (Medium); the store copies texts unmeasured (R2-ENGINE-6792, High / Medium).
- Second game: the test of an internet server row says no for an empty list, yet an empty good answer leaves OK as it was (EN); a missing field reads the start of the last one that is there; the level is held to 1 to 4 and compared with the character's bounds; of the numbers only 16 refuses. RU has a way round the level (R2-ENGINE-6797, High).

- Second game: an EN and an RU program look for the same network games and no version test was found in the join (Medium). 96 of 106 message kinds have one length; the ten with a text do not, and the join holds one: the map's name (R2-SESSION-1075, High / Medium).
- Second game (EN; class equal in RU): the first 0x9c about clothes that a program which has sent none receives is read 22 bytes short: that person gets no clothes, the rest is taken as messages. The next ones are whole (Medium: play) (R2-SESSION-1076, High / Medium).
- Second game EN: the number that a message object is made with goes out in one case found, the talk (0x91, six sends). The other senders store the number. Records for the map's name and text 0xbf are never freed (1,039 bytes each) (R2-SESSION-1077, High / Medium).
- Second game EN: a leave that still waits at the program's end does no harm. The ended message object keeps a full table of the base class, so one byte 0x97 goes into packets that nobody sends, and the log gets the line about the player (R2-SESSION-1078, High / Medium).
- Second game (EN = RU): the host's own player gets messages in the same packets as others, handed over in memory, not packed or sent by transport. With the other end gone the packet is dropped, unreported (Medium) (R2-SESSION-1079, High / Medium).

- Second game (EN; RU but the join) network game: a newcomer who gets the number of a player who left takes over no quest, notice, friend or foe, unit or knowledge of things from him. That no other table goes by number is Medium (R2-ENGINE-6944, High / Medium).
- Second game EN network server: its next map, won or not, goes through the same leave as a campaign win. Script state and drop places are cleared and made anew, so no place stands twice. That no other way leads to the next map is Medium (R2-ENGINE-6946, High / Medium).
- Second game EN network game: a join under a name in use, a computer player's too, is refused; the same character (Medium: two identity words) whose connection is gone takes his old place. So joins give no name twice (R2-SESSION-1092, High / Medium).

- Second game (EN; RU in part): map choice page: the chat list starts empty at each opening, takes a row for each message and has no limit, a wrapped message gives its last piece; the players' list is the client's table from entry 16 up, in the order of the numbers (R2-ENGINE-6913, High).
- Second game: a second press of Sell or Buy before the answer sends a second order, which names the unit and no goods; the server finds the goods gone and pays or takes nothing twice (R2-ENGINE-6916, High).
- Second game (EN): the client's table of units is emptied at once at a join, at Back on the character page and at the opening of the main menu; that frees no unit, the one shown there is freed next. A number met again finds the same unit (R2-ENGINE-7004, High / Medium).
- Second game EN: a field that a sender leaves unset is 0 in the first message of its class in a run, sent or received; only later ones carry old bytes. Ends and copies of message objects do nothing in play (Medium: copies) (R2-SESSION-1115, High / Medium).
- Second game, RU: message 0x441 connects to the address of the web box and sends record 0xd0 with two numbers in place of the login record (R2-ENGINE-7147, R2-ENGINE-6113, High).
- Second game, RU: the level test of a server row falls away for the page's kind of address, a game type other than the first and a web box closed with Ok (R2-ENGINE-7149, R2-ENGINE-6797, High / Medium).

- ROM2 EN static messages in the 21 pairs examined use the same object for creation and the registered end. (R2-SESSION-981)

- ROM2 EN fixed message copy routines read here start the byte range at +9. The base takes only one byte. (R2-SESSION-939)

- ROM2 EN text message copy includes the byte following the counted characters. Two other makers set only the class table after base initialization. (R2-SESSION-1036)

- ROM2 EN table L2.22004 points to a deleting wrapper that restores the base table before testing the delete flag. (R2-ENGINE-6123)

- ROM2 EN message ends here converge on table L2.16383. Their deleting wrappers free self only when argument bit 0 is set. (R2-SESSION-1078)

- ROM2 EN the eight individual strings and the eight text tables have separate end callbacks. The table end guards each call with its own bit. (R2-ENGINE-6558)

- ROM2 EN the send and release paths share an active-record test that requires transport +4 and the first record dword both equal to 1. (R2-SESSION-1015)

- ROM2 EN the unread test used within L2.22001 requires signed +0xa0 strictly greater than +0xa4. Equality fails. (R2-ENGINE-6122)

- ROM2 EN the turn step uses the unsigned speed at +0xa in the block addressed by unit +0x1c0. A remaining turn equal to the speed finishes in that step. (R2-ENGINE-6384)

## State across actions and saves

- EN (High) The local host bypasses TCP acceptance via local queues. MaxPlayers 2 allows two remote sockets before separate admission checks. (R2-ENGINE-5993)
- RU (High) a2server uses the second word without a count test. Either coordinate zero triggers two inclusive draws from 30 through 100. Actual cell Unknown without that word and RNG state. (R2-ENGINE-6143)
- RU (High) a2server maps only admission value 1 to side 1. Both arrival sides are Unknown without the external hat records. (R2-ENGINE-5902)
- EN (Medium) An offer is outside the saved pack. On a persistent server an older file can restore it only if still current. A successful write during absence excludes it (R2-ENGINE-7103, R2-ENGINE-5285). (R2-ENGINE-4105, R2-ENGINE-5077)

## Static cases and limits


- RU dedicated server requests the next map automatically after both lists drain. EN server-only returns to menu on the traced message path (R2-ENGINE-5766). (Medium, R2-ENGINE-5766, R2-ENGINE-4581, R2-ENGINE-5616).

- EN CROSS2: after Space the original hero returns and the raised unit stays, given a separate raised object and a valid return request. (Medium, R2-ENGINE-5771).

- EN and RU should fail to enter a common named map in either host order given normal message 06 delivery and different length fields (R2-SESSION-1075). (Medium, R2-SESSION-1075, R2-SESSION-981).

- EN default DirectPlay TCP/IP gives up above 16000 ms packet age or above 65536 waiting bytes. A positive stamp between ticks takes 15..30 further ticks to remove the player if the clock advances. (Medium / Unknown, R2-SESSION-979, R2-SESSION-925, R2-SESSION-940).

## Client observations

EN modem field 3 fits 29 narrow digits typed into an empty line. (High, R2-ENGINE-6792)

EN retains the new connection row in memory. A restart restores the prior registry value if read-only access is enforced. (Medium, R2-ENGINE-6348)

EN TCP/IP uses latency as the shortest wait before the same unacknowledged record is sent again. A first send is not held back by it. (High / Unknown, R2-ENGINE-6555)

EN hands DirectPlay an empty host address string when the TCP/IP field is empty. Which adapter answers is Unknown; DirectPlay was not read. (High / Unknown, R2-ENGINE-5996)

EN sets no time limit of its own on a report: the tick waits on a synchronous URL open for each configured address. WinINet's own timeouts were not read. (High / Unknown, R2-ENGINE-5998)

EN a program that has sent no 0x9c misses the clothes of the first one it receives. A later change of an already known non-hero is not sent by 0x9c. A player's hero (class 0x21 to 0x3f) gets 0x76 at each change instead; whether his clothes show at first sight was not traced. (High / Medium, R2-SESSION-1076, R2-SESSION-1036, R2-SESSION-1018)


## ROM2 conditions in play

- RU reason 3 cannot use the old connection, even if another sender later reconnects. Automatic reconnection remains unproved. (R2-ENGINE-6141, High).
- In EN a detached eligible corpse can supply Control Spirit after the owner leaves, provided the old body update and new placement succeed. The new owner comes from the caster. (R2-ENGINE-5905, Medium).
- RU server Human return with positive +13c restores five bases, clamps each to 0 through 100 and adds its modifier. Modes 1 and 2 give base 70, mode 3 uses retained XP, mode 0 uses reduced XP. (R2-ENGINE-1909, Medium).
- EN a denied temporary open with mismatched sum reaches the failed seek path and prevents ordinary admission. A sum collision skips the transfer. (R2-ENGINE-5995, Medium).
- EN host OK with no maps dereferences address FFFFFFFC under the empty-list assumptions. No normal menu return follows that access on a standard mapping. (R2-ENGINE-6672, Medium).


## Static findings and limits

EN DirectPlay TCP/IP, Medium for queue survival. With default limits a surviving unacknowledged packet already 20 seconds old fails the 16 second limit on retry. An empty queue has no such obstacle. First-attempt success is Unknown without packet and provider state. See R2-SESSION-980.

EN, Medium. Join has no stable host guarantee across refresh. Before publication the old array can already be freed, afterwards the same row can denote another session. Whether the intervening pages finish inside that interval depends on input and enumeration timing. See R2-SESSION-1014.

At 1024 by 768, Medium for displayed text. Of 300 repeated a letters the input accepts 285 and the EN record transfers 30 letters without a terminator. For i it is 300 and 45, for W 159 and 159. RU carries 285, 300 and 159 respectively. The two screens have no unique count without the text, routing and previous buffer contents. See R2-ENGINE-6121.

EN, Medium for other screens assuming continued rendering. No immediate in-mission removal on the traced path. The hero can remain through a blocked send or retry until removal with 0x97 after the clock passes the mark. Winsock adds 300 clock steps. DirectPlay TCP/IP stops a client over 65536 queued bytes; equality alone passes. Delay depends on link and scheduling. See R2-ENGINE-5992, R2-SESSION-925.
- Second game: the player's own hero is treated by the Retreat setting like a hired man: class byte 0, back-off 0, flight at 0, 10 or 30 percent, whatever he wields (R2-ENGINE-7492, R2-ENGINE-506, R2-ENGINE-1499, High).
- Second game, arena: a living hero who gets the -50 of a round's end dies when his fall is over; with a monster as last attacker his player's score word is then -1 while the list still shows 0 (R2-ENGINE-5760, R2-ENGINE-5761, High; R2-ENGINE-5761 partially retracted: when he dies).

- Second game: a character file is written without a word; no use asks for the text row for it by a fixed number (Medium: computed rows) (R2-ENGINE-7540, High / Medium).
- Second game: in the 25 saves that the original wrote in its own play the class byte of the Retreat setting is 0 in all 879 group members, 45 of them of the human player (R2-ENGINE-7492, High).

- Second game, RU: a server list read from a web page leads only to DirectPlay games over TCP/IP; the way to `a2server.exe`, over Winsock, goes through a hat (R2-ENGINE-7149, High).
- Second game: seen in play, an EN copy whose mode word +0x5d8 was written to 3 by memory shows a console with an empty player table and a map list (EN) (R2-ENGINE-6114, Medium).
- Second game, seen in play: a server alone (EN) whose own character file has 70,286 bytes ends by a fault when that player joins; with 527 bytes he joins (R2-ENGINE-5612, Medium).
- Second game, seen in play: with a `[Maps]` list in `server.cfg` the server alone (EN) starts the map and a client joins it (R2-ENGINE-6114, Medium).
- Second game: the page of a server alone (EN, DirectPlay) has no test for a missing connection; painted once with a player on the map, it ended the program (Medium: one start, the mode written) (R2-ENGINE-7630, High / Medium).

## A carrier leaving teamplay

The RU server can defer removal on a kind-4 disconnect (a lost link; menu exit too: Medium) while both teams are ready. When it removes an admitted carrier it processes units in owner-list order and clears their owners. A rune still assigned to the player then goes to its home cell. Earlier death can drop it first. (R2-SESSION-1277, amended)

## Arena readiness on admission

RU view +0x49b8 starts at zero. Record 0x5c sets one for admission (reason zero), a new name or round end. Record 0x5a clears the lists, leaving the flag. The other writer copies 0xc2 payload dword one. No type-3 sender of that record was identified among the 13 direct calls. (R2-SESSION-1278)

## Rune return and ready text after a disconnect or admission

- The rune of a leaving carrier returns in the removal pass, not at the disconnect. A pending player keeps it until a forced removal; he cannot join again. (R2-ENGINE-5863, amended)
- The arena W panel shows a ready text only while the ready flag is 0, which after the admission record it is not (Medium). (R2-ENGINE-6439)

## Second game: a lost player, shop, orders, routes and fallen units

- Second game, ready teamplay: a dropped carrier keeps the enemy rune until he is removed by force; he cannot join again (R2-ENGINE-5863, partially retracted, High / Medium).
- Second game, ready teamplay: after a lost line (menu exit: Medium) a player cannot rejoin; a hub query about his character or the operator removes him (R2-SESSION-1283, High / Medium / Unknown).
