# Claim registry — ROM2 SESSION (multiplayer socket, message surface, state ownership, save and character files)

Level 2 ledger. Index: [registry.md](registry.md). Legend: `✔ promoted` (also in a spec) ·
`● active` · `✖ retracted`. IDs are permanent.

This ledger is a static read of `gameversions/rom2-ru/allods2.exe` and `a2server.exe` (never
executed, no network connection opened): PE import/section tables, an independent byte-level
ordinal and call-site scan, Ghidra decompilation, and named literal-string xrefs; two rows also
cross-check `gameversions/en/rom.exe`, scoped to one function each. Two rows (`R2-SESSION-003`,
`R2-SESSION-010`) describe a structural byte layout (a wire message frame; a record-dispatch
arity) and are cross-published on canonical format pages — see
`experiments/EXP-2002-session-model/format-surfaces.tsv`. The rest describe process and session
behaviour, not a stored or wire layout. This ledger cites `claims/rom2-engine.md` and
`claims/rom2-asset.md` by id where an existing row already covers an address or population this
ledger reaches, and never restates their evidence. `R2-SESSION-001` through `022` are reserved
(`pipeline/ALLOCATIONS.md`); `011`–`016` are retired unused, recorded in
`experiments/EXP-2002-session-model/EXP-2002.md`. `R2-SESSION-017` through `022` (topic Save and
character files) read the save routines, the `scenario.dll` save record and the character-file
routines of `allods2.exe` statically; see `experiments/EXP-2005-rom2-save-format/format-surfaces.tsv`. The widths and operands behind `R2-SESSION-017` through `021` are listed in
`experiments/EXP-2005-rom2-save-format/evidence/operands.tsv`; the decompiled bodies are not
committed and are reproducible only by running `tools/ghidra/DecompAddrs.java` at the cited addresses.

## A save that fails, and a save cut short (EXP-2415)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1249 | ROM2 EN: when a campaign save cannot be written, the page is already shut and the game goes on. The player gets a system box without text (Medium), no game sound. Only a file that opens loses its old content. | High / Medium | ● active (branch candidate) | [EXP-2415](../experiments/EXP-2415-last-unknowns-2/EXP-2415.md) |
| R2-SESSION-1250 | ROM2 EN: the Load and Save lists show any file that starts with Bsg&, also a cut one. Cut at or before the label, it takes the label of the file read before it, or a mix. An empty file repeats that label too. | High | ● active (branch candidate) | [EXP-2415](../experiments/EXP-2415-last-unknowns-2/EXP-2415.md) |
| R2-SESSION-1251 | ROM2 EN: LOAD of a cut save tests no result and says nothing of the file. Cut before the client's mark, it ends the program (Medium: read, not run); cut after the mark, the game opens in part. | High / Medium | ● active (branch candidate) | [EXP-2415](../experiments/EXP-2415-last-unknowns-2/EXP-2415.md) |

### R2-SESSION-1249

EN `allods2.exe`. Save exists in the campaign only: the menu row is grey elsewhere (`L2.12733`), key S asks for mode 2 (`L2.19917`), and the driver `L2.00860` has two callers, the page's end (`L2.20377`) and the program's own save (`L2.20376`).

There is no quick save among the callers of the driver: the two are the Save page and the program's own save (message 0x442, `game9998` or `game9999`). The server's save has a second caller, `L2.14117` in the order dispatcher; it ignores the result too.

| Step | Test | When it fails | The old file |
|---|---|---|---|
| the server's part opens the file (`L2.00861`) | yes, returns 1; the driver ignores it | goes on | untouched |
| head, size and packed data are written | the write routine raises an exception (`L2.03885`) | box | cut to nothing; the new beginning stays |
| the end of the packed part goes to offset 4 | as above | box | as above; offset 4 holds 0 |
| the driver opens the file again | none (`L2.00862`) | the first seek raises an exception (`L2.03884`), box | untouched when the first opening failed too |
| the client's part is written | the write routine raises | box | the new file without a whole end |

- **The box.** The exception reaches `L2.25672`, which asks it for a report (`L2.25673`). The text would be string resource 0xf1a0 + cause (`L2.25675`); the program has no string resource, so the text is empty. `L2.26563` shows the box of Windows with the stop sign and the application's name. The game starts no sound of its own.
- **After the box** the game goes on. The page has left the screen (`L2.26564`) and the bit that holds the game is clear (`L2.26565`) before the save begins. Left out are the restart of the clock, the deletion of the page object, a repaint and one posted message. The clock `L2.03527` makes up for at most about 17 ticks. After the program's own save only the clock follows (`L2.00857`).
- **A hidden or system file** (Medium: a rule of Windows). The first opening, which makes the file anew, is refused; the second one may succeed, and then the client's part is added to the old save.

**Confidence.** High for the tests, the order and what is skipped. Medium for the look of the box and the hidden file, which rest on Windows. `L2.00861` and `L2.03885` have equal RU bodies, and the RU driver differs in field offsets only; the page's end was read in EN only.

**Amends.** R2-SESSION-1091.

**Builds on.** R2-SESSION-283, R2-SESSION-690, R2-SESSION-1091, R2-ENGINE-6002.

**Evidence.** [EXP-2415](../experiments/EXP-2415-last-unknowns-2/EXP-2415.md) question 3; `evidence/reads.tsv` 301 to 319; `evidence/twins.tsv`.

### R2-SESSION-1250

EN `allods2.exe`. The Load page `L2.02021` and the Save page `L2.02042` read each file in the same way: 8 bytes of head, the test of `Bsg&`, a jump to the offset in the second word, 256 bytes of label. Neither read is asked how much it got (`L2.26566` copies what there is). The two buffers are not cleared from one file to the next.

| The file ends | Row of a file that is not the first | Row of the first file |
|---|---|---|
| in the client's part | own label | own label |
| inside the label | the start of its own, then the rest of the file before | the start of its own, then what the stack held |
| before the label, in the packed part, or after 4 to 12 bytes | the label of the file before | what the stack held |
| at 0 bytes | the label of the file before | no row |
| save broken off before offset 4 was written | `Bsg&` and the first bytes of the file | the same |

- The row stands for the damaged file all the same: Ok, Delete and an overwriting save use its own name.
- No picture, mark or text tells the player that the file is damaged.
- Of the 25 different saves that the original wrote in its own play none is cut; `evidence/shortsave.tsv` holds the cases as run through a model of the reading.

**Confidence.** High for EN. RU: the Load page has an equal body; the Save page and the read of the runtime have none and were not read there.

**Amends.** R2-ENGINE-438, R2-SESSION-1091.

**Builds on.** R2-ENGINE-438, R2-SESSION-283, R2-SESSION-690.

**Evidence.** [EXP-2415](../experiments/EXP-2415-last-unknowns-2/EXP-2415.md) question 4; `evidence/reads.tsv` 401 to 404; `evidence/shortsave.tsv`.

### R2-SESSION-1251

EN `allods2.exe`. LOAD `L2.00826` calls the server's reader `L2.00289`, ignores its result, and joins as the player `Self` (`L2.01829`, `L2.00197`).

| The file ends | What happens |
|---|---|
| in the first 12 bytes | the reader returns 1; "Outdated save file." or "Invalid save file." goes to the server-only log; no player exists, as below |
| in the packed part | the missing bytes are what the memory held; they are unpacked without a bound (`L2.02973`, `L2.16754`, `L2.22735`) and read as records. An exception of the reader is caught (`L2.24465`); the world is made in part |
| so that no player was read | the join takes the head of an empty list (`L2.26567`), and `L2.11934` reads address 0x18: a memory fault, so the program ends (Medium) |
| in the label or before the client's mark | the world stands and the join passes; the reader of the client's part finds no mark and raises "bad signature" (`L2.06955`); no handler for it stands in the LOAD routines read, so the program ends (Medium, as R2-ENGINE-7039) |
| after the client's mark | nothing tests it; the values that are missing are what the memory held, and the mission or the town opens |

- **The way back to the main menu** exists only for a join that is refused (`L2.26568`), with a line of main.txt for the reason of the refusal. A damaged file does not take it.
- **The file wrapper** gives what is left and raises nothing at the end of a file (`R2.0111`, `L2.05470`).

**Confidence.** High for the missing tests and the order. Medium for both ends of the program, which were read and not run, and for a file cut in the packed part, whose outcome hangs on the bytes in memory. The callers above LOAD were not searched for a handler. RU: the reader `L2.00289`, the unpacking and the test of the client's mark have equal bodies, LOAD and `L2.01829` differ in field offsets only; the join `L2.00197` was not read there.

**Unknown.** How far a file cut in the packed part gets, since that hangs on what the memory held before. Run: EN original in a copy of the install, a save cut in the middle of its packed part, loaded from the main menu.

**Amends.** R2-ENGINE-439, R2-SESSION-1091.

**Builds on.** R2-ENGINE-439, R2-ENGINE-6002, R2-ENGINE-6378, R2-ENGINE-7039, R2-SESSION-1091.

**Evidence.** [EXP-2415](../experiments/EXP-2415-last-unknowns-2/EXP-2415.md) question 4; `evidence/reads.tsv` 405 to 422; `evidence/twins.tsv`.

## The second game in play: what the launches of EXP-2411 showed (EXP-2411)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1223 | ROM2 EN: a campaign save of a map with dword 0x84 above 1 holds a second 256-byte label; the list shows "Server Multiplayer save file." The load reads past it and throws; both loads tried ended the program (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-2411](../experiments/EXP-2411-rom2-runs-4/EXP-2411.md), [EXP-2417](../experiments/EXP-2417-rom2-runs-6/EXP-2417.md) |

### R2-SESSION-1223

The server writes a label of its own into a save when its word +0x74 is set (R2-SESSION-283). At a campaign start that word is set when the map's dword 0x84 is above 1 (R2-ENGINE-2651), the same condition that gives a map its Outposts. The client then adds its own label behind it.

1. **The file.** Two saves of one changed mission 10 (dword 0x84 = 2 instead of 1): the entry save and one made by hand. In both the REG magic stands 512 bytes after the blob end. In an ordinary save it is 256 bytes (R2-SESSION-900).
2. **The list.** The load page reads the first 256 bytes at the blob end, so both rows show the server's text and not the name the player gave.
3. **The load.** The client's reader `L2.01830` goes to the blob end plus 0x100 and hands the place to the REG reader `L2.26595` -> `L2.06955`. That compares the dword there with 0x31415926 and, if it differs, makes the text "bad signature" and throws (`L2.11401`, to `L2.05734`).
4. **In play.** Launch B8: LOAD of the hand-made file from the game's menu. Launch B8b: an ordinary save loaded, then LOAD of the entry save. Both times the Outposts were built, the exception e06d7363 came and the program ended with code 0xe06d7363. In B8b the throw's return address was `L2.26596`, the one behind item 3.

No shipped campaign map is affected: all have dword 0x84 = 1 (R2-ASSET-122). A campaign map made with a higher number plays, but no save of it can be used, the automatic one included.

**Confidence.** High for the reader, its test and the two files. Medium for the end of the program: two loads, one of each file, on one map. That no handler catches the exception is seen, not read.

**Unknown.** Whether the RU program does the same. Its save writer has the same two labels (R2-SESSION-283); its reader was not read here.

**Builds on.** R2-SESSION-283, R2-ENGINE-2651, R2-SESSION-900, R2-ASSET-122, R2-ENGINE-6001.

**Amended.** [EXP-2417](../experiments/EXP-2417-rom2-runs-6/EXP-2417.md) question 1 turned the finding round: with the word +0x74 of the session written to 0 for the time of the SAVE, the same kind of map made a file with one label. The list showed the name given to it, and it loaded and played on. So such a save loads without the second label (**Medium**: one file).

**Evidence.** [EXP-2411](../experiments/EXP-2411-rom2-runs-4/EXP-2411.md) question 5; `evidence/runs/b8-files.tsv`, `evidence/runs/b8-end.tsv`.

## EXP-2395: messages between unlike programs, before and after their time (R2-SESSION-1075..1079)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1075 | ROM2: an EN and an RU program look for the same network games and no version test was found in the join (Medium). 96 of 106 message kinds have one length; the ten with a text do not, and the join holds one: the map's name. | High / Medium | ● active (amended, branch candidate) | [EXP-2395](../experiments/EXP-2395-unread-2q/EXP-2395.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-1076 | ROM2 (EN; class equal in RU): the first 0x9c about clothes that a program which has sent none receives is read 22 bytes short: that person gets no clothes, the rest is taken as messages. The next ones are whole (Medium: play). | High / Medium | ● active (amended, branch candidate) | [EXP-2395](../experiments/EXP-2395-unread-2q/EXP-2395.md) |
| R2-SESSION-1077 | ROM2 EN: the number that a message object is made with goes out in one case found, the talk (0x91, six sends). The other senders store the number. Records for the map's name and text 0xbf are never freed (1,039 bytes each). | High / Medium | ● active (branch candidate) | [EXP-2395](../experiments/EXP-2395-unread-2q/EXP-2395.md) |
| R2-SESSION-1078 | ROM2 EN: a leave that still waits at the program's end does no harm. The ended message object keeps a full table of the base class, so one byte 0x97 goes into packets that nobody sends, and the log gets the line about the player. | High / Medium | ● active (amended, branch candidate) | [EXP-2395](../experiments/EXP-2395-unread-2q/EXP-2395.md), [EXP-2401](../experiments/EXP-2401-families-2a/) |
| R2-SESSION-1079 | ROM2 (EN = RU): the host's own player gets messages in the same packets as others, handed over in memory, not packed or sent by transport. With the other end gone the packet is dropped, unreported (Medium). | High / Medium | ● active (branch candidate) | [EXP-2395](../experiments/EXP-2395-unread-2q/EXP-2395.md) |

### R2-SESSION-1075

EN and RU `allods2.exe` and the RU server `a2server.exe`.

- **One mark.** The 16-byte game identifier is the same in all three: EN `L2.25743`, RU `L2.25744`, RU server `L2.25745`. EN `L2.25746` lays it into the network object `L2.08702` and `L2.25747` ends that object. EN searches for games by it (`L2.21835`) and makes a game with it. So a search shows the games of the other language (Medium: the RU search routine was not read).
- **No version test found.** The join arm `L2.24268` compares neither a version nor a language, and the join message 0x02 has 45 bytes in all three. Only the parts of the join named here were read (Medium).
- **Lengths.** The EN decoder serves 106 numbers. For 96 of them RU has the same length, writer and reader. The length routines stand at `L2.25748`, `L2.25749`, `L2.25750`, `L2.25751`, `L2.25752`, `L2.25753`, `L2.25754`, `L2.25755`, `L2.25756`, `L2.25757`, `L2.25758`, `L2.25759`, `L2.25760`, `L2.25761`, `L2.25762`, `L2.25763`, `L2.25764` and `L2.25765`; four writers of blocks at `L2.25766`, `L2.25767`, `L2.25768` and `L2.25769`.
- **RU serves 30 more** that EN does not (136 in all, R2-SESSION-981). EN takes such a number as one byte and reads its body as the next numbers. Whether one is sent to an EN program was not read.
- **The ten with a text** are 0x06, 0x07, 0x08, 0x0f, 0x49, 0x91, 0x93, 0x96, 0xae and 0xbf. EN writes a length byte at +0xe and the text from +0xf, n + 7 bytes (`L2.25770`). RU writes a length word at +0xe and the text from +0x10, n + 8 bytes (`L2.25771`).
- **EN reads an RU text:** the high byte of the length, 0, is taken as the text. The text is empty and one byte 0 stays, which counts as an unserved message of one byte.
- **RU reads an EN text:** the first letter becomes the high byte of the length. More is asked for than there is, and the reader (`L2.16378`, RU `L2.09398`) then takes all waiting packets away and gives 0. The text and the messages behind it are lost.
- **In the join.** The first such message is 0x06, the map's name (`L2.02723`). The client looks for a map of that name and ends the join with "no map file" when it has none (`L2.03145`).

**Confidence.** High for the identifier, the lengths, the two forms of a text and what each reader makes of the other's. Medium that the two meet in the search, that nothing tests the version, and that the join ends at the map's name.

**Unknown.** The picture at the join. Run: an EN host and an RU client, both unchanged originals over TCP/IP, any map both have; note whether the game stands in the list and the text shown after the join; then change places.

**Amends.** R2-SESSION-981 (its Unknown), R2-ENGINE-6121 (the RU form of a text).

**Builds on.** R2-SESSION-981, R2-ENGINE-6121, R2-ENGINE-5991, R2-SESSION-1037.

**Amended.** EN and RU should fail to enter a common named map in either host order given normal message 06 delivery and different length fields (R2-SESSION-1075). [Static case 28](../experiments/EXP-2407-runs-2c/EXP-2407.md#q28) (Medium).

**Evidence.** [EXP-2395](../experiments/EXP-2395-unread-2q/EXP-2395.md) question 1; `evidence/lengths.tsv`, `evidence/reads.tsv` 101 to 125, `evidence/twins.tsv`.

### R2-SESSION-1076

EN `allods2.exe`.

- **The marks.** `evidence/callargs.tsv` lists 69 calls of the sender `L2.02683` and of `L2.01056`, which leads to it. 66 give the constant 0xffb, eleven marks. Three pass a value on (`L2.25772`, `L2.16109`, `L2.25773`).
- **The length** is 5 + 2 for each mark (`L2.24276`): 27 bytes for 0xffb. The reader (`L2.20269`) asks for the length before it has read the marks. So it uses the marks its record holds from before.
- **Before the first one** the record `L2.24275` holds 0. It lies in memory that the program file leaves empty, and its maker `L2.25774` writes the message number only. So 5 bytes are read: number, unit, marks. The 11 words of clothes, 22 bytes, stay and are taken as further messages.
- **Only in a program that has sent no 0x9c** since its start. One that was a host before and has sent one holds 0xffb already and reads the first one whole.
- **The first person** gets the marks without any thing. From then on the record holds 0xffb and each such message is read whole.
- **Not touched:** the host's own client. It shares the record with the sender, who has just filled it.
- **When it is sent:** for a unit of class below 0x21 or from 0x40 on, to a player who does not own it and has not been told of it yet.
- **The object.** `L2.25775`, `L2.25776` and `L2.25777` make it at the start and enter its end; `L2.25778` is that end. `L2.25779` copies it, `L2.24261` and `L2.25780` delete it, `L2.25781` sets the base table.

**Confidence.** High for the marks, the lengths and the empty record. Medium for the effect in play: which messages the 22 bytes make depends on the clothes, and no run was made.

**Unknown.** What is seen. Run: two EN originals over TCP/IP; the joined player's first sight of another player's hired person; compare his picture on both screens, then that of the second such person.

**Amends.** R2-SESSION-1036 and R2-SESSION-1018 (whether 0x9c is sent and what is left on the line).

**Builds on.** R2-SESSION-1036, R2-SESSION-1018, R2-SESSION-939.

**Evidence.** [EXP-2395](../experiments/EXP-2395-unread-2q/EXP-2395.md) question 2; `evidence/callargs.tsv`, `evidence/reads.tsv` 201 to 207, `evidence/twins.tsv`.

**Amended.** EN a program that has sent no 0x9c misses the clothes of the first one it receives. A later change of an already known non-hero is not sent by 0x9c. A player's hero (class 0x21 to 0x3f) gets 0x76 at each change instead; whether his clothes show at first sight was not traced. High / Medium for this extension. [EXP-2409 Q32](../experiments/EXP-2409-runs-2e/EXP-2409.md#q32) gives the conditions and remaining limits.

### R2-SESSION-1077

EN `allods2.exe`. `evidence/makers.tsv` lists the makers with the numbers they set, `evidence/senders.tsv` each direct call that sends.

- **Makers.** The base maker `L2.12268` writes number 0. Six kinds write another: 0x86 (`L2.25782`), 0x82 (`L2.25783`), 0x87 (`L2.25784`), 0x76 (`L2.12267`), 0x91 (`L2.24359`, `L2.12462`) and 0x6b (`L2.25785`). The maker of 0x9c leaves 0.
- **Once.** The maker of an object that lives as long as the program is called by its start routine only.
- **The 113 calls.** The send routine `L2.00871` has 104 direct calls. Its sisters take a record and hand it on: `L2.12319` 6 calls, `L2.04775` 1, `L2.05711` 2.

| Calls | Where the number +9 comes from |
|---:|---|
| 97 | the holding routine stores number and addressee before the call |
| 6 | the talk's arm in `L2.00171` (`L2.25786`, `L2.25787`, `L2.25788`, `L2.25789`, `L2.25790`, `L2.25791`): the maker `L2.24359`, called at `L2.25792`, set 0x91 and the arm stores the addressee only |
| 1 | `L2.25793` sends the record on that it has just received |
| 1 | `L2.25794` in `L2.01056`: a routine for the marks sets it (`L2.05804`, `L2.02684`, `L2.04301`) |
| 8 | inside the three sisters: the record of their caller, and all nine callers store both |

- So the made number goes out for the talk, and it is the right one there. A made 0 was not found to go out.
- **Two records made at each sending.** `L2.02723` (0x06) and `L2.21857` (0xbf) ask for 0x40f bytes, fill them, send them and do not free them. The host loses 1,039 bytes each time.
- **Not sent at all:** `L2.08385`, `R2.0075` and `L2.07266` use such objects as plain stores. `L2.08323` and `L2.08376` make one of kind 0x76 on the stack.

**Confidence.** High for the makers, the six sends of the talk and the two unfreed records. Medium for the 97: `senders.py` walks in address order, so a store under a condition counts as made. Medium that no other way leads to the line: a call through a computed address is not seen. RU was compared by body only (`evidence/twins.tsv`).

**Unknown.** Nothing for the question.

**Builds on.** R2-SESSION-1036, R2-SESSION-981.

**Evidence.** [EXP-2395](../experiments/EXP-2395-unread-2q/EXP-2395.md) question 3; `evidence/makers.tsv`, `evidence/senders.tsv`, `evidence/reads.tsv` 301 to 310.

### R2-SESSION-1078

EN `allods2.exe`.

- **What is left of an ended message object.** Its end sets the base table `L2.16383` (`L2.25795`). That table has all five slots: delete `L2.24354`, copy `L2.24246`, write `L2.02901`, read `L2.20269`, length `L2.25748`, which gives 1. The object held no memory of its own.
- **The late leave** `L2.12320` does something only while the world stands, the player is found, his mark +0xa50 is 0 and `L2.01839` is 0. It then calls the sender for 0x97 and writes "Player X disconnected." to the log.
- **The send.** `L2.00871` calls the write slot of the ended object `L2.08388`. The base writer puts the number alone, one byte, without the 8 bytes that belong to it. It goes into the packet of a connection that has ended too and is not sent (R2-ENGINE-6379).
- So there is no jump through an empty slot and no access to memory that was given back on this way.

**Confidence.** High for the base table and the bodies. Medium that a leave can wait at a normal end: R2-ENGINE-6379 leaves this open and it was not settled here. RU: `L2.12320` and `L2.00871` have no equal RU body and were not read there.

**Unknown.** Whether a leave can wait then. No run is worth it: the player sees nothing either way.

**Amends.** R2-ENGINE-6379 (what the late leave meets).

**Builds on.** R2-ENGINE-6379.

**Evidence.** [EXP-2395](../experiments/EXP-2395-unread-2q/EXP-2395.md) question 4; `evidence/reads.tsv` 401, 402; `evidence/twins.tsv`.

**Amended.** [EXP-2401](../experiments/EXP-2401-families-2a/) adds the EN operations below (High for the listed paths). Plain ends call L2.25795, which stores the base table. Each Delete row calls the indicated end first, tests bit 0, conditionally calls L2.07040 and returns the original receiver. The dword sites identify the respective table slots.

| EN entry | Role | EN reference site |
|---|---|---|
| L2.25814 | Restore L2.26158 before base end | call L2.26159 |
| L2.25815 | Restore L2.12459 before base end | call L2.26160 |
| L2.25813 | Base end for L2.05708 | call L2.26161 |
| L2.26162 | Base end for L2.01877 | call L2.26163 |
| L2.26164 | Base end for L2.12203 | call L2.26165 |
| L2.26166 | Base end for L2.08388 | call L2.26167 |
| L2.26168 | Base end for L2.07223 | call L2.26169 |
| L2.26170 | Base end for L2.19645 | call L2.26171 |
| L2.26172 | Base end for L2.07224 | call L2.26173 |
| L2.26174 | Base end for L2.22417 | call L2.26175 |
| L2.26176 | Base end for L2.26177 | call L2.26178 |
| L2.26179 | Base end for L2.16027 | call L2.26180 |
| L2.26181 | Base end for L2.26182 | call L2.26183 |
| L2.26184 | Base end for L2.25810 | call L2.26185 |
| L2.26186 | Base end for L2.26187 | call L2.26188 |
| L2.26189 | Base end for L2.25811 | call L2.26190 |
| L2.26191 | Base end for L2.26192 | call L2.26193 |
| L2.26194 | Base end for L2.26195 | call L2.26196 |
| L2.26197 | Base end for L2.24273 | call L2.26198 |
| L2.25816 | Delete via L2.15793 | dword L2.15797 |
| L2.26199 | Delete via L2.26164 | dword L2.26200 |
| L2.26201 | Delete via L2.26166 | dword L2.09471 |
| L2.26202 | Delete via L2.26168 | dword L2.26203 |
| L2.26204 | Delete via L2.25814 | dword L2.26158 |
| L2.26205 | Delete via L2.26174 | dword L2.26206 |
| L2.26207 | Delete via L2.26179 | dword L2.26208 |
| L2.26209 | Delete via L2.26181 | dword L2.26210 |
| L2.26211 | Delete via L2.26184 | dword L2.26212 |
| L2.26213 | Delete via L2.26197 | dword L2.26214 |
| L2.26215 | Delete via L2.26172 | dword L2.26216 |
| L2.26217 | Delete via L2.26170 | dword L2.26218 |
| L2.26219 | Delete via L2.26189 | dword L2.26220 |
| L2.26221 | Delete via L2.26191 | dword L2.26222 |

### R2-SESSION-1079

EN `allods2.exe`; the RU bodies are equal but for `L2.24379`.

- **The pair.** `L2.20866` gives each of the two connection objects of the program, the server's and the client's, a connection with number -1 at +0x18b4, marked local (+0x29c = 1) and not packed (+0x298 = 0). An older one is removed first. `L2.01829` does this for both at the start of a game.
- **Into packets.** The local connection fills the same records of 142 bytes as any other (`L2.07021`). `L2.25796` turns to the other of the two records and `L2.25797` stores the two owners.
- **Over.** For a local connection `L2.25798` gives the partner's +0x18b4. The full record itself goes into that one's list of received records (`L2.12672`), under its lock. The transport is not called, nothing is numbered or acknowledged.
- **The other end lacks.** With no partner the record goes back to the supply (`L2.12839`) and the routine returns 0. The messages in it are lost; nothing is kept for later and no line is written there.
- **Removal.** `L2.08898` for the local connection puts it into the list of the ended ones and sets +0x18b4 to 0. From then on the case above holds. For any other connection it asks the transport instead.
- **Small parts.** `L2.25799` and `L2.25800` make the client's object at the start of the program. `L2.25801` sets the length of a record, `L2.25802` reads its count of message ends.

**Confidence.** High for the bodies named. Medium that no caller of `L2.07021` reports the 0: its two callers were not read for it.

**Unknown.** Nothing for the question.

**Builds on.** R2-SESSION-924, R2-SESSION-1037, R2-SESSION-922.

**Evidence.** [EXP-2395](../experiments/EXP-2395-unread-2q/EXP-2395.md) question 12; `evidence/reads.tsv` 1201 to 1204; `evidence/twins.tsv`.

## Second-game unread routines: the end of the packed part of a character file (EXP-2399)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1107 | ROM2 EN `.a2c` packed part: the reader stops at the length of the part, not at the size the part states. More bytes than stated run past the memory asked for; with fewer, the rest is what the memory held (both: Medium for the effect). | High / Medium | ● active (branch candidate) | [EXP-2399](../experiments/EXP-2399-unread-2u/EXP-2399.md) |

### R2-SESSION-1107

EN `allods2.exe`. The packed part has tag `0x55555555` and holds the counts of kills, 2560 bytes.

- **Form.** The first dword states the size when unpacked. Pieces follow. A first byte with bit 7 set is a run: the next byte is repeated n times, n the low 7 bits (`L2.25803`). Any other first byte n is followed by n bytes that are copied (`L2.25804`).
- **End.** `L2.07232` asks for as much memory as is stated and unpacks while the bytes used, 4 for the size included, are fewer than the length of the part. It never compares the bytes given with the size stated.
- **A last piece that is too long** is done whole: it reads past the part and writes all of its bytes.
- **More bytes than stated** are written past the memory asked for.
- **Fewer bytes:** the rest of the memory is as it came.
- **After it** the reader `L2.08376` copies as many bytes as are stated into its own room at `L2.08755`, again without a test (R2-SESSION-512). So the number stated decides what the game takes, the length of the part decides how much is unpacked.
- **The shipped files.** The two character files, the same in both installs, state 2560, give 2560, and their last piece ends exactly at the end of the part (`evidence/packed.tsv`).

**Confidence.** High for the form and the two missing tests: three bodies read whole, equal in RU under the address mask. Medium for the effect of a wrong file: which memory lies behind was not read, and the sum over the part must fit for the reader to come this far.

**Unknown.** What the game does with such a file. Run: a copy of a character file whose packed part states 2560 and gives 2600 bytes, with its sum made anew; choose the character.

**Builds on.** R2-SESSION-022, R2-SESSION-512, R2-ENGINE-1271.

**Evidence.** [EXP-2399](../experiments/EXP-2399-unread-2u/EXP-2399.md) question 14; `evidence/reads.tsv` rows 14001 and on; `evidence/pairs.tsv` ([comparison limits](../experiments/EXP-2399-unread-2u/EXP-2399.md#method)); `evidence/named-refs.tsv`; `evidence/packed.tsv`.

## Second-game saves that cannot be written, a name used twice (EXP-2397)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1091 | ROM2 EN campaign SAVE: the slot's file is cut to nothing before any write, so a write that fails for lack of space loses the old save and leaves a broken part. A file not opened stays. An empty box (Medium), then the game goes on. | High / Medium | ● active (amended, branch candidate) | [EXP-2397](../experiments/EXP-2397-unread-2s/EXP-2397.md), [EXP-2407](../experiments/EXP-2407-runs-2c/), [EXP-2415](../experiments/EXP-2415-last-unknowns-2/EXP-2415.md) |
| R2-SESSION-1092 | ROM2 EN network game: a join under a name in use, a computer player's too, is refused; the same character (Medium: two identity words) whose connection is gone takes his old place. So joins give no name twice. | High / Medium | ● active (branch candidate) | [EXP-2397](../experiments/EXP-2397-unread-2s/EXP-2397.md) |

### R2-SESSION-1091

EN `allods2.exe`. A campaign save runs the driver `L2.00860`, which calls the server's save `L2.00861` and then opens the file again to add its own part (R2-SESSION-283).

- **Order in the server's part.** The whole document is made and packed in memory. The file is opened with flags 0x1001, so an existing file has length 0 from here on (R2-SESSION-690). Only then the head, the size and the packed data are written; last, the end position goes to offset 4.
- **The file cannot be opened** (write protected, folder missing). `L2.00861` returns 1 and tells nobody. The old file is not touched. The driver takes no notice of that result (call at `L2.14116`) nor of the result of its own opening (`L2.00862`). Its first move in the file that is not open raises a file exception (`L2.03884`).
- **No room for the new data.** The write routine `L2.03885` raises a file exception when Windows reports an error, and with cause 0xd when fewer bytes than asked were written. The file is closed on the way out. What was written stays; offset 4 still holds 0 when the server's part was cut. The cut frees the old file's space first, so a disk that was full before the save can still take it: the write fails only when the new data does not fit into the free space and the freed one together.
- **Who catches.** No clause for a file exception stands in `L2.00861`, in `L2.00860` or in the page's end `L2.00787`. The library's window routine `L2.25805` catches it and hands it to the application's slot +0x74, `L2.25672`, which calls the exception's own report `L2.25673`: a message box.
- **The text of the box** comes from string resource 0xf1a0 + cause. The program file has no string resource at all (resource types 3, 4, 5 and 14 only, in EN and RU), so the box has no text (Medium: inferred).
- **After the box** the message loop goes on. The save page has left the screen before the save began. The rest of the page's end is skipped: its object is not freed, and the clock restart and the repaint that stand there do not run.
- **Both ways in** use this driver: Ok on the save page and the program's own save under game9998 or game9999 (message 0x442). The second caller of `L2.00861`, `L2.14117` (R2-SESSION-690), was not read.

**Confidence.** High for the order, the two ignored results, the exceptions and the missing clauses. Medium for what the player sees: nothing was run. High that the game goes on (R2-SESSION-1249). RU: `L2.00861`, `L2.03885` and `L2.03883` have equal bodies; the driver and the page's end have none and were not read.

**Amends.** R2-SESSION-690: what happens when the opening or a write fails.

**Builds on.** R2-SESSION-283, R2-SESSION-690, R2-ENGINE-271, R2-ENGINE-440, R2-ENGINE-6002.

**Amended.** EN a partial slot can appear if its signature survives. Another intact slot remains independently loadable if page construction succeeds. [Static case 37](../experiments/EXP-2407-runs-2c/EXP-2407.md#q37) (Medium / Unknown).

**Evidence.** [EXP-2397](../experiments/EXP-2397-unread-2s/EXP-2397.md) question 1; `evidence/reads.tsv` 101 to 120; `evidence/catches.tsv`; `evidence/twins.tsv`.

**Amended.** [EXP-2415](../experiments/EXP-2415-last-unknowns-2/EXP-2415.md) questions 3 and 4 (High / Medium, EN): the game goes on after the box, since the page and the hold on the game are gone before the save begins; every step and its test stand in R2-SESSION-1249. The broken file is listed (R2-SESSION-1250), and LOAD of it ends the program (Medium: read, not run) or opens it in part (R2-SESSION-1251). The second caller `L2.14117` ignores the result too. This closes the Unknown.

### R2-SESSION-1092

EN `allods2.exe`, the server's join `L2.00197`. The list of players is walked before a player is made.

| Name equal to a listed player's | Identity words +0x10 and +0x14 | Old connection (`L2.08897`) | Result in a network game |
|---|---|---|---|
| no | any | any | a new player, notice 3 |
| yes | equal | gone | the old Player object is used again, "returns to game", notice 4 |
| yes | equal | still there | refused, code 3, "This name already used. Try different." |
| yes | other | any | refused, code 3 |

- **Equality** is that of all characters, so capitals matter. A name is not shortened for this test. The list of banned names is compared with the part before a vertical bar only.
- **Computer players** stand in the same list, so their names are taken too.
- **Taking the old place.** Player +0xa50, the time of his removal, is set to 0. The removal pass passes over a player with 0 there (`L2.06937`), so his units, quests and number stay his. After the removal he is a new player.
- **A second refusal** (code 12) compares logins, not names (R2-ENGINE-5994).
- **Session +0x74 = 0:** an equal name always takes the listed player; in a campaign that is the one player.
- **Commands by name** (kick at `L2.15463`, the typed commands at `L2.15464`, `L2.15465`, `L2.15466`) take the first player with exactly that name (`L2.01001`, R2-ENGINE-4044). The join lets no second one in; whether a map's own players can repeat a listed name was not read.

**Confidence.** High for the walk, the four cases and the codes. Medium that the two words identify the character: they are the join message's first two and were not followed to their maker. RU: `L2.00195`, `L2.01001` and `L2.08897` have equal bodies, `L2.00197` has none and was not read.

**Unknown.** None for the rule.

**Builds on.** R2-ENGINE-2072, R2-ENGINE-4044, R2-ENGINE-5994, R2-ENGINE-6263, R2-SESSION-776.

**Evidence.** [EXP-2397](../experiments/EXP-2397-unread-2s/EXP-2397.md) question 8; `evidence/reads.tsv` 801 to 803; `evidence/twins.tsv`.

## Second-game unread routines, addresses L2.13138 to L2.11306: the first message of a run (EXP-2400)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1115 | ROM2 EN: a field that a sender leaves unset is 0 in the first message of its class in a run, sent or received; only later ones carry old bytes. Ends and copies of message objects do nothing in play (Medium: copies). | High / Medium | ● active (branch candidate) | [EXP-2400](../experiments/EXP-2400-unread-2v/EXP-2400.md) |

### R2-SESSION-1115

EN `allods2.exe`. This is about the 22 message objects that live as long as the program.

- **Where they lie.** All 22 stand between `L2.16027` and `L2.22417`, past the last stored byte of the data section (`L2.25806`). The system gives that memory filled with 0.
- **Who makes them.** The start table at `L2.25807` holds one routine per object, `L2.25808` to `L2.25809`. Each calls the maker and enters the object's end for the program's exit (`L2.08594`).
- **What a maker sets.** The base maker `L2.12268` sets byte +4, word +5, word +7 and the number +9 to 0. The makers set besides only the class table and, in seven classes, the values of the next table. None touches a field from +0xa on, but for one.

| Object | Maker | Start value other than 0 |
|---|---|---|
| `L2.00869` | `L2.24359` | number 0x91 |
| `L2.22417` | `L2.25785` | number 0x6b |
| `L2.16027` | `L2.25782` | number 0x86 |
| `L2.25810` | `L2.25784` | number 0x87 |
| `L2.08462` | `L2.12267` | number 0x76 |
| `L2.25811` | `L2.25783` | number 0x82 |
| `L2.01877` | `L2.25812` | word +0x12 = 1 |

- **So** the fields that R2-SESSION-1011 lists as left unset are 0 until a message of that class has gone out or come in. A message that comes in is read into the same object (R2-SESSION-1036), so "first" counts both ways.
- **Ends.** The 18 bodies equal to `L2.25813`, and `L2.25814` and `L2.25815`, put the table of the base class in and leave the fields. The 16 deleting forms equal to `L2.25816` run the end and free the memory only when bit 0 of their argument is set. The program-long objects are ended by the entered routines, which free nothing.
- **Copies.** `L2.25817`, `L2.25818` and six equal bodies, `L2.25819`, `L2.25820`, `L2.25821` and `L2.25822` make an object from another. They run only from the copy slots, and no caller of those was found (R2-SESSION-1043).

**Confidence.** High for the addresses, the makers and the ends. Medium that no copy is made: it rests on R2-SESSION-1043. RU: the makers, ends and copies have equal masked bodies except `L2.24359` (2 instructions differ) and `L2.25819` (5); the place of the RU objects was not looked up.

**Unknown.** None by reading.

**Amends.** R2-SESSION-1011: what stands in an unset field before any earlier message.

**Builds on.** R2-SESSION-939, R2-SESSION-1011, R2-SESSION-1036, R2-SESSION-1043.

**Evidence.** [EXP-2400](../experiments/EXP-2400-unread-2v/EXP-2400.md) question 1; `evidence/reads.tsv` 101 to 107; `evidence/shapes.tsv`; `evidence/callers.tsv`; `evidence/twins.tsv`.

## Second-game unread routines: copies of messages, the delay of a client, a join before the login (EXP-2391)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1043 | ROM2 EN: no routine was found to ask a message for a copy of itself, so the 18 copy routines of its classes never run (Medium: 726 calls of the form register plus 4 searched, 711 of them ends of objects). | High / Medium | ● active (branch candidate) | [EXP-2391](../experiments/EXP-2391-unread-2m/EXP-2391.md) |
| R2-SESSION-1044 | ROM2 (EN = RU) measured delay of a DirectPlay client: every 128th answer sets it to the 65th smallest of those 128, held within 25 and 1000. Up to 63 late answers never become it; a late value needs 64 late of 128. | High | ● active (branch candidate) | [EXP-2391](../experiments/EXP-2391-unread-2m/EXP-2391.md) |
| R2-SESSION-1045 | ROM2 EN Winsock server: a join that comes before an accepted login is passed over without an answer or a log line. The connection keeps the login name at +0x2a0; games over DirectPlay hold -1 there and need no login. | High / Medium | ● active (branch candidate) | [EXP-2391](../experiments/EXP-2391-unread-2m/EXP-2391.md) |

### R2-SESSION-1043

EN `allods2.exe`. Slot +4 of a message class makes a copy and takes no argument. In most other classes slot +4 is the end of the object and takes one number, 1 or 0.

- **Search.** `evidence/slotcalls.tsv` lists every call through a register plus 4 in the program's code, 726 calls. 703 push the number 1 and 8 push 0: these are ends of objects. 15 are left.
- **The 15.** Two take no argument and stand in the end of a mission (`L2.06951`, `L2.04991`); their objects are the world's list at `L2.00325` and the list of units. One is the connection (`L2.24243`, R2-SESSION-939). One stands in the client (`L2.24244`) and pushes 3. Eleven lie above `L2.24245` in the library part.
- **So** a message for several players is not copied: the one object of its class is filled and written into each packet (R2-SESSION-939).
- **The copy routines without a use:** `L2.24246`, `L2.24247`, `L2.24248`, `L2.24249`, `L2.24250`, `L2.24251`, `L2.24252`, `L2.24253`, `L2.24254`, `L2.24255`, `L2.24256`, `L2.24257`, `L2.24258`, `L2.24259`, `L2.24260`, `L2.24261`, `L2.24262`, `L2.24263`.

**Confidence.** High for the list of calls of that form and for the two objects in the end of a mission. Medium for "never": a call through an address that was first put into a register is not in the list, and the eleven library calls were placed by their address only.

**Unknown.** RU was not searched.

**Amends.** R2-SESSION-939: its search for copies covered `L2.22737` to `L2.11777`; this one covers the whole program.

**Evidence.** [EXP-2391](../experiments/EXP-2391-unread-2m/EXP-2391.md) question 4; `evidence/slotcalls.tsv`; `evidence/reads.tsv` 401, 402.

### R2-SESSION-1044

EN `allods2.exe`. `L2.22486` stores the time of each answer in a ring of 128; at the 128th it sorts the ring and takes one value (R2-SESSION-924).

- **Order.** The sort `L2.24264` makes four passes of `L2.24265`, one for each byte from the lowest to the highest. It compares the values as unsigned numbers. A time below 0 counts as the largest, so a clock that ran backwards or over looks like a very late answer.
- **The value** is the one at place 64, counted from 0. So 64 of the 128 must be late before the value is a late one. With fewer than 64 late answers the value is still a timely one, but it moves up among them; with 63 it is the slowest timely answer. A fixed value of `#set latency` is used instead of the measured one (R2-SESSION-924).
- **Fresh ring.** The place of writing goes back to 0 at the sort. The next 128 answers overwrite all the old ones; no answer counts twice.
- **Between two sorts** the value stands still. It is only held within 25 and 1000 at each answer, compared without sign. So the first answer already gives 25, and a value above 1000, or below 0, becomes 1000.
- **In play.** A client who sends little keeps an old delay for long: 128 acknowledged packets are needed for each change.

**Confidence.** High: the three bodies were read whole and are equal in RU.

**Unknown.** How many packets a client gets acknowledged in a minute of play.

**Builds on.** R2-SESSION-924.

**Evidence.** [EXP-2391](../experiments/EXP-2391-unread-2m/EXP-2391.md) question 8; `evidence/reads.tsv` 801; `evidence/twins.tsv`.

### R2-SESSION-1045

EN `allods2.exe`. The field +0x2a0 of a connection's record is written by `L2.24266` and read by `L2.23938`.

| Value | Written | Meaning |
|---|---|---|
| 0 | at the entry into the list of clients (`L2.22734`) when the transport's kind is 4, Winsock | not logged in |
| -1 | the same place, every other kind | no login asked |
| address of a text | the arm of the login message, after the pair was found (`L2.24267`) | the login: the message's text up to byte 1 |

- **Join.** The arm `L2.24268` reads the field first. At 0 it goes to its end: no reply, no log line, no player. At any other value it calls the join `L2.00197`.
- **In the join** the value is compared with 0 and -1 before the logins of two players are compared (R2-ENGINE-5994).
- **Leave.** `L2.12320` frees the text when the value is neither 0 nor -1.
- **Client.** The map's information window (`L2.11842`) reads the field only for a kind 4 game and copies the text it names.
- **The field beside it**, +0x29c, is set to 1 by `L2.24269` for the program's own local connection (`L2.20866`) and read by `L2.01032` at three places, two of them in the reader of typed commands (`L2.24270`, `L2.24271`; the host's commands, R2-ENGINE-296).
- **`L2.24272`** writes the player number +0x10c when the record is made.

**Confidence.** High for the values, the writers and the join's test. Medium that no other writer exists: a scan of the displacement +0x2a0 finds the maker, the copy and the end of the record beside `L2.24266`. RU has no body equal to `L2.22734` or `L2.23938` and was not read.

**Unknown.** What the window shows for a player whose field is 0: a local game does not reach it.

**Builds on.** R2-ENGINE-5994, R2-SESSION-928, R2-ENGINE-296.

**Evidence.** [EXP-2391](../experiments/EXP-2391-unread-2m/EXP-2391.md) question 9; `evidence/reads.tsv` 901 to 912.

## Second-game messages longer than their record, lengths written and taken, packet records, the login file (EXP-2390)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1035 | ROM2 EN messages longer than their record: an order never leaves its room; a map part, a word list or an item list reaches other data 2, 2 and 1 bytes past the room. No sender with such a length was found (Medium). | High / Medium | ● active (branch candidate) | [EXP-2390](../experiments/EXP-2390-unread-2l/EXP-2390.md) |
| R2-SESSION-1036 | ROM2 (EN; RU in part) counted bodies: seven classes write and read alike; class 0x9c is read by the mask of the message before (effect Medium). Three copies take an unset length; no copy was found in play (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-2390](../experiments/EXP-2390-unread-2l/EXP-2390.md), [EXP-2401](../experiments/EXP-2401-families-2a/) |
| R2-SESSION-1037 | ROM2 (EN; RU in part) packet records: a connection starts with an empty supply, makes a record when it runs out and gives none back until the connection object ends with the program. A read takes only what a record holds. | High / Medium | ● active (branch candidate) | [EXP-2390](../experiments/EXP-2390-unread-2l/EXP-2390.md) |
| R2-SESSION-1038 | ROM2 EN `passbase.txt`: read at each server start and at a login when its time is later. An empty line after a whole last record makes an empty login and password; that a client can send one is Medium. | High / Medium | ● active (branch candidate) | [EXP-2390](../experiments/EXP-2390-unread-2l/EXP-2390.md) |

### R2-SESSION-1035

EN `allods2.exe`. The room is counted from the first data byte. "Next" is the next address above it that any instruction of the program names.

| Record | Data from | Room | Greatest length | What lies behind |
|---|---|---|---|---|
| order, `L2.03033` | +0x13 | 510 bytes and more | 255 words = 510 bytes | the next address lies 513 bytes on, so no count reaches it |
| map part, kind 0xc0, `L2.24273` | +0x36 | 65,536 | a dword | 65,538 on a guard flag of a fixed object; 65,546 on one of the eight title arrays of the rules; 65,578 on the static part of a character file; further on a text, a pack buffer and the word list's record (99,570) |
| word list, 0x45, 0xb9 and others, `L2.19645` | +0xe | 131,072 | a dword | 131,074 on a word of the character file reader `L2.08376`; then the line buffer of the text tables; 133,650 on another message record; 133,666 on the map of free object numbers |
| item list, kind 0x76, `L2.08462` | +0x13 | 32,768 | a word, 65,535 | 32,769 on a guard flag; 32,773 on a title array; 32,793 on the server's object list; 32,817 on the unit registry; 41,541 on the rule tables; 41,853 on the connection object; last the head of the order record |

- **How much is written.** The reader `L2.16378` hands over only bytes that wait in the connection's records and returns 0 when they run out. So an overrun needs that many bytes behind the message, and a length that is too large also swallows the messages after it.
- **Weight.** For the item list the live world lies within the reach of the word: the object list, the unit registry, the rules and the connection itself. For the map part and the word list the reach has no limit.
- **The character file's record** is R2-ENGINE-5612.

**Confidence.** High for the lengths, the addresses, the distances and the reader. High that an order cannot leave its room. Medium that nothing lies closer: an address made by a computation is not seen by the search. Medium that no sender of the game gives such a length (R2-SESSION-926). RU was not laid out.

**Unknown.** None by reading. What a player sees after an overrun needs a sender that does not exist in the game.

**Amends.** R2-SESSION-926: what follows the records in memory is laid out for the four kinds beside the character file.

**Builds on.** R2-SESSION-926, R2-ENGINE-5612, R2-SESSION-939.

**Evidence.** [EXP-2390](../experiments/EXP-2390-unread-2l/EXP-2390.md); reads 101 to 103; `evidence/behind.tsv`; `evidence/twins.tsv`.

### R2-SESSION-1036

EN `allods2.exe`. n is the count; the number of the message is included.

| Class | Written | Read |
|---|---|---|
| order | 2n + 10 | the same |
| map part | n + 45 | the same |
| character file | n + 5 | the same |
| word list | 2n + 5 | the same |
| item list | 10, and n + 2 more when word +0xd is not 0 | the same test on both sides |
| text | n + 7, n a byte | the same |
| unit message | 1 + the mask + the sum of the marked parts | the same |

- **Class 0x9c** (table `L2.24274`, record `L2.24275`) is the eighth class without a fixed length. Its length is 5 + 2 x the set bits of the word +0xc (`L2.24276`). The base writer sends the length of the new mask. The base reader `L2.20269` asks for the length before it has read the body, so it takes 4 + 2 x the set bits of the mask that the record held before. The two sides agree only when both numbers of bits are equal. The sender `L2.02683` uses the class when the player it is given is not the unit's owner. Its copy (`L2.24261`) takes the whole body.
- **A count of 0** sends the head and no data, and the receiver takes the head and no data. Nothing is left on the line.
- **A negative count** of a map part, a character file or a word list would be added to the length by the writer and skipped by the reader. No sender with one was found.
- **A text** of 256 bytes and more loses its length byte (R2-ENGINE-6121).
- **Copies, slot +4.** The item list and the text copy the whole body. The copies of the map part (`L2.24277`), the character file (`L2.24278`) and the word list (`L2.24279`) make a new object of the full size and copy as many bytes as the *new* object's length field says; the field is not set at that moment. The order has the base's copy, the number alone. The unit message's (`L2.24280`) copies nothing but the class.

**Confidence.** High for the counts of both sides and for the copies. Medium that no copy is made in play: R2-SESSION-939 found none. High for the three bodies of class 0x9c. Medium for its effect in play: of the masks that reach its sender only the constant 0xffb of its call of itself (`L2.24281`) was read, and whether that arm runs was not read. RU: the class of texts differs (six bodies, 1 to 8 instructions) and was not compared further; the others have equal masked bodies, class 0x9c with the base writer and reader among them; its sender was not compared.

**Unknown.** How the receiver interprets the trailing bytes of a particular first message.

**Amends.** R2-SESSION-939: beside the five classes that copy the number only, three classes with a counted body copy by a length that is not set.

**Builds on.** R2-SESSION-926, R2-SESSION-939, R2-ENGINE-6121.

**Amended.** R2-SESSION-1076: 0x9c is sent in a network game, with the marks 0xffb in 66 of 69 calls and a value passed on in three. The first one that a program receives, when it has sent none itself, leaves 22 bytes on the line; the next ones are read whole.

**Evidence.** [EXP-2390](../experiments/EXP-2390-unread-2l/EXP-2390.md); reads 201 to 239; `evidence/twins.tsv`.

**Amended.** [EXP-2401](../experiments/EXP-2401-families-2a/) adds the EN operations below (High for the listed paths). The text path reads +0xe after writing it from the source.

| EN entry | Role | EN reference site |
|---|---|---|
| L2.25819 | Table L2.26158, copy byte +9, word +5, dword +0xa, unsigned byte +0xe and that many bytes plus one from +0xf | call L2.26223 |
| L2.26224 | Install table L2.26216 after L2.12268 | call L2.26225 |
| L2.26226 | Install table L2.26218 after L2.12268 | call L2.26227 |

**Amended.** EN a program that has sent no 0x9c misses the clothes of the first one it receives. A later change of an already known non-hero is not sent by 0x9c. A player's hero (class 0x21 to 0x3f) gets 0x76 at each change instead; whether his clothes show at first sight was not traced. High / Medium for this extension. [EXP-2409 Q32](../experiments/EXP-2409-runs-2e/EXP-2409.md#q32) gives the conditions and remaining limits.

### R2-SESSION-1037

EN `allods2.exe`.

- **Record.** 0xa8 bytes with room for 142 bytes of data. A longer message is parted over records (`L2.09473`).
- **Start.** A connection record of 0x2a4 bytes (`L2.24282`) holds two records for sending and an empty list of received ones. The supply at +0x44 of the connection object is empty; nothing is made in advance.
- **Use.** `L2.12836` takes the first record of the supply and makes a new one only when the supply is empty. `L2.12839` puts a used one back. With +8 set and +0x18b0 = 0 the supply of the other connection object is used.
- **End.** `L2.24283` frees the supply. Its one caller is the end of the connection object (`L2.22549`), which runs from the exit routines of the program. So the supply keeps its greatest size for the whole run, over all network games.
- **More than is there.** `L2.24284` copies nothing and returns 0 when it is asked for more than the record still holds. The reader `L2.16378` first asks how much is there and goes on to the next record, so the refusal does not occur on this way.
- **No memory.** The makers test for a null, but the allocator raises an exception instead of handing one back (Medium), so no packet is dropped for want of memory; the program is stopped or the exception is caught higher up, which was not read.

**Confidence.** High for the sizes, the supply and its one release. Medium for the case without memory: the handler of the allocator was not read here. RU: three of the bodies differ in 1 to 10 instructions (`evidence/twins.tsv`) and were not read.

**Unknown.** What a player sees when no memory is left. Not worth a run.

**Builds on.** R2-SESSION-926, R2-SESSION-980.

**Evidence.** [EXP-2390](../experiments/EXP-2390-unread-2l/EXP-2390.md); reads 301 to 317; `evidence/twins.tsv`.

### R2-SESSION-1038

EN `allods2.exe`. One list, `L2.22551`, lives as long as the program.

| Event | Effect |
|---|---|
| server start (`L2.21850`) | the name is set, the time noted, the list emptied and filled; nothing of an earlier hosting stays |
| server start without the file | the name is emptied. The old list stays in memory, but the check asks the name first and refuses everybody |

**Shared with R2-SESSION-997.** The file is read again only when its time is later than at the last login; an older file is passed over; a login while it is missing shuts out all until the server starts again. Those rules are stated there. This card adds the server start, the records, the empty line and the length.

- **Records** (`L2.21851`). Four lines each: login, password, two lines dropped. Reading goes on while the place is before the end of the file. A line that is not there gives an empty text, without an error.
- **Too few lines.** A last record of one line is a login with an empty password; of two or three lines it is whole.
- **An empty line.** Inside the file it shifts all later records by one line. At the end, after a whole record of four lines, it makes one more record with an empty login and an empty password; a client that sends both empty then passes the check (Medium: the client's entry window was not read). After a record of one to three lines it is read as a line of that record.
- **Length.** Login and password are joined in a buffer of 1024 bytes on the stack with no test; more than 1022 characters run over it.
- An entry is compared as login, one byte 1, password. The first equal one counts, so a login may stand twice with two passwords.

**Confidence.** High for the reading at the start and the records. Medium that a client can send an empty login: its entry window was not read. RU has equal bodies for the start and the check, but no way to the check (R2-ENGINE-5994).

**Unknown.** Whether an empty login gets in. Run: EN original as Winsock server with a `passbase.txt` of one record and one empty line behind it; join with both fields empty; read whether the list of characters comes.

**Amends.** R2-ENGINE-5994: what a server start without the file and records of fewer than four lines give.

**Builds on.** R2-ENGINE-5994, R2-SESSION-997.

**Evidence.** [EXP-2390](../experiments/EXP-2390-unread-2l/EXP-2390.md); reads 1301 to 1308; `evidence/twins.tsv`.

## Second-game packets waiting for an answer, a second network game, numbers without a class (EXP-2383)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-979 | ROM2 EN, DirectPlay without guaranteed delivery: the game numbers packets, keeps each until its number returns, resends after a set wait or twice the mean delay, reorders early ones. Over 64 KB waiting or too old a packet drops the client. | High / Medium | ● active (amended, branch candidate) | [EXP-2383](../experiments/EXP-2383-unread-2e/EXP-2383.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-980 | ROM2 EN, second network game in a run: a host gets new client records and tables, a joiner only new packet numbers and delay. Connection numbers go on. A joiner's unanswered DirectPlay packets are not cleared and meet the new host (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-2383](../experiments/EXP-2383-unread-2e/EXP-2383.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-981 | ROM2 messages: each served number has one object, EN 106 numbers, RU 136, over 22 objects. EN: an unserved number is logged and taken as one byte; its body is not skipped, so its bytes are read as next numbers. | High / Medium | ● active (amended, branch candidate) | [EXP-2383](../experiments/EXP-2383-unread-2e/EXP-2383.md), [EXP-2401](../experiments/EXP-2401-families-2a/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-979

EN `allods2.exe`. The RU twins of the sender `L2.13446` and the receiver `L2.12655` differ and were not read. TCP/IP over DirectPlay is always in this mode (R2-ENGINE-5992). With guaranteed delivery the lists below stay empty, and Winsock does not use these routines.

- **What is kept.** A new packet gets the client's next number (+0x50, from 0) in the first dword of its head, the time of its first sending, and a place at the end of the client's list +0x18. The buffer itself is kept, not a copy.
- **The answer.** The receiver sends back the 8 bytes of the head alone, for every packet of a valid length (8 to 150 bytes), a repeated or early one too. The first side looks through its list for the same number, takes a sample of the delay, unlinks the packet (`L2.24285`) and gives the buffer back (`L2.12839`). A number not on the list is passed over without a word.
- **Sending again.** Each run of the sender goes through the whole list in order. A packet is sent again when the time since its last sending, less the time its bytes need, reaches the wait. The wait is the fixed delay +0x260 or twice the mean delay, and at least the waiting bytes x 1000 / 1024 in ms. So the time is reckoned at 1,024 bytes a second.
- **Giving up.** More than 0x10000 waiting bytes ("Out of bandwidth.") or a packet older than the limit +0x7f4 ("Cannot receive acknowledgement.") ends the client through `L2.13457`. There is no count of tries.
- **Order on arrival.** The receiver knows the number it expects (+0x54). That one goes on, and every early one that now fits follows. A smaller one is thrown away as a repeat. A greater one waits in the list +0x34, once. So a lost packet stops all later ones until it comes.
- **Buffers.** `L2.12836` takes the buffer given back last, or makes a new one of 0xa8 bytes; no limit stands there.
- **Routines of the lists and buffers:** `L2.24286`, `L2.24287`, `L2.24288`, `L2.24289`, `L2.24290`, `L2.24291`, `L2.24292`, `L2.24293`, `L2.24294`, `L2.24295`, `L2.24296`, `L2.24297`, `L2.24298`, `L2.24299`, `L2.24300`, `L2.24301`, `L2.24302`, `L2.24303`, `L2.24304`, `L2.24305`, `L2.24306`, `L2.24307`, `L2.24308`, `L2.24309`, `L2.24310`, `L2.24311`, `L2.24312`, `L2.24313`, `L2.24314`, `L2.24315`, `L2.24316`, `L2.24317`, `L2.24318`, `L2.24319`, `L2.24320`, `L2.24321`, `L2.24322`.

**Confidence.** High for both bodies, read whole. Medium for how often the sender runs without a new packet: three of its four callers were found but not read.

**Unknown.** The behaviour on a real line with losses. Run: that of R2-ENGINE-6122.

**Amends.** R2-ENGINE-6122: over DirectPlay without guaranteed delivery the game itself puts the packets in order and sends unanswered ones again, so the rest of a split message comes or the client is dropped (High, EN).

**Builds on.** R2-ENGINE-5992, R2-ENGINE-6122, R2-SESSION-924, R2-SESSION-925.

**Amended.** EN default DirectPlay TCP/IP gives up above 16000 ms packet age or above 65536 waiting bytes. A positive stamp between ticks takes 15..30 further ticks to remove the player if the clock advances. [Static case 40](../experiments/EXP-2407-runs-2c/EXP-2407.md#q40) (Medium / Unknown).

**Evidence.** [EXP-2383](../experiments/EXP-2383-unread-2e/EXP-2383.md) question 10; `evidence/reads.tsv` 1001 to 1007, 1115; `evidence/twins.tsv`.

### R2-SESSION-980

EN `allods2.exe`; the RU transport routines differ and were not read. The network object and the two connection objects are made once per run (`L2.24323`, `L2.24324`, `L2.24325`, ends registered by `L2.24326`, `L2.24327`, `L2.24328`, run by `L2.24329`, `L2.24330`), so what the table calls "stays" stays until the program ends.

| Value | At a new hosting `L2.13381` | At a new joining `L2.08713`, `L2.21843` |
|---|---|---|
| table of client records and its index | deleted (`L2.24331`, `L2.24332`) and made anew for the new number of players, every field 0 (`L2.24333`, `L2.24334`) | deleted, none made |
| count of clients | 0 | not touched |
| the one record of a joiner, at +4 | not touched | packet numbers +0x50 and +0x54 to 0, the delay ring empty, a new connection record; its lists of packets are not touched |
| number of the next connection, +0x59c | goes on: 0x3bef0000 at the program's start, 0x10000 more for each client | goes on; used as it stands |
| age limit +0x7f4 | raised to 16,000 ms for modem and TCP/IP if lower (R2-ENGINE-5992) | raised to 16,000 ms for modem and TCP/IP if lower, never lowered |
| start value of the delay, +0x4e8 | not touched in this body | set again: 1,000 modem, 500 TCP/IP, else the provider's |
| DirectPlay object and events | released by the close; made again by routines not read here | released by the close; the events are made in `L2.21843` |
| system object at +0x7dc, made in the constructor `L2.21285` | goes on | goes on |

- **The close** `L2.21286` leads to `L2.24335` for Winsock and `L2.13450` for DirectPlay and sets +4 and +0x4dc to 0. A hosting that starts with a connection open closes it first. For each client of a host `L2.13457` gives the packets of both lists back.
- **A joiner's close** takes the other arm of `L2.13450`: it hands the connection record over and releases the DirectPlay object. The packets of the lists +0x18 and +0x34 of his record stay there, and neither the close nor the joining was found to empty them.
- **What follows** (composition). After a new joining over DirectPlay without guaranteed delivery the sender finds the old packets first. Older than the age limit, they end the new connection with "Cannot receive acknowledgement."; younger, they go to the new host under their old numbers.
- **Other routines named by the question:** `L2.24336` (the end of a client record), `L2.24337` (close and open again), `L2.24338` and `L2.24339` (a row of a table taken out), `L2.24340`, `L2.24341` (read one field), `L2.24342`, `L2.24343` (deleting forms).

**Confidence.** High for the values set in the read bodies. Medium for the left packets: the bodies between close and joining (`L2.22702` among them) were not all read. Medium for what follows, for the same reason.

**Unknown.** Whether a second joining fails in play. Run: two EN copies over DirectPlay TCP/IP; the joiner's line is cut, he leaves, the line is mended, after 20 s he joins again in the same run; note the log line and whether the first try fails.

**Builds on.** R2-ENGINE-5992, R2-ENGINE-6379, R2-SESSION-925.

**Evidence.** [EXP-2383](../experiments/EXP-2383-unread-2e/EXP-2383.md) question 11; `evidence/reads.tsv` 1101 to 1116; `evidence/twins.tsv`.

**Amended.** [EXP-2408 Q12](../experiments/EXP-2408-runs-2d/EXP-2408.md#q12). EN DirectPlay TCP/IP, Medium for queue survival. With default limits a surviving unacknowledged packet already 20 seconds old fails the 16 second limit on retry. An empty queue has no such obstacle. First-attempt success is Unknown without packet and provider state.

### R2-SESSION-981

EN `allods2.exe`, decoder `L2.15719`; RU `L2.09399` for the table. `evidence/numbers.tsv` holds number, arm, object and mark for both.

- **Choice.** The number less 2 goes through a byte table and a table of arms. An arm names one program-long object, and that object reads the body. No number has two objects. One object may serve many numbers: `L2.08388` serves 26. Three arms share the object of the unit orders `L2.03033` (17 numbers) and mark it 1, 2 or 3 at +4.
- **No class.** For 150 numbers in EN, 0, 1 and 0xc2 to 0xff among them, the arm `L2.15798` hands "Drv: unknown cmd type!" to the log routine `L2.01042`. Then the object of the messages without a body `L2.08900` reads the message: nothing after the number is taken.
- **The rest of the packet.** Neither the arm nor its callers `L2.16336` and `L2.03122` throw the packet away or look for the end mark. The next byte is taken as a number. If the unknown message had a body, its bytes are read as messages, until the reading happens to fall in step again.
- **RU has 30 numbers more** and lacks none of EN: 0x10, 0x4e, 0x5a, 0x5b, 0x5c, 0xc2, 0xc3, 0xc8 to 0xd6, 0xd8 to 0xdf. An EN program that got one of these would take it so.
- **Objects.** Seven of the short routines that make an object at the program's start or register its end were read (`L2.24344`, `L2.24345`, `L2.24346`, `L2.24347`, `L2.24348`, `L2.24349`, `L2.24350`), with nine makers and deleting forms of the classes (`L2.24351`, `L2.24352`, `L2.24353`, `L2.24246`, `L2.24354`, `L2.24355`, `L2.24356`, `L2.24357`, `L2.24358`). None knows a number but the one it is given. EXP-2383 left the other 58 routines of question 12 unread.

**Confidence.** High for the tables, the EN arm and the one-byte reading. Medium for RU beyond its table: its arm was not read. Medium that the player sees nothing: the log shows a line only with application +0x5d8 equal to 3 (R2-ENGINE-3107).

**Unknown.** Actual connection and error display for both TCP/IP host orders.

**Builds on.** R2-ENGINE-3107, R2-ENGINE-6122, R2-SESSION-530, R2-SESSION-939.

**Amended.** R2-SESSION-1075: an EN and an RU program hold the same game identifier, and no version test was found in the parts of the join that were read. That they meet in one game is Medium; the ten messages with a text do not fit each other.

**Amended.** EN and RU should fail to enter a common named map in either host order given normal message 06 delivery and different length fields (R2-SESSION-1075). [Static case 28](../experiments/EXP-2407-runs-2c/EXP-2407.md#q28) (Medium).

**Evidence.** [EXP-2383](../experiments/EXP-2383-unread-2e/EXP-2383.md) question 12; `evidence/reads.tsv` 1201 to 1204; `evidence/numbers.tsv`; `evidence/twins.tsv`.

**Amended.** [EXP-2401](../experiments/EXP-2401-families-2a/) adds the EN operations below (High for the listed paths). Each Start calls Make then Register. Make calls Maker on Object. Register passes End to L2.08594. End calls Finalizer on that same Object. Of the 58 previously unread routines, this table covers 36. Other EN windows in EXP-2401 cover 15 more. It does not enumerate decoder cases.

| Start | Make | Register | End | Object | Maker | Finalizer |
|---|---|---|---|---|---|---|
| L2.25808 | L2.26228 | L2.24344 | L2.26229 | L2.08900 | L2.12268 | L2.25795 |
| L2.26230 | L2.24345 | L2.24346 | L2.26231 | L2.05708 | L2.26232 | L2.25813 |
| L2.26233 | L2.26234 | L2.26235 | L2.26236 | L2.03033 | L2.15790 | L2.15793 |
| L2.26237 | L2.24347 | L2.26238 | L2.26239 | L2.01877 | L2.25812 | L2.26162 |
| L2.26240 | L2.26241 | L2.26242 | L2.26243 | L2.12203 | L2.17508 | L2.26164 |
| L2.26244 | L2.26245 | L2.26246 | L2.26247 | L2.08388 | L2.09472 | L2.26166 |
| L2.24348 | L2.26248 | L2.26249 | L2.26250 | L2.07223 | L2.26251 | L2.26168 |
| L2.26252 | L2.26253 | L2.26254 | L2.26255 | L2.00869 | L2.24359 | L2.25814 |
| L2.26256 | L2.12271 | L2.26257 | L2.24349 | L2.08462 | L2.12267 | L2.25815 |
| L2.26258 | L2.26259 | L2.26260 | L2.26261 | L2.19645 | L2.26226 | L2.26170 |
| L2.26262 | L2.26263 | L2.26264 | L2.26265 | L2.07224 | L2.26224 | L2.26172 |
| L2.26266 | L2.26267 | L2.26268 | L2.26269 | L2.22417 | L2.25785 | L2.26174 |
| L2.26270 | L2.26271 | L2.26272 | L2.26273 | L2.26177 | L2.24351 | L2.26176 |
| L2.26274 | L2.26275 | L2.26276 | L2.26277 | L2.16027 | L2.25782 | L2.26179 |
| L2.26278 | L2.26279 | L2.26280 | L2.26281 | L2.26182 | L2.26282 | L2.26181 |
| L2.26283 | L2.26284 | L2.24350 | L2.26285 | L2.25810 | L2.25784 | L2.26184 |
| L2.26286 | L2.26287 | L2.26288 | L2.26289 | L2.26187 | L2.26290 | L2.26186 |
| L2.26291 | L2.26292 | L2.26293 | L2.26294 | L2.25811 | L2.25783 | L2.26189 |
| L2.26295 | L2.26296 | L2.26297 | L2.26298 | L2.26192 | L2.24353 | L2.26191 |
| L2.26299 | L2.26300 | L2.26301 | L2.26302 | L2.26195 | L2.26303 | L2.26194 |
| L2.25809 | L2.26304 | L2.26305 | L2.26306 | L2.24273 | L2.24352 | L2.26197 |

## Second-game unread routines from L2.08099 to L2.24113: messages, packets, connection lists (EXP-2387)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1011 | ROM2 EN: some messages go out with bytes left in their object by an earlier message, as the sender leaves a field unset. No receiver reads such a field (Medium), so play is the same; only the bytes on the line differ. | High / Medium | ● active (amended, branch candidate) | [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) |
| R2-SESSION-1012 | ROM2 EN: client and server share each program-long message object, and 13 server arms can refill the one they are handling. Each copies what it needs first and reads nothing of it afterwards, so no order is garbled (Medium). | High / Medium | ● active (branch candidate) | [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) |
| R2-SESSION-1013 | ROM2 EN: the game never packs a packet (Medium) but takes one marked packed. With mark 1 or 2 and bits to unpack it reads address 0, a fault (Medium: not run). Mark 3 or more gives an empty packet. The RU server never packs (Medium). | High / Medium | ● active (branch candidate) | [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) |
| R2-SESSION-1014 | ROM2 EN: the lists of modems, connection kinds, found games and players grow by one record, with no limit and no test for lack of memory. A repeated search frees the list of games, and until it ends the program keeps the old address. | High / Medium | ● active (amended, branch candidate) | [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-1015 | ROM2 EN Winsock host: an ended line keeps its place until the host's next pass finds nothing left to send to it; then the place is free for a new client. The new one has another number, so old packets never count as his. | High / Medium | ● active (amended, branch candidate) | [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md), [EXP-2401](../experiments/EXP-2401-families-2a/) |
| R2-SESSION-1016 | ROM2 EN: a packet is at most 142 bytes over every kind of connection, by a fixed number. The program can ask the transport what it takes, but nothing calls that routine (Medium: direct references). | High / Medium | ● active (branch candidate) | [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) |
| R2-SESSION-1017 | ROM2 EN: one sender serves four bare messages, given only a number: 0xb7 (map ready), 0xb8 (mission left), 0xaf (host shuts down) to all, 0xb7 and 3 to one joiner. Clients do nothing on 3; the host's own on none of them (Medium). | High / Medium | ● active (branch candidate) | [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) |
| R2-SESSION-1018 | ROM2 EN: another player's unit, unless of a hero's class number, has its clothes sent by 0x9c only while he does not know it; a later change is not told him (Medium). Marks 0xffb of the full state leave out worn slot 3 (+0x214). | High / Medium | ● active (amended, branch candidate) | [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) |

### R2-SESSION-1011

EN `allods2.exe`. RU was compared for the routines in `evidence/twins.tsv` only.

- **Why.** One program-long object serves a message class, often several numbers (`L2.03033` the orders, `L2.08388` and `L2.00869` several each). A sender fills it and `L2.00871` copies its bytes to each connection at once. What the sender does not write keeps what the last message in that object left.
- **Fields left unset** (offset in the object, body from +0xa):

| Number | Sender | Left unset |
|---|---|---|
| 0x39 | `L2.09385` | +0xa to +0x11 |
| 0x3b, 0x3e | `L2.21859`, `L2.23790` | +0xe to +0x11 |
| 0x04 | `L2.03115` | +0xe to +0x11 |
| 0x48 | `L2.00169` | +0x11 |
| 0xb3 | `L2.01061` | +0xd |
| 0x7a | `L2.07789` | +0xc |
| 0x07, 0x0f, 0xae | text senders | dword +0xa |
| orders 0x12, 0x13, 0x14, 0x17, 0x18 | order senders | the cell, the target or the spell that the order does not use |

- **Receivers.** The two switches of the server's `L2.00171` and the client's `L2.00466` were walked for each of these numbers (`evidence/arms.tsv`). No arm reads a field that its sender leaves. The arms of the orders 0x12, 0x13, 0x14, 0x17 and 0x18 pass units only to their callees and read no message field. The arm shared by 0x25 and 0x26 reads the cell (+0xa, +0xc) for 0x26 only, whose sender sets it. The code before the orders switch reads word +0xe only when byte +4 is 3, which the decoder sets for 0x19, 0x1b, 0x1e and 0x25, whose senders set it; it reads byte +0x10 for 0x1e and 0x1f only, whose senders set it too.
- **Numbers without a sender found:** 0x08, 0x09, 0x49, 0x83, 0x84 among others; the whole list is in `evidence/fields.tsv`.

**Confidence.** High for the senders named. Medium for "no receiver reads": the walk takes the code in the order of addresses and follows neither computed calls nor an address of the object that is passed on.

**Amends.** R2-SESSION-939 (its Unknown, which field goes out unset).

**Builds on.** R2-SESSION-939, R2-SESSION-926.

**Amended.** R2-SESSION-1115: before any message of its class has gone out or come in, an unset field is 0.

**Evidence.** [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) question 4; `evidence/reads.tsv` 401 to 409, 502; `evidence/fields.tsv`; `evidence/arms.tsv`.

### R2-SESSION-1012

EN `allods2.exe`.

- **One object.** The receiver `L2.03122`, `L2.16336` decodes by `L2.15719` into the program-long object of the message class, which often serves several numbers. The client's end `L2.00872` and the server's end `L2.00994` use the same objects, and so do all senders.
- **Arms of the server that can lead to a sender that fills the object they are handling (of the same or another number):** 0x32, 0x33, 0x34, 0x36, 0x38, 0x3a, 0x3e, 0x91, 0x07, 0x0f, 0xbe, 0x04 and 0x45. For 0x33 to 0x3e the way goes by the shop and the inn.
- **What they keep.** The text line 0x91 (`L2.00987`) copies the text and the whole message (`L2.24359`) before it sends. The word list 0x45 (`L2.01852`) is copied first. The others take their few numbers into local places. No read of the object after the call was found.
- **The client** has no arm that fills its own object.
- **Order of work.** Sending copies the bytes before it returns, so a second message in one object does not overwrite a first one that waits.

**Confidence.** High for the shared objects and the arms named. Medium for the whole: the walk follows direct calls to a fixed depth, and one thread is taken from R2-ENGINE-4892 (Medium).

**Builds on.** R2-ENGINE-4892, R2-SESSION-939.

**Evidence.** [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) question 5; `evidence/reads.tsv` 501 to 511; `evidence/arms.tsv`.

### R2-SESSION-1013

EN `allods2.exe`; RU `a2server.exe` for the last point.

- **Receiving.** `L2.12672` hands a packet whose mark byte is not 0 to `L2.12837`. Marks 1 and 2 go to the unpacker `L2.24360`. No code tree is ever built, so its root (+0xc00) is 0 (`L2.24361`), and the first bit makes it read through that 0. With a bit count (packet word +5) of 0 it reads nothing. A mark of 3 or more gives 0 bytes and the empty packet goes on. A result above 0x8e bytes is logged and dropped.
- **Who can meet it.** Server and client use the same receiver. The original program sends mark 0 only (R2-SESSION-922), so only a foreign or damaged packet does it.
- **The code, had it been used** (`L2.22697`): each of the 256 bytes gets its count + 1, so a byte never counted has a code too. Equal counts compare equal (`L2.24362`) and keep the order the sort gives them. Each new leaf goes to the lighter side (`L2.24363`). A code is collected in 32 bits with no test of its length (`L2.24364`).
- **The dedicated server.** In RU `a2server.exe` the setter of the mode `L2.24365` and the writer of the tables `L2.24366` have no direct reference; the constructor `L2.24367` stores mode 0. Its unpacker is the same.

**Confidence.** High for the paths and the root. Medium: that address 0 faults in play, and that no computed call sets the mode of the server.

**Unknown.** Whether the program ends or shows an error. Run: EN original as TCP/IP host, send it one 0x8e-byte packet with mark 1 and bit count 8.

**Amends.** R2-SESSION-922 (its Unknown).

**Builds on.** R2-SESSION-922.

**Evidence.** [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) question 6; `evidence/reads.tsv` 601 to 611; `evidence/peers.tsv`.

### R2-SESSION-1014

EN `allods2.exe`. Most of these routines have no equal RU body and RU was not read there.

- **Growth.** `L2.24368`, `L2.24369`, `L2.24370`, `L2.24371`, `L2.24372` and `L2.24373` enlarge a list by one record through `L2.24374` and give the new record. Sizes: modem or port 0x214, kind 0x104, game 0x110, player 0x100. The answer of the allocation is not tested: without memory the next write goes near address 0.
- **Handing over.** `L2.17066`, `L2.21863` and `L2.21840` give a window the address and the count, not a copy. The kinds' window takes them once and shortens the list in place (`L2.24375` on).
- **Found games.** The address stands in the application (+0x35c, count +0x360, chosen row +0x364). `L2.21838` frees the list at the start of each search; the search `L2.21835` stores the new address and count only when it ends, up to 1.5 s later on TCP/IP.
- **What the window shows in that time** is safe: rows and names of players are its own copies (`L2.21839`, `L2.24376`).
- **What is not:** the join `L2.01829` computes the chosen record from the old address. During a search the window works and its Join arm (`L2.24377`) does not end the search. In the arms read the join itself comes later, after other pages, so a stale read needs those pages to pass within the search.

**Confidence.** High for the growth, the freeing and the late store. Medium: that the join can be reached before the search ends; the pages between were not read.

**Unknown.** Join during a repeated search. Run: EN original on TCP/IP with one host in sight; press Games and at once, inside 1.5 s, choose the row and press Join; note a fault, a wrong game or a normal join.

**Builds on.** R2-SESSION-923, R2-ENGINE-5990, R2-ENGINE-6110.

**Evidence.** [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) question 7; `evidence/reads.tsv` 701 to 723.

**Amended.** [EXP-2408 Q16](../experiments/EXP-2408-runs-2d/EXP-2408.md#q16). EN, Medium. Join has no stable host guarantee across refresh. Before publication the old array can already be freed, afterwards the same row can denote another session. Whether the intervening pages finish inside that interval depends on input and enumeration timing.

### R2-SESSION-1015

EN `allods2.exe`, kind 4 (Winsock). RU was not read: `L2.19958`, `L2.19960`, `L2.24378`, `L2.12195`, `L2.24379` have no equal body there.

- **The end of the line.** The receiving thread of the client (`L2.19960`) closes the socket and writes -1 to the record's +8. The record stays taken (+0 = 1) and the number of clients stays.
- **Giving back.** In the host's pass over the connections (`L2.07020`, `L2.07021`) a connection with nothing in the packet being built asks `L2.24378`. With +8 = -1 that frees the record (`L2.12195`: +0 = 0, waits for the thread, puts the connection on the list of ended ones) and lowers the number of clients (+0x598). A failed or slow send does the same at once (R2-ENGINE-5992).
- **A new client.** `L2.19958` takes the first free record and refuses when the number of clients has reached the limit. So a joiner can be refused although a line has already ended, until that pass.
- **Numbers.** The connection number is the record's index joined with a running number that grows by 0x10000 with each accept (+0x59c). A packet of the old line finds no connection of that number (`L2.12182`).
- **Waiting packets.** The new client gets a new connection object (`L2.24379`). What waited for the old one goes with it. A send to a record that is no longer active is dropped with the line "Connection lost" (`L2.24380`).

**Confidence.** High for the order within the routines. Medium: that the pass runs often enough for the delay to be short, and that the ended object is destroyed before the game's end; `L2.24283` gives back its messages, its callers were not all followed.

**Builds on.** R2-SESSION-925, R2-ENGINE-5991, R2-ENGINE-5992, R2-ENGINE-5993, R2-ENGINE-6142.

**Evidence.** [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) question 8; `evidence/reads.tsv` 801 to 810.

**Amended.** [EXP-2401](../experiments/EXP-2401-families-2a/) adds the EN operations below (High for the listed paths). L2.24378 and L2.24380 branch before further lookup. On failure the send path calls L2.12839 for non-null argument two, calls L2.12688 and returns zero. The predicates are those of R2-ENGINE-3242.

| EN entry | Role | EN reference site |
|---|---|---|
| L2.26307 | Resolve ID through L2.12182, return 0 on null else test via L2.12183 | call L2.26308 |

### R2-SESSION-1016

EN `allods2.exe`; `L2.24381`, `L2.24382` and `L2.24383` have no equal RU body and RU was not read there.

- **The bound** is the constant 0x8e in the packet builder; a longer message is split (R2-ENGINE-6122).
- **The unused question.** `L2.24381` would ask the transport by its kind: `L2.24382` for Winsock and `L2.24383` for DirectPlay. No direct call and no stored address leads to `L2.24381`.
- **What it would answer.** `L2.24382` reads option 0x1001 of the listening socket, the size of the send buffer. `L2.24383` asks DirectPlay for its caps. The accept routine sets the send buffer to 0x10000 bytes itself.

**Confidence.** High for the constant and the three bodies. Medium for "nothing calls": a computed call is not seen.

**Builds on.** R2-ENGINE-6122.

**Evidence.** [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) question 9; `evidence/reads.tsv` 901, 902.

### R2-SESSION-1017

EN `allods2.exe`. `L2.24384` writes its first argument as the message number itself, not as a kind inside message 0x05.

| Call | Number | To | Client's arm |
|---|---|---|---|
| `L2.24385`, the mission is built | 0xb7 | all | `L2.21864`: sets app +0x440, posts 0x45e |
| `L2.24386`, a player joins | 0xb7 | him | the same |
| `L2.24387`, the host leaves the mission | 0xb8 | all | `L2.09391`: closes shop, inn and the open page, posts 0x45d |
| `L2.24388`, the host's shutdown | 0xaf | all | `L2.24389`: closes the connection; without the open connection page it first handles every message still waiting |
| `L2.24390`, a player enters the mission | 3 | him | `L2.24391`: a bare jump to the end |

- **The host's own client** (app +0x5d8 not 0) passes over 0xb7, 0xb8 and 0xaf.
- So number 3 has no effect on what a player sees; the entry into a mission is shown by the other messages of `L2.02723`.

**Confidence.** High for the five calls and the arms. Medium for the meaning of app +0x5d8 (not 0 in the host's program).

**Builds on.** R2-ENGINE-5997, R2-ENGINE-5995.

**Evidence.** [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) question 11; `evidence/reads.tsv` 1101 to 1111; `evidence/arms.tsv`.

### R2-SESSION-1018

EN `allods2.exe`; `L2.02683` has no equal RU body as a whole (R2-ENGINE-2657 compares it under a mask).

- **When.** `L2.02683` sends 0x9c to a player who does not own the unit, when its class word (`L2.05803`) is below 0x21 or 0x40 and above, and only while the player's bit in the unit's word +0x18 is clear (`L2.05717`). That bit is set when the full state has gone (`L2.24157`). Owners, and everybody for class words 0x21 to 0x3f, get message 0x76 with whole items at each change instead.
- **What.** Word +0xa is the unit, word +0xc the marks: bit 0 the weapon, bit 1 the second hand, bits 2 to 11 the ten armour places from +0x214. For each mark one word follows from +0xe: the item's number (+0x40), or 0 for an empty place. A place without a mark takes no word, so the message is 29 - 2 * (12 - marks) bytes (`L2.24276`).
- **Left out.** The full state passes 0xffb, which lacks bit 2, the place +0x214. Whether a caller passing a changed place's bit ever passes bit 2 was not read.
- **The client** (`L2.24392`): an unknown unit is passed over. For each mark it destroys the item it held there and makes one with the number and count 1, no effects; a 0 empties the place. Then it marks the unit and rebuilds its look (`L2.03683`).
- So another player's client knows the kind of each worn thing, not its magic.

**Confidence.** High for the test, the layout and the arm. Medium for "not told later": that nothing clears the bit in play was not searched, and message 0x7a or another record could carry a change.

**Unknown.** The look after a change. Run: two EN copies, one player's hired man puts on another armour in sight of the other player; compare the pictures.

**Builds on.** R2-ENGINE-2657, R2-ENGINE-4087, R2-ENGINE-695.

**Amended.** R2-SESSION-1076: the marks are 0xffb, eleven words, in 66 of 69 calls. The first message 0x9c that a program receives, when it has sent none itself, gives its person no clothes.

**Evidence.** [EXP-2387](../experiments/EXP-2387-unread-2i/EXP-2387.md) question 12; `evidence/reads.tsv` 1201, 1202.

**Amended.** EN a program that has sent no 0x9c misses the clothes of the first one it receives. A later change of an already known non-hero is not sent by 0x9c. A player's hero (class 0x21 to 0x3f) gets 0x76 at each change instead; whether his clothes show at first sight was not traced. High / Medium for this extension. [EXP-2409 Q32](../experiments/EXP-2409-runs-2e/EXP-2409.md#q32) gives the conditions and remaining limits.

## Second-game unread routines: lists in a save, references of a LOAD, the login file (EXP-2385)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-995 | ROM2 (EN) save: only units, groups and the cell planes hand lists to a list's own save slot, and those are other lists. None of 46 more list, table and array routines of that kind runs in a SAVE or LOAD (Medium: calls scanned). | High / Medium | ● active (amended, branch candidate) | [EXP-2385](../experiments/EXP-2385-unread-2g/EXP-2385.md), [EXP-2401](../experiments/EXP-2401-families-2a/) |
| R2-SESSION-996 | ROM2 (EN = RU) LOAD empties the lists of effects, casters, buildings, sacks and spell effects, then adds one entry per count: an empty reference or an object named twice becomes an entry, a count of 0 or below adds none. | High / Medium | ● active (branch candidate, amended) | [EXP-2385](../experiments/EXP-2385-unread-2g/EXP-2385.md) |
| R2-SESSION-997 | ROM2 (EN) `passbase.txt` is read again only when its time is later than at the last login; an older file is passed over. A login while it is missing shuts out all until the server restarts (Medium: no other setter of the name). | High / Medium | ● active (branch candidate) | [EXP-2385](../experiments/EXP-2385-unread-2g/EXP-2385.md) |

### R2-SESSION-995

EN `allods2.exe`. `evidence/containers.tsv` lists, for 46 method tables, the save routine in slot +8, the makers and ends, and the place of the object in its owner; and every call through slot +8 in the program's own code below `L2.23077`: 22 routines, 9 of which ask the archive's direction (`L2.01537`).

| Saved thing | Its lists that go through slot +8 |
|---|---|
| unit `L2.01090` | the routes +0x1c8 and +0x1e4; the spell book +0x140 behind a byte 1 or 0 |
| the unit's command `L2.03448` | +0xb4: ended, made anew, read |
| group `L2.04045` | +0x20 |
| the group's programme `L2.04955` | +0x4c: ended, made anew, read |
| cell planes `L2.03176` | the cell records +0x54084 |

- **One class of list.** Routes, group +0x20, command +0xb4 and programme +0x4c are lists of words of one class (maker `L2.14538`, table `L2.14539`, save routine `L2.14519`). It is not among the 46.
- **Calls that serve nothing.** `L2.22037` would save two lists of a planner's object; it has no call and no stored address. `L2.23436` hands on for the table of worn things (`L2.24393`); no call to it was found. `L2.03916` with `L2.06023` and `L2.24394` is the data table file, not a save (R2-ASSET-590).
- **The other lists** of a saved thing go element by element in the owner's routine: effects `L2.13702`, buildings `L2.05113`, sacks `L2.22430`, spell effects `L2.03420`, casters `L2.06950` (R2-SESSION-996).
- **The 46** stand in the data tables, the loaded map file, the script object and its compiler, the network, the shop, the Inn, a player, the spell book and the cell planes (+0xa44f4). Their save routines: `L2.24395`, `L2.24396`, `L2.24397`, `L2.24398`, `L2.24399`, `L2.24400`, `L2.24401`, `L2.24402`, `L2.24403`, `L2.24404`, `L2.24405`, `L2.24406`, `L2.24407`, `L2.24408`, `L2.24409`, `L2.24410`, `L2.24411`, `L2.24412`, `L2.24413`, `L2.24414`, `L2.24415`, `L2.24416`, `L2.24417`, `L2.24418`, `L2.24419`, `L2.24420`, `L2.24421`, `L2.24422`, `L2.24423`, and those of R2-ASSET-590 and R2-ASSET-591.
- **What they would do.** Six shapes (`evidence/shapes.tsv`): an array writes its count and its block; a list its count and each element; a table its count, each key and each value. A read adds to what is there and empties nothing first. The bytes go through one mover each: `L2.24424`, `L2.24425`, `L2.24426`, `L2.24427`, `L2.24428`, `L2.24429`, `L2.24430`, `L2.24431`, `L2.24432`, `L2.24433`, `L2.24434`, `L2.24435`, `L2.24436`, `L2.24437`, `L2.24438`, `L2.24439`, `L2.24440`, `L2.24441`, `L2.24442`, `L2.24443`, `L2.24444`.

**Confidence.** High for the five owners, the tables and the shapes. Medium that no other call reaches the 46: the scan sees calls through a register with offset 8, not a computed slot; the library's own writer needs a class name, which these lists lack (R2-ENGINE-6319).

**Unknown.** RU was compared for the bodies only; its calls were not scanned.

**Amends.** R2-ENGINE-6319: whether a serializer calls slot +8 of a container.

**Builds on.** R2-ENGINE-2880, R2-ENGINE-3080, R2-ENGINE-6126, R2-ENGINE-6319.

**Evidence.** [EXP-2385](../experiments/EXP-2385-unread-2g/EXP-2385.md) question 1; `evidence/containers.tsv`, `evidence/shapes.tsv`, `evidence/reads.tsv` 101 to 122.

**Amended.** [EXP-2401](../experiments/EXP-2401-families-2a/) adds the EN operations below (High for the listed paths). L2.05978 uses L2.24435 with count one. Archive +0x14 bit 0 selects read when set. Refill requests L2.18908 with block count +0x18 and stride 12, chains nodes from last to first, then takes the first. L2.05105 uses the old tail and null as links. This EN entry differs from RU L2.05978 in R2-ENGINE-2394. Invocation by SAVE or LOAD is not inferred.

| EN entry | Role | EN reference site |
|---|---|---|
| L2.05978 | Write +0xc then node +8 from head +4 along link 0, or read a count and append each value via L2.05105 | dword L2.26309 |
| L2.26310 | Refill empty free list +0x10 from block +0x14, take a node, set links +4 and 0, increment +0xc, initialize payload +8 | call L2.26311 |

### R2-SESSION-996

EN `allods2.exe`. Five transfers of one shape: casters `L2.06950`, a unit's effects `L2.13702`, buildings `L2.05113`, sacks `L2.22430`, spell effects `L2.03420`.

- **SAVE.** The count as a dword, then a reference per entry, from the head.
- **LOAD.** The list is emptied (`L2.24445`, `L2.24446`, `L2.24447` and two more), the dword read, and the loop runs while the index is below it, signed. Each turn reads one object or reference and appends what came, with no test.
- **Emptying ends nothing.** `L2.24173` frees the list's nodes; the objects they named stay without an owner. A LOAD into a list that held something would leave them in memory.
- **What comes.** The readers (`L2.11951`, `L2.17515`, `L2.05099`, `L2.22432`, `L2.24448`) call the archive's `L2.03455` with the class of the list. A number already read gives the same object again; number 0 gives an empty reference, which passes the class test. A number past the archive's list raises error 5, an object of another class error 6 (R2-SESSION-941).
- **A count too high** makes the loop read what follows in the file as references. The file's next words then decide: an object that is there already, a new one, or an error. A count too low leaves entries that the next reader takes for its own fields.
- **Small routines** of the lists (count, head, next, append, node): `L2.24449`, `L2.24450`, `L2.24451`, `L2.24452`, `L2.24453`, `L2.24454`, `L2.24455`, `L2.24456`, `L2.24457`, `L2.24458`, `L2.24459`, `L2.24460`, `L2.24461`, `L2.24462`. They test nothing either.

**Confidence.** High for the five transfers, the readers and the append. Medium that the objects of an emptied list are never freed: other holders were not looked for, and a LOAD into a list that holds something was not found.

**Unknown.** Whether an empty entry survives load fixups. In an EN mission 10 save variant insert a null between two sacks, increment the count, load and inspect the list before its first update.

**Builds on.** R2-SESSION-941, R2-ENGINE-5290, R2-ENGINE-2395.

**Evidence.** [EXP-2385](../experiments/EXP-2385-unread-2g/EXP-2385.md) question 4; `evidence/reads.tsv` 401 to 404; `evidence/twins.tsv`.

**Amended.** In EN the building, sack and caster update loops each end traversal at a null element. Later elements wait even if the iterator has another node. [EXP-2404 Q18](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q18).

### R2-SESSION-997

EN `allods2.exe`, the check `L2.21854`. RU `L2.21855` has an equal body under the address mask, which hides call targets (R2-ENGINE-5994 reads it as the same code); no call or stored address reaches it, and it was not read here.

| At a login the file is | What the server does |
|---|---|
| there, with a later time | keeps the new time, reads the file (`L2.21851`), checks |
| there, with the same or an earlier time | keeps that time and checks against the list it has |
| not there | empties the stored file name and refuses |
| there with a later time, but it cannot be opened | the old list stays in force; the new time is kept, so the file is not tried again until its time grows once more |
| there and empty | the list is emptied, every login is refused |

- **The test** is `L2.24463`, signed "greater than", on the file's time of last change as one dword; `L2.24464` keeps the earlier value.
- **An older file** put in place becomes the measure all the same. A file later than it, though earlier than the first one, is then read.
- **Missing once.** With an empty name the check returns 0 before it looks at the disk. Only the setter `L2.21850`, called at the start of the Winsock server, stores the name again (R2-ENGINE-5994). Players already in the game are not touched.

**Confidence.** High for the body and the two tests. Medium that nothing else stores the name again: R2-ENGINE-5994 names the one caller of the setter.

**Unknown.** None in EN.

**Amends.** R2-ENGINE-5994: "when its time has changed" is "when its time is later", and a file deleted for a moment is not found again.

**Builds on.** R2-ENGINE-5994.

**Evidence.** [EXP-2385](../experiments/EXP-2385-unread-2g/EXP-2385.md) question 10; `evidence/reads.tsv` 1001, 1002.

## Second-game packets, connection lists, delay, end of a connection, lengths, item lists and numbers (EXP-2376)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-922 | ROM2 (EN = RU): `allods2.exe` never packs a network packet and never opens Packer1.dat or Packer2.dat (Medium: direct references): the setter of the packing mode and the writer of the files have no way in. Neither install holds the files. | High / Medium | ● active (amended) | [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) |
| R2-SESSION-923 | ROM2 EN connection lists: a DirectPlay provider counts by its identifier (modem, IPX, TCP/IP, serial); any other is left out without a word. Names are copied with no length test. Without a modem two buttons are grey, Cancel stays. | High / Medium | ● active | [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) |
| R2-SESSION-924 | ROM2 EN `#show latency` answers with the asker's own delay (twice the median of 128 samples, 50 to 2000 ms, or the fixed value) and packets sent again per new packet in percent. Over Winsock both have no counter: the loss is always 0. | High / Medium | ● active | [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) |
| R2-SESSION-925 | ROM2 EN: dropping a DirectPlay client without guaranteed delivery, the server first resends what waits, up to the sender's limits; the host stands still meanwhile (Medium). A Winsock client is closed at once. Undecoded packets are lost. | High / Medium | ● active (amended) | [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md), [EXP-2407](../experiments/EXP-2407-runs-2c/), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-926 | ROM2 (EN = RU) reader of network messages: five record forms carry their own length and none is tested against the record. The game's adder takes at most 253 units into one order; the rest get none (Medium: senders). | High / Medium | ● active (amended) | [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) |
| R2-SESSION-927 | ROM2 (EN = RU) item in a bag message: 3 bytes, 5 from quantity 64; with effects 7 plus 2 or 4 per effect, except types 3 and 4 and quantity 0. No test of the 0x8000-byte buffer: 10,922 plain stacks fill it. A second form is unused (Medium). | High / Medium | ● active | [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) |
| R2-SESSION-928 | ROM2 (EN = RU): a message names its sender by the player number, or before the join by 0x4000 plus the low 14 bits of the connection number. Those bits are the client's place in the transport table, so no two clients share it (Medium). | High / Medium | ● active | [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) |

### R2-SESSION-922

EN `allods2.exe`; each routine named here has one RU body that is equal under the mask, but for the constructor of the connection record.

- **Mode.** Dword +0x18ac of the driver object is the packing mode. The constructor `L2.22695` stores 0. The one routine that stores another value is `L2.22696` (RU `L2.09455`): 1 clears two count tables of 256 dwords, 2 opens the two files, reads 0x400 bytes of each and builds a code tree from them (`L2.22697`; the larger count first). A short or missing file gives the box "CHLDriver::InitCompressors()... Unable to read statsitics files."
- **Files.** One file is 256 dwords, one count per byte value. `L2.22698` (RU `L2.22699`) writes both, only in mode 1. `L2.22700` (RU `L2.22701`) returns packed size x 100 / plain size, 100 when nothing was counted.
- **No way in.** `L2.22696`, `L2.22698` and `L2.22700` have no direct call or jump and no stored address, in EN and in RU.
- **Effect on a packet.** In mode 0 a new connection gets kind byte +0x298 = 0 (`L2.12184`). The sender `L2.07021` then takes a packed size of 0x8f, which is never below the plain size, so the packet goes out plain with kind byte 0. The receiver `L2.12672` unpacks only when the packet's kind byte +4 is not 0.
- An absent file has therefore no effect in play.

**Confidence.** High for the bodies, the reference census and the absence of the files (EN 122 files and 10 archives, RU 373 files and 11 archives). Medium: that the mode is never set, since a computed call is not seen; for RU also the first value of the kind byte, whose constructor was not compared.

**Unknown.** What a packet with a kind byte other than 0, sent by another program, does with the empty code tree. RU `a2server.exe` was not read.

**Amends.** R2-SESSION-532: the encoder it describes is not used by the client's own sender (Medium). The decoder runs only for a received packet whose kind byte is not 0; no sender of such a packet was found in `allods2.exe` (Medium), and RU `a2server.exe` was not read. The table loader `L2.09455` reads the two files and has no direct caller. The XOR layer stands.

**Amended.** R2-SESSION-1013 reads the receiver: a packet with mark 1 or 2 and a bit count above 0 makes the unpacker read through the empty root, address 0; mark 3 or more gives an empty packet. RU `a2server.exe` has no direct reference to its setter and never packs (Medium).

**Evidence.** [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) question 1; `evidence/reads.tsv` 101 to 134, `evidence/refs.tsv`, `evidence/twins.tsv`, `evidence/names.tsv`.

### R2-SESSION-923

EN `allods2.exe`. The RU bodies of the port list, the record adders, the player list and the window are equal but for field offsets; the provider callback's caller and `L2.22702` were not compared.

- **Kinds.** `L2.22703` compares the provider's identifier with four constants: `L2.22704` gives kind 1 (modem), `L2.22705` 3 (TCP/IP), `L2.22706` 2 (IPX), `L2.22707` 0 (serial). Another provider gives no row. `L2.21863` puts "TCP/IP" of kind 4 (Winsock) first.
- **Window.** `L2.22492` takes kind 4 out, and in the server-only mode (application +0x5d8 = 3) also kinds 0 and 1.
- **Names.** The callback copies a provider's name into a record of 0x104 bytes whose kind stands at +0x100, a modem's name into one of 0x214 bytes (`L2.22708`), a player's name into one of 0x100 bytes (`L2.22709`). None of the three copies tests the length.
- **Modems.** `L2.22710` asks DirectPlay's lobby object for the address parts of the modem provider and keeps those with the modem identifier `L2.22711`. Every failure is written to the log or passed over; the list stays empty and no box appears.
- **Ports.** Kind 0 always lists COM1, COM2, COM3 and COM4 (`L2.17066`), without a test that the port is there.
- **Modem window.** `L2.16934`: with no modem, or with the disc flag `[L2.08018]` = 0, the buttons with messages 0x47d and 0x47e are disabled. Cancel (0x446) stays.
- **Players of a found game** (`L2.21840`): only players, no groups. A player without a name ends the listing, so later players are missing from it.

**Confidence.** High for the bodies. Medium: that a name longer than the record overruns it in play, since DirectPlay may limit names itself.

**Unknown.** What the two buttons are called on the screen; the longest name DirectPlay passes.

**Evidence.** [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) question 2; `evidence/reads.tsv` 201 to 224, `evidence/twins.tsv`.

### R2-SESSION-924

EN `allods2.exe`. The RU loss routine and the setter are equal but for offsets; the RU sender `L2.13446` differs and was not read.

- **Line.** "%s: latency %dms, packet loss %d.%03d%%", sent to the asker about his own connection only. The record is found by his player number (`L2.08897`). Without a record there is no line.
- **Delay.** `L2.22712` returns the fixed value +0x260 when it is not 0, else twice the mean value +0x204, or -1 when the transport has no such client. `L2.22486` stores samples in a ring of 128. When the ring is full it is sorted and sample 64 becomes the mean value. After every sample the value is held within 25 and 1000. So 0 stands before the first sample, 50 ms until 128 have come, and never more than 2000 ms.
- **Samples** come from one place, the call at `L2.22713` in the DirectPlay receive handler `L2.12655` (read 322): the time from the first sending of a packet to its acknowledgement. A packet sent again keeps its first time.
- **Loss.** `L2.22714`: packets sent again (+0x268) x 100000 / new packets (+0x264), printed as a percentage with three decimals. It can pass 100. When +0x264 is above 1000 both counters are divided by 10 at the question, so older packets weigh less. With +0x268 = 0 the answer is 0 before any division.
- **Counters** are written only in the DirectPlay sender `L2.13446`. A Winsock client shows a loss of 0 and the start value of the delay.
- **`#set latency N`** takes 0 (measured value) or 50 to 10000; another number is refused with reply code 6. The number goes to +0x260 of the asker's record and is the wait before a packet is sent again.

**Confidence.** High for the bodies. Medium: on a provider with guaranteed delivery only +0x268 grows, so the division is by 0 and the printed number has no meaning; the state of the floating point unit was not read.

**Unknown.** The number shown in that case.

**Evidence.** [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) question 3; `evidence/reads.tsv` 301 to 322, `evidence/twins.tsv`.

### R2-SESSION-925

EN `allods2.exe`; the RU transport routines differ and were not read, so the claim is for EN.

- **DirectPlay, dropped by the server.** `L2.12166` calls `L2.12196` first, unless the provider guarantees delivery. It repeats the sender `L2.13446` and Sleep(10) until the client's list of unacknowledged packets is empty or the sender gives up. The sender gives up above 65,536 waiting bytes or when a packet is older than the limit +0x7f4. The default is 3000 ms, raised to 16000 ms on modem and TCP/IP (R2-ENGINE-6555). With the time limit off the loop has no age bound (Medium). The loop runs under the transport's lock.
- **After that** `L2.13457` destroys the client's player, puts the connection record on the list of ended connections (`L2.12165`) and gives the packets of both waiting lists back to the pool. What was not acknowledged by then is lost.
- **Winsock.** `L2.12195` closes the socket, waits without a time limit for the client's receive thread and puts the record on the same list. Nothing is sent first.
- **Received packets.** The ended list is worked off in `L2.12185`, called from the upkeep `L2.08899` at the end of an idle step (`L2.01222`). It deletes the record, and the destructor `L2.22715` gives received packets back to the pool. The messages are decoded earlier, in the timed tick. So a message that comes after the last tick before the end is never carried out.
- **Close of the whole transport** (`L2.21286`) goes through the same routines for every client.

**Confidence.** High for the bodies. Medium: that the host stands still, which rests on the thread that calls the drop; the loop itself is on the calling thread.

**Unknown.** Elapsed wall time from physical failure to detection and the packet backlog at that instant.

**Amends.** R2-ENGINE-5992: its "No pause found" does not cover the drop path, where this loop stands.

**Amended.** EN default DirectPlay TCP/IP gives up above 16000 ms packet age or above 65536 waiting bytes. A positive stamp between ticks takes 15..30 further ticks to remove the player if the clock advances. [Static case 40](../experiments/EXP-2407-runs-2c/EXP-2407.md#q40) (Medium / Unknown). This replaces the earlier reading of the sender's limit in the first bullet (15 s from `-timeout`): the default is 3000 ms, raised to 16000 ms on modem and TCP/IP (R2-ENGINE-6555).

**Evidence.** [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) question 4; `evidence/reads.tsv` 401 to 425, 315, `evidence/twins.tsv`.

**Amended.** [EXP-2408 Q38](../experiments/EXP-2408-runs-2d/EXP-2408.md#q38). EN, Medium for other screens assuming continued rendering. No immediate in-mission removal on the traced path. The hero can remain through a blocked send or retry until removal with 0x97 after the clock passes the mark. Winsock adds 300 clock steps. DirectPlay TCP/IP stops a client over 65536 queued bytes; equality alone passes. Delay depends on link and scheduling.

### R2-SESSION-926

EN `allods2.exe`; the readers, writers, copiers and the adder have equal RU bodies. The choice of the record by the kind (`L2.15719`) differs in RU, so the kinds are given for EN.

| Record | Reader | Length | Data from | Room for data |
|---|---|---|---|---|
| order (0x12 to 0x1f and others) | `L2.22716` | count byte +0x12, words | +0x13 | not tested |
| map part, kind 0xc0 | `L2.22717` | dword +0x32, bytes | +0x36 | 0x10000 |
| character file | `L2.21330` | dword +0xa, bytes | +0xe | 0x10000 |
| word list (0x45, 0xb9 and others) | `L2.22718` | dword +0xa, words | +0xe | 0x20000 bytes |
| item list, kind 0x76 | `L2.22719` | word +0x11, bytes | +0x13 | 0x8000 |

- **No test.** The three readers with a dword compare it with 0 only. The other two compare nothing. The bytes are copied into one static record of the kind. The room is the size that the record's own copy routine asks for, less the head.
- **Consequence.** A sender that gives a larger length makes the receiver write past the record. The game's own senders were not found to do so.
- **Unit record** (`L2.22720`): a mask of 1 to 4 bytes comes first and the length is the sum of the marked fields (`L2.22721`), so it is bounded by the mask.
- **Orders.** `L2.03037` adds a number only while the count byte is below 0xfd; the receiver does not test the count. It has 20 call sites, `L2.22722` to `L2.22723`, in 15 senders (read 537 to 551). Eleven of these, and the first arm of `L2.03979` and `L2.04324`, add the chosen units in a loop and send one message after it, so units past 253 get no order, and these bodies show no message about it. `L2.04829` adds one unit and stops. `L2.02151` and the other arms of `L2.03979` and `L2.04324` clear the count and send a message for each unit, so nobody is left out there.

**Confidence.** High for the bodies, the room, the adder and its senders. Medium: that the rest get none in play, since a routine that divides a selection before the sender was not looked for; that the static record is as large as the copy routine says; what follows it in memory was not laid out for each kind.

**Unknown.** Whether a selection can hold more than 253 units in play.

**Builds on.** R2-ENGINE-6122.

**Evidence.** [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) question 5; `evidence/reads.tsv` 501 to 552, `evidence/twins.tsv`.

**Amended.** R2-SESSION-1035 lays out what follows the records in EN: an order cannot leave its room; the item list, the map part and the word list reach other data 1 to 2 bytes past their room.

### R2-SESSION-927

EN `allods2.exe`; the writer `L2.04797`, the bag sender `L2.00497` and the shop table `L2.07669` have equal RU bodies. The shelf sender `L2.04796` differs in RU.

- **Size.** An item without effects, of type 3 or 4 (byte +0x44), or of quantity 0, takes the item number (2), the flag byte (1) and, from a quantity of 64, 2 bytes more (R2-ENGINE-5287). Any other item takes 7 and, for each effect other than key 1, 2 bytes, or 4 for the keys 0x29, 0x2c, 0x2d, 0x2e, 0x2f and 0x30; it carries no quantity. A row of the shop table takes 1 more.
- **Room.** The bytes used stand in word +0x11 of the list record, the count in word +0xd. The writer adds to the word and compares it with nothing. The data area has 0x8000 bytes: 32768 / 3 = 10,922 plain stacks.
- **Too many items.** The bag sender splits nothing and cuts nothing. A bag past the room writes behind the record.
- **Character file.** It is written through the same serializer (R2-SESSION-671). Its writer's buffer and what happens to a bag past it were not read here.
- **Second form.** `L2.22724` with `L2.22725` starts another form with a head of 7 bytes; `L2.20644` and `L2.20642` add price and effects, `L2.22726`, `L2.22727`, `L2.22728` and `L2.22729` add pieces. `L2.22724`, `L2.22728` and `L2.22729` have no direct call and no stored address in either program. `L2.20644` stands only in slot +0x54 of the item's method table `L2.04818`.

**Confidence.** High for the sizes, the missing test and the census. Medium: that the second form is never used, since a computed call is not seen and callers of slot +0x54 were not counted.

**Unknown.** Whether a bag can grow to that size in play; the buffer of the character file.

**Builds on.** R2-ENGINE-5287.

**Evidence.** [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) question 6; `evidence/reads.tsv` 601 to 618, `evidence/refs.tsv`, `evidence/twins.tsv`.

### R2-SESSION-928

EN `allods2.exe`; `L2.22730`, `L2.08897`, `L2.22731` and the registration `R2.0082` have equal RU bodies.

- **Sender word +5.** On a server the word is the connection's word +0x108, the player number, when it is not 0; else (connection number +0x10c & 0x3fff) | 0x4000 (`L2.22732` to `L2.22733`). On a client it is 0.
- **Search.** `L2.08897` finds a connection by the player number, `L2.22730` by the low 14 bits of the connection number. Both return the first match.
- **Connection number.** The transport gives it with the record: the place in its table in the low word, a counter in the high word. `L2.12182` takes the low word as the place and compares the whole number, so an answer to a client that is gone does not reach the next one at his place.
- **Player number.** The registration `R2.0082` gives the lowest number below 32 that no listed player holds, from 1 or from 16, and with none free a counter's value (R2-ENGINE-2070). Two listed players therefore do not get one number from it (Medium: other writers of the player's word and of connection word +0x108 were not censused here).
- `L2.22731` returns the largest player number and sizes the relation message. `L2.22734` has no direct call.

**Confidence.** High for the bodies. Medium: that the low word is always the place in the table, which rests on the lookup and on the two places that pass the number on, not on a read of its first store.

**Unknown.** The first store of the connection number.

**Builds on.** R2-ENGINE-2070.

**Evidence.** [EXP-2376](../experiments/EXP-2376-unread-world-2/EXP-2376.md) question 13; `evidence/reads.tsv` 1301 to 1313, `evidence/twins.tsv`; read past the first window ceiling, see `PREREG.md`, Amendment 1.

## The group records of mission 10 in the original's save of the entry (EXP-2375)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-916 | ROM2 mission 10, one original save of the entry (`game9999.sav`, set 1): 13 groups. The hero's has programme 3, the 12 others 18, each with its mean cell as goal and its spread as radius (20 if below the AI limit). +0x45 is 1 in 9 of 13. | High / Medium | ● active (branch candidate) | [EXP-2375](../experiments/EXP-2375-last-reads-4/EXP-2375.md) |

### R2-SESSION-916

File `d4ec80cb04d9200e1e1df6822d2863d19cd5ac9a5fdfe434eb8af062a4d32904` (`game9999.sav`, set 1), made by the original: command word +0x16 is 65500 in 30 of its 30 blocks (R2-SESSION-339). Table `evidence/saves/groups.tsv`; the record is the Group programme record of 80 bytes.

| Player / group | Units | +0x20 | +0 = +0x28, cell | +0x2a, +0x2b, +0x2c | +0x2d = +0x38 | +0x45 | +0x48 |
|---|---:|---:|---|---|---:|---:|---:|
| 0 / 0, the hero | 1 | 3 | 0 | 0, 0, 0 | 0 | 1 | 1 |
| 2 / 0 | 4 | 18 | 19, 65 | 5, 5, 10 | 10 | 1 | 0 |
| 2 / 1 | 3 | 18 | 13, 24 | 3, 8, 11 | 11 | 1 | 0 |
| 2 / 2 | 3 | 18 | 20, 16 | 7, 8, 15 | 15 | 0 | 0 |
| 2 / 3 | 3 | 18 | 29, 40 | 3, 4, 7 | 20 | 1 | 0 |
| 2 / 4 | 3 | 18 | 37, 36 | 2, 4, 6 | 20 | 0 | 0 |
| 2 / 5 | 4 | 18 | 42, 15 | 3, 4, 7 | 20 | 1 | 1 |
| 4 / 0 | 1 | 18 | 46, 11 | 0, 6, 6 | 20 | 1 | 1 |
| 4 / 1 | 4 | 18 | 47, 11 | 2, 8, 10 | 10 | 1 | 1 |
| 5 / 0 | 1 | 18 | 66, 23 | 0, 4, 4 | 20 | 0 | 0 |
| 6 / 0 | 1 | 18 | 38, 68 | 0, 5, 5 | 20 | 0 | 0 |
| 7 / 0 | 1 | 18 | 64, 36 | 0, 7, 7 | 20 | 1 | 1 |
| 7 / 1 | 1 | 18 | 67, 68 | 0, 12, 12 | 12 | 1 | 1 |

The player and group are places in the file, from 0. Dword +0x24 is the mean fine position; +0x4c is a pointer; +0x30 and every other word are 0 in all 13.

**Who wrote each** (R2-ENGINE-5850, R2-ENGINE-5851):

| Words | Writer |
|---|---|
| all zeros; +0x45 = 1 at first | the record's constructor `L2.00501` |
| +0x20 = 18; +0x2d and +0x38 = 20 | Guard B `L2.05047` in the map build |
| +0x24, +0x28, +0x2a, +0x2b, +0x2c | the mean routine `L2.08416` |
| +0; +0x2d and +0x38 when not 20 | `L2.08413`, copies of +0x28 and +0x2c |
| +0x48 | the script compile, eight sites from `L2.21644` to `L2.21645` |
| +0x45 in the 12 | the recount `R2.0097` in the admission |
| +0x20 = 3 of the hero's | the party placement, `L2.04087` |

- **The AI limit** (+0xa8b8) lies in 8..10 here: a spread of 7 became 20 and one of 10 stayed.
- **+0x45 = 1 with +0x48 = 0** stands in three groups, 2 / 0, 2 / 1 and 2 / 3: an active area or a wounded member set it.

**Confidence.** High for the values in this one file. Medium for the writers: from the bodies, none was watched. Which of the eight sites marked which group, the hero's among them, was not traced.

**Extends.** R2-SESSION-343, R2-ENGINE-5851.

**Evidence.** [EXP-2375](../experiments/EXP-2375-last-reads-4/EXP-2375.md) question 11.

## Second-game unread routines, second choice: saves, messages and packets (EXP-2378)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-938 | ROM2 (EN = RU) save: the unpacker stops only by the packed length. No run is held to the room its own head word gives, none to the end of the block, so a damaged save can write past its buffer (what follows: Unknown). | High / Medium | ● active (branch candidate) | [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md) |
| R2-SESSION-939 | ROM2 EN messages: 15 of 23 classes have a fixed length, 1 to 159 bytes with the number; the line carries no length. A copy made by the class loses the body in five classes; no copy was found in play (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md), [EXP-2401](../experiments/EXP-2401-families-2a/) |
| R2-SESSION-940 | ROM2 (EN; RU in part): one packet can close at most 29 batches, so its one-byte count of end marks cannot wrap; no limit on the waiting list was found (Medium). Bytes and marks are taken strictly in the order of the list. | High / Medium | ● active (amended, branch candidate) | [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-941 | ROM2 (EN = RU) LOAD: at all 19 places read, the object behind a reference must be of the place's class or built on it, else archive error 6; a number past the list gives 5. An empty reference passes everywhere; a unit list then faults. | High / Medium | ● active (amended, branch candidate) | [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-938

EN `allods2.exe`. The routine with word runs, `L2.02973`, has one caller, the reader of a save `L2.00289`: it unpacks the document. The blocks of kills and explored cells use the byte runs of R2-ENGINE-1270 and R2-ENGINE-1271.

- **Room.** The first four bytes of the block give the number of words; twice that is taken from memory.
- **Runs.** A byte with bit 0x80 (`L2.16754`): its low 7 bits are a count, the next word is written that often. A byte without it (`L2.22735`): that many words are copied. So a run holds at most 127 words. A count of 0 writes nothing and is passed over.
- **End.** The loop goes on while the bytes used are below the packed length of the file. It compares nothing with the room and does not look into a run before it starts it. A run that begins inside the block and ends outside is read to its end, up to 254 bytes past the block.
- **Too few words.** The rest of the room is not cleared. The caller takes the head word as the length and gives the whole to the document reader.
- **A file cut short.** `L2.00289` reads the block and does not test how many bytes came. The missing bytes are what the memory held.
- **The writer of byte runs.** `L2.03621` takes as many bytes as the input has. Its output is 4 bytes of length plus one byte before each literal run of at most 126 (`L2.22736`). Input without repeats is therefore written past the end of the buffer: 25 bytes for the 2,560 kill counts. A row with many equal neighbours, such as zeros, is shorter and fits.

**Confidence.** High for the loops and the missing tests. Medium for the 25 bytes: they are reckoned from the run length, and such counts need more than play is likely to give.

**Unknown.** What the program does after an overrun. Run: EN original, a copy of an original save whose first run byte is raised by 1, load it; note whether it closes, shows a box or goes on.

**Amends.** R2-ENGINE-723: the unpacker it did not follow makes no test either.

**Builds on.** R2-SESSION-017, R2-ENGINE-723, R2-ENGINE-1270, R2-ENGINE-1271.

**Evidence.** [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md) question 5; `evidence/reads.tsv` 501 to 504; `evidence/twins.tsv`.

### R2-SESSION-939

EN `allods2.exe`. `evidence/messages.tsv` holds all classes with maker, length, copy, writer, reader and numbers.

| Length | Numbers found with it |
|---:|---|
| 1 | 0x05, 0x4a, 0x4b, 0x4c |
| 3 | 0x32 to 0x36, 0x38, 0x6a |
| 4 | 0x88 |
| 5 | 0x0e, 0x64, 0xb3, 0xc1; 0x6b; 0x72; 0x82; one more class, its number comes from an argument |
| 8 | 0x86, 0x8b |
| 9 | 0x04, 0x23, 0x39, 0x3a, 0x3b, 0x3e, 0x3f, 0x46, 0x48, 0xab, 0xb6; 0x7a |
| 11 | 0x22 |
| 19 | 0x87 |
| 45 | 0x02 |
| 159 | a class of three word lists; its maker `L2.22003` has no caller |

- **Sending and reading.** The base writes number and body in one piece of the class's length (`L2.02901`). The reader takes length less one after the number (`L2.20269`). Nothing on the line says how long a message is, so both sides must hold the same class for a number.
- **One object per class.** Every class but the 159-byte one has one object that lives as long as the program; the senders fill it again for each message. A maker clears only some fields, and the program-long object is made once: a field that a sender leaves alone goes out with the value of the message before.
- **Copies.** Slot +4 makes a copy. Ten fixed classes copy themselves with the whole body. The classes of 0x02, 0x22, the 3-byte and the 159-byte class and the one of the object orders (`L2.03033`) have the base's copy: a 1-byte message with the number and no body. The listings of `L2.22737..L2.11777` hold ten calls through a slot +4: one on the connection itself, nine in the unit routines. None takes a message.
- **The masked unit message.** Its number gives the width of its mask: 0x6e one byte, 0x6f two, 0x70 three, 0x6c four (`L2.22720`). The body length is the sum of the parts named by the bits, from the table at `L2.22738`: 2, 2, 5, 4, 3, 2, 1, 2, 4, 4, 4, 4, 4, 2, 2, 1, 2, 2, 2, 1, 5 for bits 0 to 20, then 5 for bit 24, 16 for bit 25, 8 for bit 29, 24 for bit 31, 0 for the other seven.

**Confidence.** High for the classes, lengths, copies and the mask. Medium for the numbers: they are the constants stored through a local pointer; a number passed as an argument is not listed. Medium that no message is copied in play. RU: the bodies are equal but for the class of texts (0x07, 0x0f, 0x91 and others), which was not compared further.

**Unknown.** Which field goes out unset. It needs each sender read against its class.

**Builds on.** R2-ENGINE-6122, R2-SESSION-530.

**Amended.** R2-SESSION-1011 names the fields that senders leave unset, among them those of 0x04, 0x07, 0x0f, 0x39, 0x3b, 0x3e, 0x48, 0x7a, 0xae and 0xb3. No receiver was found that reads one (Medium).

**Evidence.** [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md) question 6; `evidence/reads.tsv` 601 to 611; `evidence/messages.tsv`; `evidence/twins.tsv`.

**Amended.** R2-SESSION-1043: the search for copies of messages was widened to the whole program and found none either (Medium: calls through a stored address are outside it).

**Amended.** R2-SESSION-1036: the copies of the map part, the character file and the word list take their length from the new object, where it is not set.

**Amended.** [EXP-2401](../experiments/EXP-2401-families-2a/) adds the EN operations below (High for the listed paths). Except for the base copy, these constructors first call L2.12268, which clears bytes +4 through +9. Byte counts denote transfers between source and destination +9 through L2.04443. The other rows give additional initial values.

| EN entry | Role | EN reference site |
|---|---|---|
| L2.25817 | Set table L2.16383 directly and copy one byte at +9 | call L2.26312 |
| L2.26232 | Table L2.26313, zero word +0xa | call L2.26314 |
| L2.25812 | Table L2.26315, zero bytes +0xc/+0xd and words +0xe/+0x10, set word +0x12 to one | call L2.26316 |
| L2.25818 | Table L2.09471, L2.00024 gives 9 bytes | call L2.26317 |
| L2.26251 | Table L2.26203, zero dword +0xa | call L2.26318 |
| L2.26319 | Table L2.26203, L2.25754 gives 5 bytes | call L2.26320 |
| L2.26321 | Table L2.26206, L2.25755 gives 5 bytes | call L2.26322 |
| L2.26323 | Table L2.26324, L2.00025 gives 9 bytes | call L2.26325 |
| L2.26326 | Table L2.26208, L2.25756 gives 8 bytes | call L2.26327 |
| L2.26282 | Table L2.26210, zero byte +0xc | call L2.26328 |
| L2.26329 | Table L2.26210, L2.25757 gives 4 bytes | call L2.26330 |
| L2.26331 | Table L2.26212, L2.25758 gives 19 bytes | call L2.26332 |
| L2.26290 | Table L2.26333, zero word +0xc | call L2.26334 |
| L2.25821 | Table L2.26220, immediate 5 bytes | call L2.26335 |
| L2.25822 | Table L2.26222, immediate 5 bytes | call L2.26336 |

### R2-SESSION-940

EN `allods2.exe`.

- **The count.** Header byte +7 of a packet, record byte +0xf. It rises by 1 after a message 0x64 is written (`L2.00871`, `L2.21999`, `L2.22739`; the sender at `L2.22740` marks in the same way. The RU twin of `L2.00871` differs and was not read) and falls by 1 when one is used (`L2.22000`, `L2.22741`).
- **Why it cannot wrap.** Message 0x64 belongs to one class only and has 5 bytes (R2-SESSION-939). A packet has room for 142 (`L2.21997`, R2-ENGINE-6122). So 28 whole marks fit, and one more may end in the packet that began in the one before. 255 would be needed.
- **A mark parted between two packets** counts for the second, where its last byte lies.
- **The waiting list.** The sum over all waiting packets is a 32-bit number (`L2.16377`). No routine read here refuses a packet because many wait.
- **Order of use.** `L2.16378` takes bytes from the first packet of the list until its rest is used (`L2.22742`: bytes held less bytes read), frees it and goes on with the next. A mark is taken from the first packet whose count is not 0. No number of a packet is compared.

**Confidence.** High for the bound and the order: the bound follows from the length of the class and the room of the packet, both read as constants. Medium that nothing limits the waiting list.

**Unknown.** Actual line delay with packet loss.

**Builds on.** R2-ENGINE-6122, R2-SESSION-939.

**Amended.** EN default DirectPlay TCP/IP gives up above 16000 ms packet age or above 65536 waiting bytes. A positive stamp between ticks takes 15..30 further ticks to remove the player if the clock advances. [Static case 40](../experiments/EXP-2407-runs-2c/EXP-2407.md#q40) (Medium / Unknown).

**Evidence.** [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md) question 7; `evidence/reads.tsv` 701 to 704; `evidence/twins.tsv`.

### R2-SESSION-941

EN `allods2.exe`. One read `L2.03455` does the test. `evidence/classrefs.tsv` lists its calls: 28 classes of the game have a reader of their own, ten of them are used.

| Class the place asks for | Readers' calls | Also accepted there |
|---|---:|---|
| Unit | 2 | Humanoid, Human |
| Building | 1 | Shop, Inn, Outpost, Pointer |
| Item | 5 | Armor, Shield, Weapon |
| SpellEffect | 2 | PointEffect, AreaEffect, SpellTransport |
| Effect | 3 | Effect_DirectDamage |
| Spell | 2 | none |
| Player, Sack, AreaEffect, VirtualCaster | 1 each | none |

- **The test is not finer than the class.** The two hand places of a unit (`L2.22743`, `L2.22744`) ask for an Item. A save with an armour in the weapon's place passes.
- **Other errors.** 7 when the class's version in the file is not the program's (1 for all of these).
- **An empty reference** has the number 0 and gives the empty pointer without an error, whatever the class. The eight lists that take single objects add it without a test. The unit list of a group (`L2.04535`) reads the unit's field +0x70 at once: LOAD faults there. The other lists fault, if at all, when something walks them.
- **Numbers instead of references.** Links such as target and owner are kept as numbers and turned back after LOAD by a table. A number that the table lacks becomes 0 in `L2.03458`, `L2.15219` and `L2.15220`. In `L2.03186`, the field +8 of an object's place record, it stays as it was: a number of the saving run used as an address.

**Confidence.** High for the test, the classes, the errors and the empty reference. RU has the same ten classes with the same number of calls; its class test is read by R2-ENGINE-5290. Medium for what a place with an empty pointer or an old number leads to: the users were not followed.

**Unknown.** What the player sees after archive errors 5, 6 and 7: the run of R2-ENGINE-5290.

**Builds on.** R2-ENGINE-207, R2-ENGINE-5290.

**Amended.** R2-ENGINE-6880: errors 5, 6 and 7 are caught inside the LOAD, which returns 1; the menu's way does not look at it and goes on to the join.

**Evidence.** [EXP-2378](../experiments/EXP-2378-unread-world-2b/EXP-2378.md) question 9; `evidence/reads.tsv` 901 to 904; `evidence/classrefs.tsv`; `evidence/twins.tsv`.

**Amended.** [EXP-2408 Q26](../experiments/EXP-2408-runs-2d/EXP-2408.md#q26). EN, High for the menu caller. Errors 5 to 7 return 1 into a path that proceeds to join with partially read state. No chooser, rollback or exit is selected by that catch. Medium for later play because failure depends on what was read before the error.

## Place and order of the REG section in original saves (EXP-2372)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-900 | ROM2: in 25 original saves the REG section starts right after the 256-byte label. Root children stand in name order; no section is flagged as sorted, three are out of it. A town save holds 22 records, a mission save 28, one of them 45. | High / Medium | ● active (amended, branch candidate) | [EXP-2372](../experiments/EXP-2372-rom2-runs-3/EXP-2372.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-900

Population: the 25 files of the sets 1 to 3 of `experiments/EXP-2341-rom2-saves-1/evidence/data/save-inputs.tsv`, written by the GOG original: 11 of towns, 14 of missions.

- **Place.** In all 25 the magic 0x31415926 stands once, 256 bytes after `blobEnd`. So the order is header, encoded document, label, REG section, then 4,540 to 4,708 bytes for the pairs, the Scenario record and the nine blocks (R2-SESSION-283).
- **Root, town:** `Character`, `CurrentState`, `GameOptions`, `Inventory`, `Objects`, `SpellBook`, `View`; 22 records.
- **Root, mission:** the same with `Fog` after `CurrentState` and `Projectiles` after `Objects`; 28 records. One file, set1/game0006, holds 45: a `Prj16` with 16 entries stands between `Objects` and `Projectiles`.
- **Entries as stored:** `Character` Name; `CurrentState` InBattle; `Fog` FirstState, Data; `GameOptions` Wimpy, ShowHP, FlyingHP, Formation, Speed, ShowTimeFlow; `Inventory` IsOpen; `Objects` Selection; `Projectiles` FreeIndex, IDs; `SpellBook` IsOpen, Pressed, Shortcuts; `View` X, Y.
- **Sorting.** The header flags are 0x11 in all 25: the root is marked as sorted. No section carries bit 0x10. `GameOptions` in all 25, `Fog` in the 14 and `Prj16` are out of name order. The other sections agree with name order by their few names.
- This is what the walk of R2-ENGINE-2480 gives: it sorts the root and then looks at one record, the first child of the first section, here the leaf `Character/Name`.

**Confidence.** High for the 25 files. Medium that every original save has this order: it rests on R2-ENGINE-2480 and on key sets seen here. No file holds an `Objects/Group0..9`, so their place is not seen.

**Unknown.** The place of `Group0..9`. Run: number a unit, save, read the file.

**Builds on.** R2-ENGINE-2480, R2-ENGINE-2462, R2-SESSION-283, R2-SESSION-285.

**Evidence.** [EXP-2372](../experiments/EXP-2372-rom2-runs-3/EXP-2372.md) question 21; `regorder.py`; `evidence/data/regplace.tsv`, `evidence/data/regentries.tsv`.

**Amended.** [EXP-2408 Q9](../experiments/EXP-2408-runs-2d/EXP-2408.md#q9). EN, High for writer order under Objects. Selection comes first, then nonempty Group0 through Group9 in digit order. Medium for the same order on disk because the observed sort stops outside Objects and insertion order is assumed.

## Second-game wanted player number in the character file (EXP-2374)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-910 | ROM2 (EN; RU by comparison): the next join asks for byte A +0x30 of the player's own `.a2c`. The server's loader never reads it and no client routine stores the given number (Medium: a keeping server in the same folder overwrites the file). | High / Medium | ● active (branch candidate) | [EXP-2374](../experiments/EXP-2374-last-reads-2/EXP-2374.md) |

### R2-SESSION-910

EN `allods2.exe`.

**The way of the number.**

| Step | Place |
|---|---|
| own file, A +0x30 | client loader `L2.01814` stores it at list object +0x88 (`L2.22403`), which is app +0x4d8 |
| join record type 2 | byte 1 of dword +0x12 is that word (`L2.22404`) |
| server | the join `L2.00197` takes it as the wanted number, 0 means the lowest free one of 1 to 15 (R2-ENGINE-773) |

- **The server's file.** The server writer stores the given number in A +0x30 (R2-SESSION-514). The server loader `L2.01818` does not read the byte. A server file therefore has no effect on a later number.
- **Writers of the client word.** The loader, the `:N` suffix of a name (1 to 16, else 0; list page `L2.22405`, New Character `L2.21381`) and a clear (`L2.22406`). A search of the displacements 0x88 and 0x4d8 and of the immediate 0x4d8 shows no store of a received number.
- **Client writes.** All three writers of the own file put the word back as it was read. So the own file keeps the number of its `:N` suffix, or 0.

**One folder for both.** A server that keeps characters (Session +0x1a8 = 0, a box of the server-only page) writes the file `%u%u.a2c` into its current folder. The own file has the same name. If a client on the same machine uses that folder, the server's file takes the place of the own one, and the next join asks for the server's number (Medium: composed, no run). A usual host has +0x1a8 = 1 and writes no such file.

**RU.** The loader differs by field offsets and by one added block that tests list object +0x64; the full write and the write at Esc differ by offsets and one added test; the server loader is equal. The RU join record takes the byte from app +0x4f0.

**Confidence.** High for the reads, the writers and the server loader. Medium for the case of one folder.

**Amends.** R2-SESSION-514 (the use of A +0x30 after a client load).

**Builds on.** R2-ENGINE-773, R2-ENGINE-1841, R2-ENGINE-2630, R2-ENGINE-2633, R2-ENGINE-5285, R2-ENGINE-6114.

**Evidence.** [EXP-2374](../experiments/EXP-2374-last-reads-2/EXP-2374.md) question 4; `evidence/reads.tsv` 401 to 410, `evidence/pairs.tsv`.

## Mission save fields and their restore (EXP-2238)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-560 | ROM2 Session +0xa728..+0xa8b7, +0xa48 and +0xa49: the EN sweep's byte operands are zero stores and the archive transfer; the 400-byte block's three sites (RU too) are init and the archive. | High / Medium / Unknown | ● active (amended) | [EXP-2238](../experiments/EXP-2238-rom2-save-mission/EXP-2238.md) |
| R2-SESSION-561 | Each pass of EN turn routine L2.00503 adds 1 to register 999 through the script tick and 1 to Session +0xa4c, with no test around either add (the tests are +0xbbe8 for the terrain recount and the group loop's end). | High / Medium | ● active (amended) | [EXP-2238](../experiments/EXP-2238-rom2-save-mission/EXP-2238.md) |
| R2-SESSION-562 | EN Player preference mask [+0x34]+0x20: one store through that load in the sweep, L2.08856, writing message byte +0xe; the RU constructor gives 0xff and the archive read replaces the 0x24-byte block. | High / Medium / Unknown | ● active (amended) | [EXP-2238](../experiments/EXP-2238-rom2-save-mission/EXP-2238.md) |
| R2-SESSION-563 | Outpost slot 1 makes two direct calls in EN and RU, a destructor shape, and no direct archive call; the RU map Inn's slot +8 is Building Serialize itself, so neither class transfers own fields through these slots. | High / Medium / Unknown | ● active (amended) | [EXP-2238](../experiments/EXP-2238-rom2-save-mission/EXP-2238.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-560

EN `allods2.exe`. The sweep of `probe.py` decodes the executable sections by frame chunks and keeps every displacement or
immediate in the range (`evidence/native/01/sweep-a728.txt`, `sweep-a48.txt`).

- Range 0xa725..0xa8b7: three sites, `L2.04197` (init, R2-ENGINE-760), `L2.11354` and `L2.11355` (serializer `L2.01736`).
  RU has three, `L2.11356`, `L2.11357`, `L2.11358` (`evidence/native/02/sweep-a728.txt`).
- Byte-width operands at +0xa48 and +0xa49: seven stores of 0 (`L2.04204`, `L2.04205`, `L2.04206`, `L2.04207`, `L2.04208`,
  `L2.04209`, `L2.04210`) and two loads in the serializer (`L2.11359`, `L2.11360`); the serializer also takes the two
  addresses at `L2.04445` and `L2.04446`. `L2.04210` lies in `L2.04213`, which no scan references (R2-SESSION-561).
- The other +0xa48 rows of the sweep are dword operands, and one address add at `L2.04244`, in chunks outside
  `L2.11361..L2.11362`. R2-ENGINE-762 places the dword rows in +0xa44..+0xa5f in unit routines (`L2.04251`,
  `L2.04253`, `L2.04257..L2.04258`, acting on the killer's owner and the owner's hero) and in the character-file loader
  (`L2.04249..L2.04250`), not on the Session; those rows are not traced here.

**Confidence.** High for the rows and for the three-site result inside the sweep. Medium that no other instruction reads or
changes the fields: a computed pointer, an indexed access whose base lies outside the range and a block copy of the Session
carry no such displacement, and the base registers of the dword rows were not traced.

**Unknown.** The meaning of the fields. Run: load game0010 in EN `allods2.exe` with read and write watches on Session
+0xa48..+0xa49 and +0xa728..+0xa8b7 through five minutes of mission 10 and a save; compare the saved bytes.

**Amends.** R2-ENGINE-760 (EN byte-width operands at +0xa48 and +0xa49 lie only in its named sites). Uses R2-SESSION-019,
R2-SESSION-312 and R2-ENGINE-762.

**Evidence.** [EXP-2238](../experiments/EXP-2238-rom2-save-mission/EXP-2238.md) question 1.

**Amended.** R2-ENGINE-5229 extends the sweep to every displacement of the 400-byte span and to RU `a2server.exe`: three operands per program.

### R2-SESSION-561

EN `allods2.exe`, window `L2.00503` to its `ret` (`evidence/native/03/code-L2.00503.txt`).

- `L2.11266` compares Session +0xbbe8 with 0; `L2.11267` `jne` skips the recount `R2.0097` and lands at `L2.11363`, before
  the tick call `L2.03285`. The tick's first statements add 1 to +0xd720 (`L2.03649`, `L2.03650`): this rests on R2-ENGINE-1451
and R2-SESSION-265; no window of this experiment covers the tick body.
- The group loop (`L2.11364`..`L2.11365`) follows, then `L2.04211`..`L2.04212` adds 1 to +0xa4c. The statistics test
  (`L2.11366`, `je` at `L2.11367`) comes after that add; it guards the division by +0xa4c at `L2.11368`.
- `L2.03284` and `L2.00503` have one reference each (`evidence/native/01/refs-L2.03284.txt`, `refs-L2.00503.txt`).
  `L2.04213` (the other +0xa4c adder) and `L2.04216` (the other divisor) have none in those forms. R2-ENGINE-1072 and
  R2-ENGINE-1078 add runtime counts of the EN original: 0 hits at `L2.04213` in one launch of save game0001 and one of game0006
  (mission 10, bounded spans, one hero each); they say nothing about other missions or RU.
- The sweep of 0xd71d..0xd723 finds the init store `L2.03647` and the tick's two operands.

Between two saves both fields grow by the number of passes of `L2.00503`.

**Confidence.** High for the order and the branches in the window. Medium that these are the only changes in play: the
reference scan covers E8 and E9 rel32 in the executable sections and the address as a dword in every section, not a computed
call; instants write registers by index (R2-SESSION-313).

**Unknown.** Run: EN `allods2.exe`, load game0010, write watches on both fields for twenty turns, save; compare the deltas.

**Amends.** R2-ENGINE-760 (`L2.04213` and `L2.04216` have no E9 or data reference either). Uses R2-SESSION-265, R2-ENGINE-936,
R2-ENGINE-1072, R2-ENGINE-1078, R2-ENGINE-1451.

**Evidence.** [EXP-2238](../experiments/EXP-2238-rom2-save-mission/EXP-2238.md) question 2.

**Amended.** R2-ENGINE-4492: its 'statistics test' `L2.11366` is the test of dword `+0` of the block at `[[L2.00805]+0x170]`
(Alt+D by R2-ENGINE-304, name Medium); it guards the formatted line and the `L2.00513` send as well as the division.

### R2-SESSION-562

EN `allods2.exe`. `evidence/native/03/pairs-prefs20.txt` lists every +0x20 operand within four instructions of a load of
[reg+0x34] (RU: `evidence/native/04/pairs-prefs20.txt`). The only store through such a load in EN is `L2.08856` in the
`L2.00171` body: it loads [Player+0x34] (`L2.11369`), message byte +0xe (`L2.11370`) and stores it. The RU list has one such store, `L2.06073`. The pair scan is the form `mov r32, [reg+0x34]` followed by a +0x20 operand within four instructions; the base register of the
+0x20 operand is not checked against the loaded one. Unclassified rows of the list: `lea [reg+0x20]` at EN `L2.11371`,
`L2.11372`, `L2.11373` and RU `L2.11374`, `L2.11375`, `L2.11376`, and a dword read at EN `L2.11377` / RU `L2.11378`. The
readers include the tests with 4 and other bits in `L2.11379` and `L2.05315` (`and` `L2.11380`).

The archive transfers the 0x24-byte block once per Player (EN `L2.01536`, one caller `L2.11381`; R2-SESSION-152 for RU). With
no later message the mask at the first command is the saved byte; a processed message arm replaces it with its byte +0xe.

**Confidence.** High for the store and the one call site. Medium that nothing else writes the byte: a store through a saved
pointer, and an access with more than four instructions between the load and the store, are outside the list; the unclassified
rows above are not traced; the EN constructor is R2-SESSION-152's RU reading. R2-ENGINE-1894 is the wider bound: a whole-`.text`
census of byte-width stores to +0x20 (17 in each root, `L2.08856` / RU `L2.06073` among them), whose `add`, `lea` and dword
rows it leaves mostly unread.

**Unknown.** Whether the client sends that message between LOAD and the first command. Run: EN `allods2.exe`, save with
auto-casting set one way, set it the other way in the options, load the save and watch [Player+0x34]+0x20 to the first order.

**Amends.** R2-SESSION-152 (the later writer). Uses R2-ENGINE-677, R2-ENGINE-324, R2-ENGINE-1894, R2-SESSION-164.

**Evidence.** [EXP-2238](../experiments/EXP-2238-rom2-save-mission/EXP-2238.md) question 7.

**Amended.** R2-ENGINE-5280: a mission LOAD sends the message at L2.11419, before the first command; a town LOAD has no direct send (Medium).

### R2-SESSION-563

EN `L2.08604` calls `L2.11382` then `L2.07016`; RU `L2.08607` calls `L2.11383` then `L2.03290` (`evidence/native/03/code-L2.08604.txt`,
`04/code-L2.08607.txt`). RU `L2.08607` is referenced only by its vtable entry. The RU Inn vtable `L2.02544` has slot +8 =
`L2.02582` (`evidence/native/04/slots-L2.02544.txt`), the Building Serialize of R2-ENGINE-2372, with no Inn override.
RU Outpost Serialize calls the Building one only (R2-SESSION-502).

A loaded Outpost therefore has what its class-record construction gives (R2-SESSION-503); Outpost members, templates, group
number, reload and countdown are not carried by slots 1 and 2, nor are Inn offers by slot 2.

**Confidence.** High for the slot values and the two bodies' calls. Medium for the whole save: the virtual calls inside
Building Serialize and the destructor callees were not read, and the global quest list is not covered.

**Unknown.** Indirect RU quest persistence outside the world archive paths read.

**Amends.** R2-SESSION-502 (slot 1). Uses R2-ENGINE-2372, R2-SESSION-503, R2-ENGINE-1820.

**Amended.** RU map Inn contracts should not survive a fresh process. Even a written world lacks the accepted entry needed for payment on the paths read. [Static case 36](../experiments/EXP-2407-runs-2c/EXP-2407.md#q36) (Medium).

**Evidence.** [EXP-2238](../experiments/EXP-2238-rom2-save-mission/EXP-2238.md) question 9.

**Amended.** R2-ENGINE-4317 reads `L2.07016` in EN, which this card read as the memory release by call shape: it passes its argument to `L2.07040` and returns with `ret 4`; `L2.07040` stays unread.

**Amended.** R2-ENGINE-5193 (EN): the global quest list is not written either (Medium: virtual calls in the
serializers).

## Hall of Fame counters in the SAV pair record

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-384 | The ROM2 SAV pair record is written by the Hall object (EN L2.00382 read, RU masked equal); its two final u32 are Hall+4 then Hall+8. Reader tail per R2-SESSION-035. | High / Medium | ● active (branch candidate) | [EXP-2148](../experiments/EXP-2148-rom2-fame-score/) |
| R2-SESSION-390 | The measured hero+0x110 value 62653614 occurs once as a dword in game0055 (file offset 0x2010) and once in game0054 (0x200f); no block or field coordinate is established; a number match only. | Medium | ● active (branch candidate) | [EXP-2150](../experiments/EXP-2150-rom2-fame-run/) |

### R2-SESSION-384

EN `L2.00382` writes the pair list and then Hall +4 and Hall +8 (dwords, that order); `L2.00383` reads them in
that order (R2-SESSION-035 at its grade; the committed window ends at `L2.06115`, before that tail). Both are
methods of the Hall object at application +0x598 (EN). The pair helpers `L2.06116` and `L2.06117` transfer a
row's +0 and +4 (R2-SESSION-035). Call sites: `L2.04490` (the save writer) and `L2.04493`, `L2.04494` (the
two LOAD arms). RU body at `R2.0182` is masked equal over 90 instructions.

Measured in the tail (grammar search to EOF, one match per file; values only): `game0054` (0, 15), `game0055`
(0, 19), rom2-gog-original `game0000`, `game0003`, `game9999` (0, 0).

**Confidence.** High for the writer body and field order in EN and the RU masked writer body; the reader's tail
is R2-SESSION-035's, not re-read here.
Medium for the fields' role beyond this and for the two RU LOAD sites (not read in RU). What the reader
does on a short file is Unknown (the file object's read path was not traced for end of file).

**Amends.** R2-SESSION-035: the two final u32 are named; R2-SESSION-076's "two zero suffix DWORDs" are these fields.

**Evidence.** EXP-2148 evidence/generated/win/en-ser-L2.00382.lst, ru-ser-guess-R2.0182.lst, en-site-L2.06118.lst,
en-site-L2.06119.lst, en-site-L2.06120.lst; evidence/run-values.txt.

### R2-SESSION-390

The dword 62653614, the value of hero+0x110 read from the process in the EN run of R2-ENGINE-1089, occurs exactly once in `game0055` (188046 bytes, file offset `0x2010`) and exactly once in `game0054` (181378 bytes, offset `0x200f`), by byte search of the whole files at every byte alignment. The block and field that contain the two matches are not identified; a matching number is the only link.

**Confidence.** Medium: number equality, one place per file. Unknown whether it is the field the run read, and the block coordinate.

**Evidence.** EXP-2150 evidence/run-values.tsv; RESULTS.md.

## Transports and sockets

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-001 | Both binaries import the whole `WSOCK32.DLL` surface by ordinal; a decompiler-independent byte scan finds the same complete call-site population as the reference tool, plus one site the tool missed. | High | ● active | [EXP-2002](../experiments/EXP-2002-session-model/) |
| R2-SESSION-002 | DirectPlay is a second, live transport: `a2server.exe` instantiates it through COM and one selector field routes `StartServer` and `Connect` between the socket path and a 12-method wrapper. | High | ● active | [EXP-2002](../experiments/EXP-2002-session-model/) |

### R2-SESSION-001

Both `allods2.exe` and `a2server.exe` import the entire `WSOCK32.DLL` surface by ordinal, not by name; a decompiler-independent byte scan finds the same complete call-site population as the decompiler-reference tool, plus one call site the reference tool missed. `tools/ordxref` reads `IMAGE_ORDINAL_FLAG` directly from every `FirstThunk`/`OriginalFirstThunk` entry: `allods2.exe` has 23 `WSOCK32.DLL` slots, `a2server.exe` has 19, and in both binaries all of them are by-ordinal, none by name (`evidence/allods2-wsock32-ordinals.tsv`, `evidence/a2server-wsock32-ordinals.tsv`; the already-committed `evidence/{allods2,a2server}.exe.pescan.tsv` show the same import rows independently). The ordinal-to-name label on each row (`socket`, `connect`, `recv`, …) is Ghidra's own bundled WSOCK32 ordinal database, not re-derived by this experiment; only the ordinal-vs-name fact itself is read byte-level with no decompiler involved. A separate brute-force scan of every `0xE8` (near CALL) opcode in every executable section, matched against the thunk stubs found above, finds a complete, fully-attributed call-site population in both binaries (0 unattributed): `allods2.exe` 50 call sites across 17 owner functions, `a2server.exe` 35 call sites across 12 owner functions (`evidence/{allods2,a2server}-wsock32-callsites.tsv`). Reconstructing the pairing by address order and by which WSOCK32 functions and call counts each owner has, all 12 of `a2server.exe`'s owners map one-to-one onto 12 of `allods2.exe`'s 17 (identical membership and count, e.g. both binaries' listen-setup function calls `socket`+`ioctlsocket`+`bind`+`listen`, exactly 4 sites, and both binaries' connect-setup function calls `socket`+`bind`+`connect`, exactly 3 sites — confirmed by direct decompilation of `allods2.exe R2.0124`/`a2server.exe R2.0125` and `R2.0126`/`R2.0127`, structurally identical bodies). `allods2.exe`'s remaining 5 owners are a client-only module absent from `a2server.exe`: `R2.0128` (a second, separate `WSAStartup` call site), `R2.0129` (`closesocket`+`WSACleanup`), `R2.0130` (`closesocket`, `socket(2,3,1)` — `AF_INET`/`SOCK_RAW`/`IPPROTO_ICMP`, a raw socket, confirmed by direct decompilation —, `setsockopt`×2, `gethostbyname`, `inet_addr`, `inet_ntoa`), `R2.0131` (`sendto`, `recvfrom`, `WSAGetLastError`×2), and `R2.0020` (one more `WSAStartup` call site). `R2.0020`'s call site is present in the byte scan and absent from the decompiler-reference tool's own output (`evidence/allods2-wsock32.txt` lists only `R2.0128` and `R2.0132` as `WSAStartup` owners); this experiment found no `WSACleanup` call site attributed to `R2.0020` anywhere in the image, so it does not confirm a paired `WSAStartup`/`WSACleanup` for that function, only the one `WSAStartup` site. The session/listen socket itself is `socket(2,1,6)` (`AF_INET`/`SOCK_STREAM`/`IPPROTO_TCP`) in both binaries, read directly from the two structurally identical listen-setup functions above

**Confidence.** High (two independent instruments — a decompiler-reference tool and a raw byte scan that never resolves a function boundary — agree on a complete, zero-unattributed population in both binaries; this directly rules out H1b, "imported by name": no by-name thunk exists, and rules out H1d, a `WS2_32.DLL`/Winsock 2 alternative: no such import exists in either table. This corrects this row's own prior text, which stated the opposite — "imported by name only" — an error, not a hypothesis)

### R2-SESSION-002

DirectPlay is a second, live transport selected at runtime, not dead vocabulary: `a2server.exe` instantiates it through COM, and the same selector field routes both `StartServer` and `Connect` between the socket path and a 12-method DirectPlay wrapper. `a2server.exe R2.0133` calls `ole32.dll!CoCreateInstance` twice (retrying with a fallback interface id on failure), storing the resulting interface pointer at `this+0x5c4`; the three 16-byte operands read as raw GUIDs, not decoded against any external name table, are `{D1EB6D20-8923-11D0-9D97-00A0C90A43CB}` (class id argument), `{0AB1C531-4745-11D1-A7A1-0000F803ABFC}` (first interface id) and `{133EFE41-32DC-11D0-9CFB-00A0C90A43CB}` (fallback interface id) (`evidence/a2server-directplay-guids.txt`). Neither import table needs a dedicated DirectPlay module for this to be real: COM instantiates by class id through the already-imported `OLE32.DLL`, so the prior text's "neither import table names a DirectPlay-specific module" was not, by itself, evidence the code was unreachable — that reading is retracted. A named driver class `CLlDriver` carries exactly 13 distinct `CLlDriver::`-prefixed method-name strings (32 literal occurrences total) resolving to exactly 12 distinct owner functions in both binaries alike — `StartServerDP` and `StartServerDp` are two log strings inside the same one function, not two methods (`evidence/{allods2,a2server}-clldriver-methods.txt`; every corresponding string pair carries the identical hash across binaries). A cruder raw-substring count agrees and adds cross-binary symmetry this structured count does not by itself show: the bare literal `CLlDriver` occurs 38 times and `DirectPlay` 13 times in each binary's string table, identically in `allods2.exe` and `a2server.exe` (`evidence/{allods2,a2server}-hat-strings/STRXREF_SUMMARY.md`, independently recounted this pass). Two of those methods, `StartServer` (`a2server.exe R2.0134`) and `Connect` (`R2.0135`), each read the same `this`-relative field, `+0x4f0`, and branch on it: `==4` calls the socket-path helper (`R2.0125` / `R2.0127`, `R2-SESSION-001`'s listen/connect functions), any other value calls the `*Dp` (DirectPlay) counterpart (`R2.0136` / `R2.0137`) — read directly from both functions' decompilation, not inferred. `StartServerDp` (`R2.0136`) calls the DirectPlay object's own vtable at slots `+0x38`, `+0x60` and `+0x18` (capability query, session/player setup, then a create-with-event call); `HandleMessageDp` (`R2.0138`) calls a fourth slot, `+0x68`, in a send-retry loop that sleeps and retries while the call returns one specific error code — a slot the prior pass's finding did not name. `srv.cfg`'s shipped `Protocol=WSOCK_TCPIP` (`R2-SESSION-008`) selects the socket path for this lawful install; DirectPlay is the code the selector does not choose here, not code with no path to run at all

**Confidence.** High (the CLlDriver method population, the selector field and its two independent call sites, and the CoCreateInstance call are all read directly from decompiled bodies in both binaries where population claims are made; this rules out H1c/H2's "DirectPlay is unreachable/vestigial" reading — a real runtime selector routes to it from at least two call sites, on a real COM object)

## Message surface

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-003 | The 8-byte wire header has four fixed fields (payload length, codec selector, codec input size, passthrough byte) read identically in both binaries; the 150-byte bound is the 142-byte cap plus the header. | High | ✔ promoted | [EXP-2002](../experiments/EXP-2002-session-model/) |
| R2-SESSION-004 | The receive path ends in a bounded record queue gated by the codec-selector byte, not an opcode dispatcher; its six-field queue state sits at a different offset than previously stated. | High / Unknown | ● active | [EXP-2002](../experiments/EXP-2002-session-model/) |
| R2-SESSION-005 | `allods2.exe`'s inbound path applies the same XOR transform against the same key table at the same structural position as `a2server.exe`; the call site's arithmetic does not match the earlier +8/-8 reading. | High / Unknown | ● active (amended) | [EXP-2002](../experiments/EXP-2002-session-model/) |

### R2-SESSION-003

The 8-byte wire header has four fields at fixed offsets — payload length, codec selector, codec input size, and a passthrough byte — read identically (once each transport's own record-copy displacement is accounted for) in both binaries, and a fifth bound the prior pass treated as a separate constant is the same 142-byte cap expressed in different units. Relative to the header's own start: `+0` is a `u16` payload length, valid observed range 1..142 (0 or ≥143 ends the receive loop, `R2-SESSION-004`); `+4` is a `u8` codec selector (`0` skips decoding entirely — the branch `R2-SESSION-004` gates on); `+5` is a `u16` codec input size, passed as the decoder's own input-length argument; `+7` is a `u8` passthrough byte the decoder never reads, copied verbatim into the post-decode record. `a2server.exe`'s `CBufferManager::ReceiveData` (`R2.0139`) reads these at record-buffer offsets `+0xc`/`+0xd`/`+0xf` (the wire header is copied to `record+8` earlier in the same receive loop, `R2.0140`, so `record+8+4=+0xc` etc.); `allods2.exe`'s counterpart (`R2.0141`) reads the same four fields at header-relative `+4`/`+5`/`+7` directly, through its own record-pointer convention — both readings independently confirmed by decompilation, not assumed to agree because the functions share source. The 142/143 payload-length bound is read from `a2server.exe R2.0140`'s own receive-loop continuation test (continues while accumulated header bytes `<8`, or the payload-length field is both nonzero and `<0x8f`; stops otherwise) and separately from `R2.0142`'s own decoder call, which both takes `0x8e` (142) as a bound argument and has its return value checked against `0x8e` again after the call. `a2server.exe`'s DirectPlay message handler (`HandleMessageDp`, `R2.0138`) bounds its own total message length to `7 < len < 0x97`, i.e. 8..150 — this is not a fifth, independent constant: 150 = 142 (the same payload cap) + 8 (the header this transport has not yet split off), the same bound restated in total-message units instead of payload-only units. `R2.0143` (`allods2.exe`) and `R2.0140` (`a2server.exe`) are the same source function compiled twice, not two independently designed implementations; the prior pass's "four independent call sites in two independently compiled binaries" framing is dropped as a coincidence argument, since shared source is the simpler explanation for shared constants

**Confidence.** High (the field layout is read directly at both transports' copy points in both binaries, and the 142-vs-150 relationship is arithmetic, not a coincidence needing an independence argument; N4's own census sweep, unchanged by this pass, found the immediate 142 in only 10 of 8,413 and 10 of 8,928 functions respectively — about 0.12% each — which is the discriminator against "an unrelated buffer-size constant that happens to recur")

### R2-SESSION-004

The function immediately reachable at the end of the receive path in both binaries is a bounded record queue gated by the codec-selector byte, not an opcode dispatcher; its six-field queue state sits at a different offset than previously stated, independently and repeatedly confirmed from both the enqueue and dequeue bodies. `a2server.exe`'s `R2.0139` and `allods2.exe`'s `R2.0141` are both self-identified by the literal ASCII string `CBufferManager::ReceiveData` (one xref each). Both test the `+4` codec-selector byte (`R2-SESSION-003`) as a 2-arm branch — decode when nonzero, skip straight to enqueue when zero — the branch a prior pass recorded, then withdrew as unreproduced (`HYPOTHESES.md`); this pass finds it at exactly this position in both binaries, gating a codec decision, not a message-type opcode, so the withdrawal itself was the error. Both reject an oversized record (`R2-SESSION-003`) and otherwise hand it to a free-list-backed queue. Reading `a2server.exe R2.0139` (enqueue) and `R2.0144` (dequeue) directly and repeatedly, the six queue fields sit at `this+0x268` (head), `+0x26c` (tail), `+0x270` (count), `+0x274` (free-list head), `+0x278` (block-allocator base) and `+0x27c` (block-allocator capacity), immediately followed with no gap by the critical section at `+0x280` — both functions agree with each other and with themselves on every read. This experiment's brief and its confidence review both name `this+0x264` for the same six fields; this pass finds no reference to `+0x264` in either function and cannot reconcile the two numbers — it publishes the directly-read `+0x268` and records the discrepancy as unresolved, not silently adopting either source. The dequeue function has exactly ten distinct caller functions in each binary, seventeen call sites each, zero unattributed (`evidence/{a2server,allods2}-dequeue-callers.txt`) — this specific count from the prior pass reproduces exactly. Neither enqueue nor dequeue function reads or branches on a message-type/opcode field

**Confidence.** High for the enqueue-not-dispatch shape, the codec-selector 2-arm branch (resolving `HYPOTHESES.md`'s withdrawal), and the ten-callers-each count, all read directly and repeatedly in this pass / the `+0x268` field range is High-confidence as this pass's own reading but is an explicitly flagged, unreconciled discrepancy against the brief's and review's `+0x264` / Unknown, unchanged, for where or whether a message-type dispatch happens downstream of the queue

### R2-SESSION-005

`allods2.exe`'s client-side inbound path applies the same XOR transform, against the same key table, at the same structural position, as `a2server.exe`'s server-side path; the one call site's own arithmetic does not match the buffer-plus-eight/length-minus-eight reading this experiment's own review gives it. `allods2.exe R2.0145` and `a2server.exe R2.0146` are byte-identical (byteLen 122, instrCount 42, matching `mnemHash`/`normHash`, matching small-immediate operands `16,12,80,8`) — the same source function compiled into both binaries. Both XOR the record in chunks of up to 80 bytes, restarting the key at its own first byte for every chunk, against an 80-byte table: `a2server.exe`'s table is at file offset `0x234968` (VA `L2.00363`, `.data`), `allods2.exe`'s is at file offset `0x201230` (VA `L2.00364`, `.data`) — different addresses, identical content, sha256 `04863743fcdaac1cdb18a121608be367a3f8b3e06c35c1eeecd0c5e466a33c8d` for both (`evidence/xor-key-crossbinary.txt`, address-independent hashing; independently re-verified by a direct read of both file offsets). `R2.0145` has exactly two callers in `allods2.exe`: `R2.0147` (`CLlDriver::SendData`) and `R2.0143` at call site `L2.00365` — the same receive loop `R2-SESSION-003`/`R2-SESSION-004` already read, immediately before the call into `ReceiveData`, mirroring `R2.0146`'s two callers in `a2server.exe` (`R2.0148`/`SendData`, and `R2.0140`'s receive loop, immediately before its own `ReceiveData` call). This experiment's own confidence review reads that call site as passing "the buffer advanced by eight and the length reduced by eight." Ghidra's decompiler did not surface it either way (`R2.0145();`, no visible operands), so this pass read the raw instructions directly instead (`evidence/allods2-xorcall-disasm.txt`, `tools/ghidra/DisasmFn.java`). The call passes exactly two 4-byte arguments (the stack pointer is raised by 8 immediately after the call, which confirms a 2-dword cdecl cleanup). One is unambiguously a pointer: `rec+16` — pure address arithmetic, no dereference — from a one-line accessor `R2.0149` (`this+8`), compounded by the call site's own addition of 8 to the accessor result, where `rec` is this function's own `[+0x26c]` field. The other is the raw 4-byte value stored at `rec+0xa0`, through a second one-line accessor `R2.0150` (`*(this+0xa0)+8`) whose own internal `+8` the call site's own subtraction of 8 from the accessor result exactly cancels, net displacement 0; this pass does not independently establish whether the value stored there is itself a pointer or a length — the review's own separate finding about a differently-scoped consumer function describes a `record+0xa0` field there as holding a decoded length, but that is a different object (a queued `CBufferManager` record, not this function's own per-connection accumulation buffer) and this pass does not confirm the two share a layout. Either way, the review's specific "buffer advanced by eight, length reduced by eight" arithmetic does not match what this pass reads: the two net displacements are 0 and +16, not +8 and −8

**Confidence.** High for "does `allods2.exe` apply an equivalent transform to `a2server.exe`'s" (identical function body, identical key-table content, identical structural call position, all read directly, ruling out both a missing step and a different key on the client side) and for "the review's specific +8/−8 arithmetic does not match the raw disassembly" (this holds regardless of which argument is a pointer and which is a length) / Unknown for which of the two arguments is the pointer and which (if either) is a length, and what either points at or counts

**Amended.** R2-SESSION-532 reads the call at `L2.00365` that R2-SESSION-005 read: pointer buffer+8 and length size-8 through the accessors `R2.0149` and `R2.0150` (Medium, accessors unread); the statement that the arithmetic does not match the +8/-8 reading is not supported for that call; the High for the transform, the table and the call position stands.

## Master server and configuration

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-006 | `a2server.exe`'s master-server (hat) connection path is unreachable in this build: the gate is permanently false with no writer, and the retry poller never bootstraps a first attempt. | High | ● active | [EXP-2002](../experiments/EXP-2002-session-model/) |
| R2-SESSION-007 | `a2server.exe` recognises the case-folded key `hataddress` in a 24-entry `srv.cfg` key table, and this pass traces the complete path from that config line to the address `R2.0151` connects to. | High | ● active | [EXP-2002](../experiments/EXP-2002-session-model/) |
| R2-SESSION-008 | The shipped `srv.cfg` for this lawful install: `Protocol=WSOCK_TCPIP`, `IPAddress=127.0.0.1:8001`, `IPAddress2=127.0.0.1:8002`, `HatAddress=127.0.0.1`, `Save=server`, `ChrBase=chr1\` | High | ● active | [EXP-2002](../experiments/EXP-2002-session-model/) |
| R2-SESSION-009 | `Save=server` names the server as the persistence target in the shipped config, but static reading does not establish which side computes simulation state. | High / Unknown | ● active | [EXP-2002](../experiments/EXP-2002-session-model/) |

### R2-SESSION-006

`a2server.exe`'s master-server ("hat") connection path is unreachable in this shipped build, not merely non-fatal on failure — the gate is permanently false with no writer anywhere in the image, and the poller that would retry it never bootstraps a first attempt either. the global at `L2.00366` has exactly four references in the whole image, all reads, no write: `R2.0151` (the gate itself), `R2.0152`, `R2.0153` and `R2.0154` (`evidence/a2server-refto-hatgate.txt`, a complete reference-manager scan, zero orphan hits). The address sits past `a2server.exe`'s `.data` section's raw file data (`VirtualSize 0xe297c` against `SizeOfRawData 0x16c00`, `evidence/a2server.exe.pescan.tsv`) — the loader zero-fills it, so absent a write through a pointer this scan cannot see, the gate (`==4`) is never satisfied. `R2.0151` in fact has two early-return checks, not the one previously described: the the global at `L2.00366` gate, and a second, immediately inside it, that returns success without attempting anything when `[L2.00367]==1` (already connected). Its sole caller, the poller `R2.0155`, sends its 15-second keepalive (`R2.0156`) conditionally — only once `GetTickCount()` has advanced 15,000 ms past a per-object timestamp, not unconditionally as previously stated; this pass's own decompilation shows one visible argument (`1`) to that call, and does not independently confirm a second. Separately from the gate, the poller's own retry-with-backoff arm is itself gated on a nonzero previous-attempt timestamp (`this+0x1d8`) that this function only ever writes as a result of an attempt having already happened — nothing in this function bootstraps a first attempt from the zero state. The backoff (`[L2.00368] * 60000`) and inactivity (`30000`) constants read exactly as previously stated. No call to a process-termination primitive appears in either function, so the H4a alternative (failure is fatal) remains ruled out

**Confidence.** High (the discriminator is now two independently-sufficient reasons the gated path never runs in this build — a permanently-zero, unwritten gate value, and a poller that cannot self-bootstrap — read directly from a complete reference scan and two decompiled functions; this is a stronger, different statement than "non-fatal on failure", which remains true but understates it)

### R2-SESSION-007

`a2server.exe` recognises the case-folded key `hataddress` in a 24-entry `srv.cfg` key table, and this pass traces the complete path from that config line to the address `R2.0151` connects to. The prior negative searched only an exact-case byte sequence; `hataddress`, lower-cased, exists at file-relative address `L2.00369` (len 10), one arm of a chained `[settings]`-section key comparison inside `R2.0157`. Reading that function's control flow directly and counting every `R2.0158(<key>)`-guarded arm chained under the `[settings]` section guard gives 24 distinct key names, not 25 — cross-checked by an independent signal: the section-name literal itself (`len=8`, matching `"settings".length()`) is referenced exactly 24 times in the function, once per guarded arm (`evidence/a2server-srvcfg-keys.txt`, hash16 frequency count). Three more keys (generically: two ban-list keys and one reporting key) are recognised outside this chain, as bare top-level keys, not part of the 24-entry `[settings]` table. The `hataddress` arm assigns global the global at `L2.00370`; `R2.0151` reads that same global at `L2.00371` and passes it as the sole argument to `R2.0159` — `CLlDriver::PrepareForConnect` by address, per `R2-SESSION-002`'s method census. That is the complete, address-verified path from the configuration line to the connect target; the prior claim's own guess (a linear key table, case-folded) was directionally right but its cited globals (the global at `L2.00372`/the global at `L2.00373`) were a misattribution — those hold `ipaddress`/`ipaddress2`, used to build the address this server advertises, not the one it connects to for the hat

**Confidence.** High (a negative bounded to one exact-case search is not evidence of a global absence — the case-insensitive table exists, and every step from config key to connect-target argument is read directly by address; the discriminator this row now answers is "was any mechanism located", not "does one specific mechanism exist". The 24-key count is this pass's own two-signal recount and is published as such; it was not re-derived from, and does not match, a differing count on record elsewhere for the same table)

### R2-SESSION-008

The shipped `srv.cfg` for this lawful install: `Protocol=WSOCK_TCPIP`, `IPAddress=127.0.0.1:8001`, `IPAddress2=127.0.0.1:8002`, `HatAddress=127.0.0.1`, `Save=server`, `ChrBase=chr1\` — a direct key-value read of the shipped configuration file (`evidence/srv-cfg-facts.txt`), not inferred from any binary. These six are the shipped subset; `a2server.exe`'s own `[settings]` key table recognises 24 keys total (`R2-SESSION-007`)

**Confidence.** High (direct read of six named keys from the shipped file, not sampled or inferred)

### R2-SESSION-009

`Save=server` (`R2-SESSION-008`) names the server as the target of persistence for this shipped config, but static reading does not establish which side computes tick/movement/combat/spellcast/item-transfer state, and the two cross-referenced facts available do not discriminate this either. `claims/rom2-engine.md`'s `R2-ENGINE-008` (already published, cited not restated) establishes that a byte-identical-skeleton session `Serialize` routine (mnemHash+instrCount+byteLen match, changed small-immediate operands) exists in `rom.exe`, `allods2.exe` and `a2server.exe` alike — present in all three, so it does not by itself indicate which ROM2 binary calls it live, or on which side persistence is actually driven. `experiments/EXP-2001-engine-sharing/evidence/classification.tsv` classifies two ROM1 movement/terrain anchor functions (`R0437`, `R0438`, 255 instructions each) as `absent` under its own cross-binary instrument — but that same instrument's own already-published correction history (`R2-ENGINE-008`'s partial retraction, `claims/retracted.md`) shows an `absent` classification can mean "this exact byte/mnemonic shape was not found," not "no ROM2 code performs this computation"; a rewritten or differently-compiled equivalent would classify absent under this instrument without meaning the computation is missing

**Confidence.** High for the `Save=server` config value alone (`R2-SESSION-008`) / Unknown for who computes vs. applies tick/movement/combat/spellcast/item-transfer state, which this experiment's static reading does not reach; the two cross-referenced facts are reported as context only, and neither is treated as discriminating between the thin-client, lockstep, or mixed models (H3a/b/c)

## ALM record dispatch

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-010 | The ALM record-header primitive is byte-identical across `rom.exe`, `allods2.exe` and `a2server.exe`, each called once by its own per-record dispatch loop; dispatcher arity is 10 in `rom.exe` against 13 in ROM2. | High | ✔ promoted | [EXP-2002](../experiments/EXP-2002-session-model/) |

### R2-SESSION-010

The shared ALM record-header primitive is a three-way byte-identical match across `rom.exe`, `allods2.exe` and `a2server.exe`, each called exactly once by its own binary's per-record dispatch loop; `rom.exe`'s own dispatcher has an arity of 10 against ROM2's 13, matching `R2-ASSET-003`'s already-published record-type count from the data side. `a2server.exe R2.0160`, `allods2.exe R2.0003` and `rom.exe R0467` share one census signature exactly (byteLen 33, instrCount 14, matching `mnemHash`/`normHash`, matching small immediates `28,1000,20,8,32,60`) — a three-way match, one binary more than this row previously established. Each has exactly one caller in its own image, and in each case that caller is the binary's own ALM per-record dispatch loop (`a2server.exe R2.0161`, `allods2.exe R2.0002`, `rom.exe R0478`; `evidence/{a2server,allods2,rom}-almhdr-callers.txt`, one hit each, zero orphan). Counting each dispatcher's own distinct `COMPUTED_JUMP` targets directly (`tools/ghidra/SwitchCount.java`, which counts jump-table fan-out without recovering case values or requiring decompilation): `allods2.exe` and `a2server.exe` both have 13 (previously established); `rom.exe R0478` has exactly 10 (`evidence/rom-switchcount.txt`, a fresh, narrowly-scoped read of this one function this pass, no other ROM1 fact drawn from it). A dense, zero-based jump table with 10 arms in `rom.exe` and 13 in both ROM2 binaries, on a byte-identical header-parsing primitive, means ROM2's record-type surface (`R2-ASSET-003`'s already-published 13, types `0..12`) carries exactly three record types a ROM1 `.alm` cannot supply — the code-side count matches the data-side count exactly, and it directly answers the brief's question 5 for its code half

**Confidence.** High (the three-way primitive match and the single-caller-from-own-dispatcher pattern are read directly and identically in all three binaries; the arity comparison that was previously deferred is now run, and its result — 10 vs 13, matching the already-published 13-vs-10 data-side count — is what makes this a genuinely new code-side fact rather than only "the two ROM2 binaries agree with each other")

## Save and character files

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-017 | A ROM2 single-player `game*.sav` uses the ROM1 envelope with magic `Bsg&` (0x26677342): same 16-byte header, version 0x0BAD0002, word-codec blob and 256-byte label at the blob end. | High | ✔ promoted (amended) | [EXP-2005](../experiments/EXP-2005-rom2-save-format/), [EXP-2411](../experiments/EXP-2411-rom2-runs-4/EXP-2411.md) |
| R2-SESSION-018 | The ROM2 document serializer reproduces the ROM1 head, Player-list position, world-present byte, world-half order and 400-byte trailer; ROM2 adds one object list after the last world list. | High / Medium | ✔ promoted (amended) | [EXP-2005](../experiments/EXP-2005-rom2-save-format/) |
| R2-SESSION-019 | ROM2 session raw data is 10,374 bytes against ROM1's 4,374, and ROM2 terrain is a sparse key list over cell indices 0x807 up to 0xedee (exclusive) plus a sub-object, not the ROM1 cell table. | High / Medium | ✔ promoted (amended) | [EXP-2005](../experiments/EXP-2005-rom2-save-format/) |
| R2-SESSION-020 | The ROM2 Player body keeps ROM1's 51-byte scalar prefix widths and adds a 2,560-byte raw block, a 36-byte raw suffix and no Diary; Player grows 112 to 2,688 runtime bytes. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2005](../experiments/EXP-2005-rom2-save-format/) |
| R2-SESSION-021 | After the label ROM2 keeps the ROM1 `&YA1` store and its key names, then writes a count-prefixed pair list, the `scenario.dll` `ScenarioSave` record and nine length-prefixed blocks in place of ROM1's campaign record. | High / Unknown | ✔ promoted (amended) | [EXP-2005](../experiments/EXP-2005-rom2-save-format/) |
| R2-SESSION-022 | A ROM2 `.a2c` character file is a `0x04507989` magic plus six 16-byte-headed sections, scrambled with a per-section 15-bit key and a doubling checksum; both lawful files decode to end of file. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2005](../experiments/EXP-2005-rom2-save-format/) |

### R2-SESSION-017

`allods2.exe` writes a ROM2 save in `R2.0162` and reads it in `R2.0121`. The writer emits `u32 0x26677342`, a zero `u32`, `u32 0x0BAD0002`, a `u32` compressed length and the blob; it then seeks back and patches the second dword with the blob end. The reader compares the first dword with 0x26677342 (`Invalid save file.` otherwise), discards the second, requires the third to exceed 0x0BAD0001 (`Outdated save file.` otherwise), reads the length and the blob and decodes it. The blob is `u32 outWords` followed by packets: opcode below 0x80 copies that many literal words, opcode 0x80 and above repeats one word `n & 0x7f` times; the encoder (`R2.0163`) starts a run when the next two words are equal. This is the packet grammar of ROM1 `formats/sav/encoding.md`. `rom.exe` holds the immediate 0x26677341 at four sites (two writer and reader pairs plus two slot-list routines); `allods2.exe` holds 0x26677342 at the corresponding four sites and 0x26677341 at none.

The 256-byte label follows the blob at the stored blob end. Two slot-list routines (`R2.0164`, `R2.0165`, reached through data slots `L2.00374` and `L2.00375`) open each `game*.sav`, read eight bytes, compare the magic, seek to the second dword and read 256 bytes. The single-player save routine `R2.0166` calls `R2.0162`, reopens the file, seeks to the end and writes 256 bytes. `R2.0162` itself writes a label only when a flag at save-object offset `+0x74` is set: the 28-character text `Server Multiplayer save file.` padded with zeroes to 256 bytes. Slot names are `game%ld.sav`, `game%d.sav` with zero-padded forms, and `game0000.sav`; the slot lister skips `game9999.sav` and `game9998.sav` in one of its two modes.

**Confidence.** High. The magic and version are immediate operands in the writer and reader; the codec grammar is read from `R2.0167` and `R2.0163`. Alternative D1 (identical container and codec) is correct except for the magic word; alternatives D2 and D3 are excluded for the envelope and codec. No ROM2 save was decoded: this is a static read.

**Unknown.** Whether a multiplayer save (the label path under the flag at `+0x74`) differs in layout; whether the compressed length and the stored blob end are always consistent in a written file; which byte values the label holds beyond the first NUL; the meaning of the zero second header dword on write (the writer patches it after the blob).

**Amended.** R2-SESSION-1223 answers the first Unknown for a save made by the campaign program with server +0x74 set: two texts of 256 bytes stand at the blob end, the server's and the client's, and both loads tried of such a file ended the program (EN, Medium).


### R2-SESSION-018

The document serializer is `R2.0120`, one routine for both directions, called by the save routine `R2.0162` and the load routine `R2.0121`. Its call sequence is compared with ROM1's `R0414` in `rom.exe`. Both start with two `u32`, one `CString` and eleven `u32`, then a mission `u32` and a difficulty `u32` (ROM2's reader stores the difficulty only when it is 1..3). Both then serialize the Player list, a dead-actor list through a virtual slot, a `u8` world-present flag and, when it is nonzero, the world half. Both write two `u32` of 0xBADFACE1 and end with a 400-byte raw block (`R2.0168`). ROM1 reads the second word only when the first equals 0xBADFACE1 (compare at `L08053`); `allods2.exe` has two 0xBADFACE1 immediates, both pushes in the writer, and its reader reads both `u32` unconditionally without comparing either. In ROM2 the world half is five `list32`-style calls in this order: `R2.0169`, `R2.0170`, terrain `R2.0171`, session `R2.0001`, `R2.0172`, followed by `R2.0173`, an extra counted object list with no ROM1 counterpart in `R0414`. The ROM1 order is Buildings, SpellEffects, terrain, session, Sacks.

On load the ROM2 world-half branch constructs the map from the named scenario through the ALM loader (`R2.0002`, 0x3b8-byte object) before reading terrain.

**Confidence.** High for the head, Player-list, flag, trailer and the position of every world-half call (read from both call sequences and the decompiled bodies); Medium for the identity of the three leading and trailing lists (Buildings, SpellEffects, Sacks by position only; their class programmes were not read).

**Unknown.** Whether the second 0xBADFACE1 written by ROM2 is a constant or a stored global; the element class of `R2.0173`; whether its list is empty in a typical single-player save; the semantics of the eleven head `u32`.

**Amended.** R2-SESSION-774: the marker reads are read by disassembly in EN `allods2.exe` (`L2.00243`), RU `allods2.exe` (`R2.0120`, the image of this card's address) and RU `a2server.exe` (`L2.17942`): both dwords are read, neither is compared.

### R2-SESSION-019

Session `R2.0001` transfers, in order: 4,000 bytes at session `+0xc784`, 1,000 at `+0xe6c4`, 48 at `+0x08`, 400 at `+0xa728`, 4,908 at `+0xa8bc`, a `u8` at `+0xa48`, a `u8` at `+0xa49`, a `u32` at `+0xa4c` and three `u32` at `+0xbe0c`, `+0xbe10`, `+0xbe14`: 10,374 bytes. ROM1's session block (`formats/sav/world.md`) is 400, 1,000, 48, 400, 2,508, then the same 1 + 1 + 4 + 12: 4,374 bytes. The 4,000 against 400 and 4,908 against 2,508 differences are the only changed widths. 4,908 minus 8 is 4,900, which equals 70 times 70, and ROM1's 2,508 minus 8 is 50 times 50; the 70-by-70 reading is inference. The slot-list reading of the 4,000-byte block as 1,000 signed slots (ROM1: 100 slots in 400 bytes) is inference from width only.

Terrain `R2.0171` writes: for cell index `i` from 0x807 while `i < 0xedee`, if the byte at `terrain + 0x20000 + i` exceeds 0x0f, the `u32` key `(i << 16) | (that byte << 8) | byte(terrain + 0x10000 + i)` is added to a list; the list is written (`R2.0174`), the sub-object at `terrain + 0x54084` is serialized through its virtual slot `+8`, and the terrain's own address follows as a `u32` identity key. On load the keys are scattered back into the two byte planes. The ROM1 cell rows of `2 + 54 * count + 4` bytes do not appear in this routine.

**Confidence.** High for the session raw widths and offsets and for the terrain key formula and index bounds (decompiled body, both directions); Medium for the 70-by-70 and 1,000-slot readings (arithmetic only). The ROM1 comparison reads `formats/sav/world.md`, not ROM1 save bytes.

**Unknown.** The list writer's count form (`R2.0174`); the sub-object's layout; every session field meaning in ROM2.

**Amended.** R2-SESSION-310 and R2-ENGINE-759 narrow the sub-object Unknown: the entry container,
its write order and its LOAD. R2-ENGINE-760 narrows the session field Unknown to the writers and readers found for each part;
the meaning of +0xa48, +0xa49 and the 400 bytes at +0xa728 stays Unknown.

### R2-SESSION-020

The Player body is the virtual slot `+8` of vtable `L2.00376` (`R2.0085`). It writes: a `CString` from `+0x18`, `u16` `+4`, `u32` `+8`, raw 8 at `+0x10`, `u8` `+0xa44`, `u32` `+0x2c`, `u16` `+0x30`, `u32` `+0x3c` combined by exclusive-or with the constant 0x5c073f4d, `u8` `+0x40`, `u8` `+0x41`, `u32` `+0xa48` combined by exclusive-or with the same constant 0x5c073f4d, `u32` `+0xa50`, two `u16` saturated at 0x7fff from `+0xa54` and `+0xa4c`, `u32` `+0xa5c`, `u32` `+0x38`, the Player's own address as `u32`, then raw 2,560 bytes at `+0x44`. Counting widths this prefix has the same 51 bytes and the same type order as ROM1's (`formats/sav/player.md`); the runtime offsets differ. Suffix order is then the group list `R2.0122` (count `u32`, bodies by `R2.0123`) and raw 36 bytes from `R2.0175`. ROM1's suffix is a group count and bodies, raw 32 bytes and a Diary body; no Diary call appears in the ROM2 routine. The ROM1 and ROM2 class censuses over the MFC runtime-class tables list `Diary` and `Tavern` only in ROM1 and `Inn` and `Pointer` only in ROM2; `Player` is 112 bytes in ROM1 and 2,688 in ROM2 (an increase of 0xa10, which holds the 0xa00 block).

**Confidence.** High for the field order, widths and the missing Diary call (decompiled body, both directions); Medium for the class-census sizes as an object-size measure (read from the allocation size in the class table, not a layout).

**Unknown.** The meaning of the 2,560-byte block (its size equals a `.a2c` section B decoded size, `R2-SESSION-022`; the identity is inference), the 36-byte suffix, and the 51-byte prefix field meanings beyond ROM1's, which ROM2 does not establish.

**Amended.** R2-SESSION-416: the block's size match with section B is read as a copy: section B
holds the client copy of Player +0x44 (Medium for the object identity). [EXP-2170](../experiments/EXP-2170-rom2-creature-card/RESULTS.md).

### R2-SESSION-021

`R2.0166` (the single-player save driver) writes, after the label: the `&YA1` store from `R2.0176` (magic 0x31415926, header of six `u32`, 32-byte records, a pool length `u32` and the pool, `R2.0177`), filled by `R2.0178`, `R2.0179`, `R2.0180` and `R2.0181` from key names that include `Character`, `GameOptions` (`Wimpy`, `ShowHP`, `FlyingHP`, `Formation`, `Speed`, `ShowTimeFlow`), `SpellBook` (`IsOpen`, `Pressed`, `Shortcuts`), `Objects` (`Selection`, `Group0`..`Group9`), `Inventory/IsOpen`, `Projectiles` (`FreeIndex`, `Prj<id>`) and `Fog` (`FirstState`, `Data`). Those are the ROM1 roots of `formats/sav/application.md`. The store is followed by `R2.0182`: a `u32` count and that many pairs of two `u32` (`R2.0183`), then two `u32`; then the `scenario.dll` export `ScenarioSave` through the pointer at `L2.00377`, which `allods2.exe` fills with `GetProcAddress(module, 12)` at `L2.00378` after loading `scenario.dll` by name; then nine blocks from `R2.0184`, each `u16`, `u16`, `u32` length and that many raw bytes.

`ScenarioSave` (`scenario.dll` RVA 0x3585) writes: raw 4,096 bytes from the DLL data at VA `D2.00003`; a 4-by-4 grid of 20-byte cells (320 bytes); a `u32` count from a list; for each list node a `u32`, a `u32` and 16 raw bytes; and a `u32` index of the node equal to a DLL global (zero when none). `ScenarioLoad` (ordinal 13) is the mirror. ROM1's campaign record (`formats/sav/campaign.md`) has a different counted grammar; no ROM1 campaign routine was compared byte for byte here.

**Confidence.** High for the order and widths of the store, the pair list, the nine blocks and the `ScenarioSave` record (decompiled and disassembled bodies); Unknown for every field meaning in them. The claim that the nine blocks replace ROM1's campaign record is Medium-grade inference from position.

**Amended.** R2-ENGINE-2462: in RU the serializer `R2.0177` first calls `L2.11561`, which sorts the children of each parent it reaches by name (library sort `L2.03940`, comparator `L2.07161`) and sets flag 0x10; so the `&YA1` store written after the label holds those children in name order. RU, Medium.

**Amended.** R2-ENGINE-2480: the walk sorts the root and the first+count chain only, so "each parent it reaches" holds in that sense.

**Unknown.** What the pair list, the nine blocks and the 4,096-byte DLL block hold; which `Prj`, `Group` and `Fog` shapes ROM2 uses beyond the key names; whether the key set is equal to ROM1's (names were read, values were not).

### R2-SESSION-022

The writer is `R2.0185` and the reader `R2.0186`. The writer first opens the file for reading and loads any existing sections, then rewrites it with the sections supplied by the caller replacing the old ones. A file is `u32 0x04507989` followed by sections in the order A, B, C, D, E, F, tags `0xAAAAAAAA`, `0x55555555`, `0x40A40A40`, `0xDE0DE0DE`, `0x41392521`, `0x3A5A3A5A`. Each section has a 16-byte header: `u32 tag`, `u32 length`, `u16` zero, `u16 key`, `u32 checksum`. The key is one `R2.0021(0x7fff)` value per section (15 bits). The body (A, B, C, D, F) is scrambled: XOR byte `i` with bits 16..23 of a 32-bit register that starts as `key | key << 16`, shifts left one bit per byte and has `key` OR-ed back in after every 16th byte; the checksum is `c = c * 2 + byte` over the plain bytes (E: over the decoded 0x34 field bytes). A is 52 bytes: `u32 id0`, `u32 id1`, a zero `u32`, a NUL-terminated string within `[0xc, 0x2c)`, and eight more bytes. B decodes through a byte-run codec (`R2.0187`: `u32 outBytes`, then opcode below 0x80 copies that many bytes, 0x80 and above repeats one byte `n & 0x7f` times) to 2,560 bytes. C is a raw block (72 bytes in both files; it holds small nonzero values, 0 to 19, and its stored checksum is 0). D and F are item lists: a 9-byte header whose `u16` at offset 7 is the payload length, then records of a `u16`, a `u8` and a body. E holds 0x34 field bytes in 16 fields (its header length is not its extent: first file header 59, extent 60 = 0x34 plus 8 pad bytes; second file 58 and 58; the extent rule places F correctly in both); each field has a transform chain (XOR or add of constants and earlier fields) and a pad byte from `R2.0021(0xff)` is inserted before a field when its key bit is set (fields use bits 0..8, 14, 13 and 9..13 in offset order; bit 13 pads two fields); the header length is not read.

The file name is `<decimal id0><decimal id1>.a2c` (`%u%u.a2c`); the character-creation routine `R2.0188` fills the pair from `QueryPerformanceCounter` (`timeGetTime` as fallback for the low dword) and clears 0xa00 bytes. The replay `tools/r2a2c/r2a2c.py` on both lawful files: both checksums verify on all six sections, section lengths sum to the file size (510 and 527 bytes), section B decodes to 2,560 bytes in both, the file name equals the id pair in both, and D parses to its stated payload length (three non-empty records in the first file: kinds 12, 6, 8; twelve empty records in the second). `R2.0189` scans `*.a2c` files for a first dword 0x68436c42 (`BlCh`), reads a flags `u32` at file offset 0x4c and deletes the file when bit 0 is set and bit 2 clear, unless a game-mode field at `+0x63c` equals 2; no writer of that variant was found.

**Confidence.** High for the container, scramble, checksum, run codec, section order and the id-pair file name (decompiled writer and reader, replayed on two files). The checksum keeps only the last 32 plain bytes, so a verifying checksum excludes error only there, and C's checksum is 0 over zero tail bytes and does not discriminate; the scramble of A, B and D rests on structure (B decodes to exactly 2,560 bytes, the A id pair equals the file name, D framing consumes its stated length) plus the tail checksum, and C's scramble on its small decoded values; Medium for the item-record framing (three non-empty records replayed) and for the id pair being a performance-counter value (read from one routine); Unknown for every field meaning in A..F, for section B's 2,560 bytes beyond size, and for the `BlCh` variant.

**Unknown.** Section C; section E field meanings; item record kinds; the A bytes at offsets 0x2c and 0x2f (observed 0x00/0x40 and 4 in two files); server-side validation was located but not read: `Cheating detected! Player: %s file: %u%u.a2c` is referenced at `L2.00379` inside `R2.0119`, and `Character is too strong for this map.` at `L2.00380` and `L2.00381` in a different routine.

**Amended.** R2-SESSION-416: section B's 2,560 bytes are the client copy of the kill-grade
block (client +0x3f70), rewritten alone after each 0xb3 or 0xba receipt unless application +0x5d8 is 2 (EN read; RU write sites Medium). [EXP-2170](../experiments/EXP-2170-rom2-creature-card/RESULTS.md).

**Amended.** EN reader and writer addresses, failure paths and the E header-length rule: R2-SESSION-512 and
R2-SESSION-513. Section A bytes 0x2c..0x30 and +8: R2-SESSION-514. Section C: R2-SESSION-515. Sections D and F and the
record framing: R2-SESSION-516. Section E field meanings: R2-SESSION-517. The sections of a new character's first
file: R2-ENGINE-1853. [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md).


## Initial campaign bank and first continuation

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-023 | In the matching ROM2 DLL code, NewGame returns a cleared 1,024-DWORD bank except slot 768=10; selected first Leave paths have explicit bank and availability transitions. | High | ● active (partially retracted) | [EXP-2011](../experiments/EXP-2011-rom2-campaign/) |

### R2-SESSION-023

NewGame export 11 at D2.00004 clears 4096 bytes at bank base D2.00003, rebuilds the pointer catalog, clears availability, adds/enters the initial type-2 ID-1 record and initializes two grids outside the bank. The complete selected export and its catalog/list helpers leave bank slot 768=10 and every other slot zero. This applies at DLL return. Later client character-choice code writes slots 776/781 from flag bits 0x40/0x80. R2-SESSION-021 supplies the bank's raw scenario-save block.

The selected initial EnterInn/TalkTo kind-3 unlock changes availability and stores bank769=1 (R2-SESSION-110). Type-2 ID-1 Leave removes the initial record and clears current, with movie output remaining minus one. Mission Enter clears slots 752..767, as R2-ENGINE-048 establishes.

Ordinary mission-10 Leave sets slot 773 to zero. For i=0..19, nonzero 532+i becomes 1 when incoming 512+i is zero or 2 otherwise; zero 532+i stays zero. Every 512+i becomes zero. It removes the current record, clears current and sets completed slot 906 to 1. The established ID-10 case adds type-1 ID-20 availability and outputs 1. The common divisible-by-ten rule advances slot 768 by ten; incoming 10 becomes 20. A nonzero slot 775 first invokes a separate available-list restoration branch, so the resulting list must not be inferred under arbitrary incoming bank state.

**Confidence.** High for the bounded DLL post-export state and stated conditional first-transition algebra. The full NewGame span, catalog/list calls, bank-address translation, type-2 branch, ordinary loop, selected ID jump-table slot and stage/return branches are preserved with exact image/range hashes. The matching raw DLL text/data sections are one code dependency, not independent locale confirmation. No global bank-writer absence is asserted.

**Unknown.** Complete whole-client post-NewGame state, every script/network writer, arbitrary restored catalog values, complete party carryover and owner-save instances. The states are static derivations, not executed snapshots.

**Amended.** R2-SESSION-110 partially retracts only the initial kind-3 TALK availability-rather-than-bank clause: topic10 also stores bank769=1. The exact NewGame-return bank and stated Leave transitions stand.

## Native campaign record and selected client tail

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-031 | The native scenario save/load prefix transfers 4096 raw bank bytes and sixteen 20-byte grid cells before the counted list and index; field meanings remain Unknown. | High / Unknown | ● active (branch candidate) | [EXP-2015](../experiments/EXP-2015-rom2-campaign-save/) |
| R2-SESSION-032 | ScenarioSave writes each availability node as ID, kind and raw 16 bytes, then a zero-default index matched by current-object pointer. | High / Unknown | ● active (branch candidate) | [EXP-2015](../experiments/EXP-2015-rom2-campaign-save/) |
| R2-SESSION-033 | The ordinary ScenarioLoad path selects catalog pointers by kind/ID and deduplicates pointers; it does not copy incoming per-record raw 16 bytes into catalog objects. | High / Medium / Unknown | ● active (amended, branch candidate) | [EXP-2015](../experiments/EXP-2015-rom2-campaign-save/), [EXP-2421](../experiments/EXP-2421-world-questions/EXP-2421.md) |
| R2-SESSION-034 | The native current-index reader walks by equality and dereferences its resulting cursor without a local range/null check; complete invalid-input responses remain Unknown. | High / Unknown | ● active (branch candidate) | [EXP-2015](../experiments/EXP-2015-rom2-campaign-save/) |
| R2-SESSION-035 | Selected EN/RU pair tails transfer a u32 count, two u32 per 60-byte runtime row and two final u32; the other row fields are outside those pair helpers. | High / Medium / Unknown | ● active (branch candidate) | [EXP-2015](../experiments/EXP-2015-rom2-campaign-save/) |
| R2-SESSION-036 | Nine selected EN/RU client tail cells transfer two u16, a u32 byte length and buffer bytes; nonzero incoming length controls reader allocation and raw I/O. | High / Unknown | ● active (branch candidate) | [EXP-2015](../experiments/EXP-2015-rom2-campaign-save/) |
| R2-SESSION-037 | Native EN/RU ordinal-12/13 bindings connect the selected client tails to the scenario DLL; the selected reader gates that tail on client mode 2 and a nonzero argument. | High / Unknown | ● active (branch candidate) | [EXP-2015](../experiments/EXP-2015-rom2-campaign-save/) |

### R2-SESSION-031

ScenarioSave at D2.00102 and ScenarioLoad at D2.00103 are complete export bodies.
Their first transfers are 4096 bytes at D2.00003 and a nested 4-by-4 loop over
D2.00104, with row stride 80, cell stride 20 and 20 bytes per cell. These are raw
source/destination addresses, not derived bank values or reconstructed grid
fields. The list count and final index each transfer four bytes. R2-SESSION-032
and R2-SESSION-033 distinguish record writing from restoration.

**Confidence.** High for explicit byte counts, order, addresses and loop algebra;
Unknown for field meanings and producer completeness. The complete paired bodies,
internal transfer boundaries and section-based range hashes rule out a different
prefix width on these paths. Matching DLL text/data and selected range hashes are
one shared dependency, not independent locale evidence. The instrument is Python
3.12.10, pefile 2024.8.26 and Capstone 5.0.7 in x86 32-bit mode, not a function
inventory or a whole-image census.

**Unknown.** Bank and grid producers, arbitrary values, hidden reference meanings,
file-I/O response and complete live-state coverage. Native reads/writes were not
executed.

### R2-SESSION-032

The availability export returns list base D2.00105. The current export returns
the object pointer at D2.00007. ScenarioSave reads the list count at runtime +12,
walks nodes from list +4 through node +0, and writes each node's object pointer
payload through record helper D2.00106. That helper transfers runtime +4 as a
u32 ID, runtime +0 as a u32 kind and 16 bytes at runtime +8. The raw-address
helper D2.00107 returns its input address unchanged. Record width is 24 bytes.

The writer initializes the output index to zero. Each pointer equality with
D2.00007 replaces it with that node's zero-based index; no match leaves zero.
The pointer itself is not emitted by this scenario-record helper.

**Confidence.** High for the exact local program, widths, linked-list relation and
pointer equality; Unknown for raw payload meaning and unmatched-current policy.
Complete writer, record, count/iterator and export ranges exclude an ordinal-only
interpretation of the writer's matching operation. The bounded manifest does not
exclude other native producers or identity relations elsewhere.

**Unknown.** Catalog-object payload producers, live raw values, repeated object
pointers outside the selected load path, and whether an unmatched current pointer
is a reachable normal state.

### R2-SESSION-033

After the raw prefix and incoming count, ScenarioLoad clears availability and
calls catalog rebuild D2.00005. That complete routine clears catalog list D2.00032
and makes 49 append requests with distinct fixed object addresses. Successful
membership still depends on the excluded allocation path. Their object constructors
and current payload values are not established by these addresses.

Each incoming 24-byte record is read into a temporary by D2.00108. Its kind
getter reads +0 and its ID getter reads +4. Kind equal to 1 calls D2.00014;
every other kind calls D2.00031, whose catalog filter requires kind 2. Each filter
scans the catalog for matching kind and ID, tests the selected object's pointer
against availability through D2.00021/D2.00109, and appends only an absent pointer.
The comparator compares pointer DWORDs. The filter can append every matching
catalog pointer; no unique kind/ID assumption is required.

Only the temporary kind and ID feed these filters. Its incoming raw 16 bytes
are not copied into the selected catalog objects by the complete ScenarioLoad
body or these filters. Duplicates and unmatched keys can change the rebuilt count
and therefore the relation between an incoming ordinal and a rebuilt ordinal.

**Confidence.** High for kind routing, pointer deduplication and the absence of a
raw-payload transfer in this complete bounded data-flow program. Medium for full
restored membership, because node allocation, catalog-object producers and I/O
are excluded dependencies. Unknown for their failure/default responses. This
bounded result excludes a verbatim per-record reconstruction model on the selected
path; it does not exclude live catalog values or derived/default catalog payloads.

**Unknown.** Catalog payload sources and mutation, allocation/destruction behavior,
unrecognized kinds and IDs as valid game states, invalid-input responses and any
full live-World restoration relation.

**Amended.** A census of both installed `Scenario.dll` images (EN and RU) reads the constructor arguments of the 49 catalogue objects that `D2.00005` appends: the 49 pairs of kind and id are distinct (kind 1: 46, kind 2: 3). With the pointer test of `D2.00014`, the add routine gives at most one available record for a mission id: TalkTo kind 3 for a mission already listed appends nothing, and the departure that wins it removes that one record (R2-ENGINE-751, R2-ENGINE-420, R2-SESSION-575). The direct appends take no such test (Leave50's mission 52, R2-ENGINE-146; the 775 restoration, R2-ENGINE-419); no inn option or departure request carries 52 (R2-SESSION-305). The distinct pairs agree with R2-ENGINE-418. **High** for the add routine; **Medium** for what a player sees, which was not run.

### R2-SESSION-034

The complete ScenarioSave body defaults current index to zero; a first-node match
also produces zero. The complete ScenarioLoad body reads that DWORD, takes the
availability head cursor and starts a counter at zero. It advances while the
counter differs from the incoming index. At equality it calls list-at D2.00110,
which computes cursor +8, dereferences that location and stores the resulting
object pointer at D2.00007. List-next D2.00111 similarly dereferences its incoming
cursor while advancing.

No local count/range/null comparison precedes those cursor dereferences in the
complete endpoint and selected iterator bodies. With a nonempty rebuilt list,
index zero selects its first object. The file alone cannot distinguish this from
a writer's unmatched-pointer default. Empty lists, excessive indices and malformed
counts were not supplied to the native code.

**Confidence.** High for the exact local selection program and bounded absence of
those tests; Unknown for complete invalid-input response. The population is the
whole endpoint and its count/first/next/at helpers, decoded through all internal
transfers. Indirect file-I/O exceptions and excluded allocation code can stop the
path earlier. This is not a universal no-validation claim or an executed crash
claim.

**Unknown.** Native read/exception handling, invalid counts/indices, null cursor
response, whole-client recovery and valid-state current identity after a list
whose incoming records normalize differently.

### R2-SESSION-035

Selected pair writers are EN L2.00382 and RU R2.0182; readers are EN L2.00383
and RU L2.00384. They use an array object at pair-object +36. Its count helper reads +8;
the index-address helpers EN L2.00385 and RU L2.00386 return
DWORD[arrayObject + 4] + index * 60. The +4 field holds the row-buffer pointer.
Writer/reader record helpers transfer two DWORDs at that row's
+0 and +4. The remaining 52 runtime bytes are outside those helpers. The tail
ends with DWORDs at pair-object +4 and +8.

The reader takes the incoming count through the array-resize path and then reads
the two fields into each selected row. Resizing retains, constructs or removes
rows through unexpanded row helpers. Its current field values cannot be inferred
from serialized width or the old row allocation alone.

**Confidence.** High for widths, runtime addressing and selected field-copy data
flow in both measured clients. Medium for complete array membership under valid
allocation and row-helper assumptions; Unknown for remaining field values and
invalid-input responses. Paired full helper bodies and index arithmetic support
the 60-byte runtime width independently of the eight-byte stored record width.
No global absence or record semantics are inferred from this ratio.

**Unknown.** Pair-field meanings, other row fields, row constructors, source
membership producers, generic allocation/error behavior and full-world identity.

### R2-SESSION-036

Writers EN L2.00387 and RU R2.0184 transfer WORDs at cell +0 and +2, a DWORD
length at +4, then length raw bytes from the pointer at +8 when length is nonzero.
The pointer is not emitted. Readers EN L2.00388 and RU L2.00389 first branch on
old length: nonzero old length frees a nonnull old pointer and clears length and
pointer. They read the two WORDs and incoming length, then allocate and read raw
bytes when incoming length is nonzero. The cells are 12 runtime bytes apart.

The selected client loops visit exactly nine cells, starting at client +0x4dc
in EN and +0x4f4 in RU. Their local transfer program has no payload grammar or
length-limit comparison. Generic allocation and virtual file I/O remain outside
this read; their checks and failure responses are not excluded.

**Confidence.** High for the complete local helpers, loop bound, byte transfer and
buffer-versus-pointer relation. Unknown for field meanings, native validation,
buffer producers and accepted length population. Native helpers were not executed;
this is not evidence that arbitrary lengths are accepted.

**Unknown.** Buffer content grammar, sources, allocation/overflow/short-read
behavior, zero-length cells with inconsistent prior pointer state and downstream
consumers.

### R2-SESSION-037

Positive native LoadLibraryA sequences use the scenario.dll literal and store the
module handle at EN L2.00390 and RU L2.00391. GetProcAddress with ordinals 12 and
13 reads those same handle slots and writes EN function slots L2.00392/L2.00393
and RU slots L2.00377/L2.00394. DLL exports identify ScenarioSave and ScenarioLoad
at D2.00102 and D2.00103.

The selected writer tail calls pair-save, ScenarioSave and the nine-cell loop in
that order after the registry-store writer. The measured call to ScenarioSave is
EN L2.00395 / RU L2.00396. The selected reader tail similarly calls pair-load,
ScenarioLoad and the nine-cell loop; the measured scenario call is EN L2.00397 /
RU L2.00398. Reader gates require client DWORD +0x5d8 in EN or +0x63c in RU to
equal 2 and its selected argument to be nonzero. Pair-object offsets are +0x598
and +0x5f8 respectively.

**Confidence.** High for the positive native module/ordinal/slot chain, selected
calls, gate and order. Unknown for other driver arms, registry-store values and
complete source production. Binding anchors are not full binder or all-call
proof. Distinct client hashes/addresses are separate measurements; shared DLL
code is not a second independent scenario implementation.

**Unknown.** Whole-driver control flow, other save/load routes, complete key-value
production, native file acceptance and post-load gameplay/presentation. No full
World serializer or networking claim is made.

## Campaign departure bank transitions

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-047 | Every ordinary departure zeroes slot 773, normalizes 532..551 against 512..531, zeroes 512..531, removes and clears current and stores 1 at slot 896+ID, all before any ID case. | High | ● active | [EXP-2018](../experiments/EXP-2018-rom2-campaign-departure/) |
| R2-SESSION-048 | Per-ID bank stores: 20 sets 532, 552; 40 sets 773=23; 50 sets 771, 534, 554; 60 sets 537, 557, 774; 70 sets 535, 555, 777, 770; 80 sets 778; 100 sets 538, 558; only the output 3 store is gated. | High | ● active | [EXP-2018](../experiments/EXP-2018-rom2-campaign-departure/) |
| R2-SESSION-049 | Slot 768 gains ten when the incoming ID is divisible by ten, whether or not the ID has a case body, and the stage switch runs only when the resulting slot 768 is 30, 40, ..., 110. | High | ● active | [EXP-2018](../experiments/EXP-2018-rom2-campaign-departure/) |
| R2-SESSION-050 | Stage cases and ID cases store immediate values into an eight-entry, 20-byte-stride array at D2.00112..D2.00007, outside the bank; the field meaning and consumers are Unknown. | High | ● active | [EXP-2018](../experiments/EXP-2018-rom2-campaign-departure/) |
| R2-SESSION-051 | Ordinary departure reads bank slots 512+i, 532+i, 768, 772, 775..781 as gates and writes 512..551, 552, 554, 555, 557, 558, 768, 770, 771, 773..775, 777, 778 and 896+ID; no other bank slot is written in the measured routine. | Medium | ● active (amended) | [EXP-2018](../experiments/EXP-2018-rom2-campaign-departure/) |
| R2-SESSION-052 | The store of 1 at slot 896+ID in the measured ordinary routine has no bound check on the ID argument, so an ID of 128 or above, or a negative ID, addresses outside the 1,024-DWORD bank. | Medium | ● active (amended) | [EXP-2018](../experiments/EXP-2018-rom2-campaign-departure/) |
| R2-SESSION-059 | EN text/town.txt holds each of the sections #npc22talk30 and #npc2108talk31 once; their keys match the stage-30 kind-3 packed entries NPC 22 topic 30 and NPC 2108 topic 31. | Medium | ● active | [EXP-2020](../experiments/EXP-2020-rom2-second-town/) |
| R2-SESSION-060 | In EN, all 4 EnterInn call windows (call sites L2.00399, L2.00400, L2.00401, L2.00402) contain a compare of client member +0x5d8 with 2; the RU gate was not measured. | Low | ● active (amended) | [EXP-2020](../experiments/EXP-2020-rom2-second-town/) |

### R2-SESSION-047

Entry of the ordinary routine (D2.00012) stores zero to D2.00113 (slot 773) before it tests slot 775. A nonzero slot 775 runs the restoration of R2-ENGINE-149 and joins the common prefix at D2.00114. The prefix loops i=0..19: a nonzero slot 532+i becomes 2 when slot 512+i is nonzero and 1 when it is zero; a zero slot 532+i is unchanged; slot 512+i is then set to zero in every case. The routine calls the find helper for current, calls the remove helper only when a node is found, stores zero to current (D2.00007) and stores 1 to D2.00115+4*ID (slot 896+ID). The ID switch at D2.00024 follows. A case store to slot 532 or later therefore replaces the loop result for that slot.

R2-SESSION-023 states the same prefix for incoming ID 10. This claim states it for every ordinary ID.

**Confidence.** High: the instructions D2.00012..D2.00116 and D2.00114..D2.00117 are read to the switch. The matching EN and RU raw sections are one code dependency, not independent locale confirmation.

**Unknown.** Bank contents at the call, the other writers of these slots and the readers of slot 896+ID.

### R2-SESSION-048

branch-matrix.tsv rows for ordinary departure, with slot N the DWORD at D2.00003+4N: ID 20 stores slot 532=1 and slot 552=2 after its optional mission-21 add. ID 40 stores slot 773=23. ID 50 stores slot 771=1, slot 534=1 and slot 554=3, after an optional append gated by slot 780. ID 60 stores slot 537=1, slot 557=2 and slot 774=1. ID 70 stores slot 535=1 and slot 555=3, then slot 777=1 and slot 770=1 on both paths of its output gate (slot 777 zero and slot 778 nonzero stores output 3; every other combination skips only that store). ID 80 stores slot 778=1 on both paths of its output gate (slot 778 zero and slot 777 nonzero stores output 3). ID 100 stores slot 538=1 and slot 558=2. IDs 10, 30, 31, 90 and 110 and every ID without a case body store no bank slot in the case.

The case-to-slot relation is not arithmetic: IDs 20, 50, 60, 70 and 100 map to slots 532, 534, 537, 535 and 538.

**Confidence.** High for the immediate stores and their gates as read in the case bodies. Slot meanings are not resolved.

**Unknown.** Readers of these slots, the meaning of the values 1, 2, 3 and 23, and any later writer.

### R2-SESSION-049

At D2.00026 the routine divides the ID argument (the frame slot `+0xc` off the frame base) by ten. A zero remainder adds ten to slot 768 (D2.00118). The test reads the argument, not the switch target, so an ID without a case body that is divisible by ten still advances slot 768. The routine then subtracts 30 from slot 768 and, when the unsigned result exceeds 80, returns. Otherwise the byte table D2.00028 and the dword table D2.00029 select a stage case; values that are not multiples of ten inside 30..110 select the return target.

R2-SESSION-023 gives the first case, incoming ID 10 raising slot 768 from 10 to 20. No claim covers which IDs occur in play or how slot 768 changes outside this routine.

**Confidence.** High for the conditional rule as read in the instructions D2.00026..D2.00027.

**Unknown.** Other writers of slot 768 and the values the client presents.

### R2-SESSION-050

Entry n of the array is at D2.00112+0x14*n. Stage case 30 stores 10000 at field +4 of entries 0..3; stage 40 stores 22000 at the same fields. Stage cases 50..110 store 60000, 150000, 400000, 800000, 1500000, 5000000 and 10000000 at field +4 of entries 0..7. Stage 90 also stores 12000 and stage 100 stores 40000 at field +0 of entries 0, 1 and 3. ID cases 30, 40, 60, 80 and 90 store immediate words at field +0x10 of entries 0, 1 and 3. ID 50 loops over entries 4..7: field +0 is 499 except 0 for entry 6, field +8 is 100 for entries 4 and 7 and 20 for entries 5 and 6, field +0xC is 2 for entries 4 and 7 and 1 for entries 5 and 6, and field +0x10 receives one immediate word per entry. The array ends at the current pointer (D2.00007).

R2-SESSION-023 places two grids outside the bank. This claim lists the stores of the departure routine and does not name the structure.

**Confidence.** High for the stores listed, read as immediates or as stores of locals that the same loop sets from immediates under the entry-index tests recorded in branch-matrix.tsv.

**Unknown.** Field meaning, consumers, why entry 2 is skipped in the stage 90 and 100 loops, and the client side.

### R2-SESSION-051

The gate reads are slot 512+i and 532+i (prefix loop), 768 (stage switch), 772 (ID 20), 775 (restoration), 776 and 781 (restoration tail), 777 and 778 (IDs 70 and 80), 779 (ID 110) and 780 (ID 50). The writes are 512+i and 532+i through the prefix loop, 552, 554, 555, 557 and 558 and slots 532, 534, 535, 537 and 538 through the ID cases, 768, 770, 771, 773, 774, 775 (zero in restoration), 777, 778 and 896+ID. The restoration tail is selected by slot 776 and slot 781: both nonzero appends record D2.00074, 776 only appends D2.00075, 781 only appends D2.00076 and neither appends D2.00077; every arm then appends five common records, so only four records differ by arm.

R2-SESSION-023 notes that the client writes slots 776 and 781 after character choice. This claim states which slots the departure routine reads.

**Confidence.** Medium: the set is read from the call-reachable instructions of one routine and the generated matrix. The loop writes are index-based, so the list is a summary of the matrix and the prefix, not a per-address proof of each loop slot.

**Unknown.** The writers of slots 772, 775, 776, 779, 780 and 781 and the identity of the records appended by the restoration.

**Amended.** R2-ENGINE-419 identifies the restored records and R2-ENGINE-425 bounds the writers of slot 775; slots 772, 779 and 780 are map-script writes (R2-SESSION-114) and 776/781 the character choice (R2-SESSION-023).

### R2-SESSION-052

At D2.00119 the routine loads the ID argument and at D2.00120 stores 1 to [edx*4+D2.00115] with no compare of the ID. The ID compare that follows (ID minus 10 against 100) selects the switch and does not guard this store. The bank spans D2.00003..D2.00032, so ID 127 addresses slot 1023, ID 128 addresses the first DWORD of the catalog list object at D2.00032 and a negative ID addresses lower memory. IDs of 10 to 110 are the ones with case bodies in branch-matrix.tsv.

**Confidence.** Medium: the missing compare is a local instruction fact. No claim covers which IDs the client passes or how the objects after the bank are laid out.

**Unknown.** The runtime ID range and the effect of an out-of-range store.

**Amended.** R2-ENGINE-418 bounds the catalog IDs to 1..110, so a departure from a catalog record stays inside the bank.

### R2-SESSION-059

Instrument: byte search of the EN main.res text/town.txt member for section headers. #npc22talk30 occurs once (4471 bytes, hash prefix 5effd57da3cc, 24 tag lines, parts 1..16) and #npc2108talk31 occurs once (3421 bytes, hash prefix 39c832e02925, 17 tag lines, parts 1..8). Both carry the flag words IAMFEMALE, IAMFIGHTER, IAMMAGE and IAMMALE as part selectors. The client tag parser compares the keywords iammale and NPC at 3 string cells per locale (EN L2.00403, L2.00404, L2.00405; RU L2.00406, L2.00407, L2.00408). The header key #npc<NPC>talk<topic> equals the packed entries of stage 30 in the EnterInn case body; this is an inferred key scheme, not a read of the consumer.

**Confidence.** Medium: section counts and sizes are measured. The key scheme is an inference from two matches, and no code that builds the header string was read. RU town.txt was not read. Register-based indirect calls remain unresolved in 14 of the 20 distinct new client bodies, so no decoded client body is a closed control-flow graph. Method: the experiment exceeded its preregistered inputs cap (20 reported and 24 conservative against 16), so this claim is bounded by an incomplete method record.

No negative control exists for the key scheme: no header that fails the scheme was searched, so the match is two positive matches only and Medium is the ceiling.

**Unknown.** Which stage the client passes for ID 2, the RU sections, how a part is chosen from the flag words, and the choice-action producer, which was not located.

### R2-SESSION-060

Instrument: raw scan for calls through the EnterInn import cell L2.00409 (ordinal 9) in EN allods2.exe finds 4 call sites in bodies of 161, 489, 466 and 528 instructions; each body contains a compare of member +0x5d8 with 2. The RU scan finds 4 call sites (L2.00410, L2.00411, L2.00412, L2.00413) in bodies with the same instruction counts, but the gate detector did not match there; that is a detector result, not evidence of absence. The detector hard-coded member +0x5d8. A later reading of RU windows reports the comparison of the member at offset +0x63c with the constant 2 at L2.00414, L2.00415 and L2.00416; that reading is not a generator product and the generator was not rerun with the RU offset. Two TALK call windows per locale were decoded (EN L2.00417, L2.00418; RU L2.00419, L2.00420); 3 further TalkTo call sites per locale were excluded as outside the adjacent TALK handlers.

**Confidence.** Low: window and gate extraction is a pattern match, the compare is an instruction fact only, and the RU encoding was not read by hand. Register-based indirect calls remain unresolved in 14 of the 20 distinct new client bodies, so no decoded client body is a closed control-flow graph. Method: the experiment exceeded its preregistered inputs cap (20 reported and 24 conservative against 16), so this claim is bounded by an incomplete method record.

**Unknown.** The RU gate (offset +0x63c reported by reading, not tabulated), which of the 4 windows serves ID 2, the meaning of member +0x5d8, and the 3 excluded TalkTo call sites per locale.

**Amended.** R2-SESSION-072 measures the member compare and unequal bypass in the selected first RU caller only. Its other three RU windows and member semantics remain Unknown.

R2-ENGINE-215 measures all four EN/RU local gates and the two-pointer ABI. Complete mode semantics and runtime dispatch remain Unknown.

## Selected initialization local flags and unresolved insertion field

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-067 | Selected initialization stores, through its symbolic saved entry receiver, +0x74 from signed argument<2, +0x70 from argument>0 and +0x1a8 from the fresh +0x74; tested value 2 gives local values 0, 1 and 0. | High | ● active | [EXP-2021](../experiments/EXP-2021-rom2-startup-gate/) |
| R2-SESSION-068 | Session DWORD+0x174 before selected map-actor insertion remains Unknown: local initialization stores, loaded-pointer aliases and opaque/indirect boundaries prove no composed numeric value. | Unknown | ● active (amended) | [EXP-2021](../experiments/EXP-2021-rom2-startup-gate/) |

### R2-SESSION-067

In reused initialization EN L2.00221 / RU R2.0010, signed less-than and greater-than comparisons, with their boolean results zero-extended, store DWORD+0x74 as argument<2 and DWORD+0x70 as argument>0. The following +0x74 test stores DWORD+0x1a8=0 for zero and 1 otherwise. If the tested stack argument is 2, these local stores produce 0, 1 and 0 respectively. The receiver is reloaded from the saved entry receiver at frame offset -0x150. The offsets are relative to that symbolic saved entry receiver; the claim does not establish a Session that persists through the earlier opaque and indirect calls. R2-ENGINE-153 supplies the verified wrapper's literal argument 2; these fields are distinct from DWORD+0x174.

**Confidence.** High for the decoded signed predicates, store widths and local branch values in both complete 197-instruction bodies. There is no intervening call between each comparison and its store or between the +0x70 store and +0x1a8 branch.

**Unknown.** Actual stack values and saved-receiver persistence after earlier opaque calls, player-visible mode, ordinary-start entry and the numeric +0x174 value remain Unknown. The locally tested argument is not inferred from a function name.

### R2-SESSION-068

R2-ENGINE-167's explicit indexed stores stop at byte +0x16f and its complete selected initializer has no memory displacement +0x174. R2-ENGINE-168's selected first target writes a fixed global coordinate after an opaque direct call. Neither establishes the live Session field unchanged. The initializer's indirect call EN L2.00421 / RU L2.00422 and the unexpanded eligible sites permit unknown effects: the first target's own call EN L2.00343 / RU L2.00344 and the call with receiver Session+0x78 at EN L2.00345 / RU L2.00347. The saved receiver is also stored to a fixed global DWORD (EN L2.00331 / RU L2.00332), whose relation to the Session is unproved. Its pointer-mediated store EN L2.00423 / RU L2.00424 uses [Session+0x7c]+0x0c, whose alias relation is unproved.

R2-ENGINE-153's wrapper calls the map caller only on initialization return zero. R2-ENGINE-156's insertion condition includes `(Session DWORD+0x174==0 || owner DWORD+0x2c==0)`. The selected initializer's lookup failure arm locally returns 2 and its accepted continuation returns 0; actual lookup/callback results and intervening map-path effects remain unread. No composed numeric +0x174 value joins those selected gates.

**Confidence.** Unknown for the numeric field before insertion and positive ordinary-start reachability. Eight distinct native input keys and one new paired body do not exclude the live external, indirect or alias alternatives. The bounded local observations do not establish a global writer census.

**Unknown.** Incoming +0x174, actual stack/field values, runtime receiver/global/pointee aliases, external and indirect mutations, callback effects, ordinary player-start identity and accepted actors.

**Amended.** R2-ENGINE-3648: the EN server constructor stores `+0x174` = 0 and LOAD reads the saved dword; no other store to the server field was found among displacement and add-immediate forms (Medium).

## Selected first EnterInn caller

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-071 | The selected EN/RU EnterInn setup pushes frame-0x14 then frame-0x94 and leaves ECX at frame-0x94; no scalar catalog or stage value is produced in that local setup. | Medium | ● active (amended) | [EXP-2022](../experiments/EXP-2022-rom2-entry-stage/) |
| R2-SESSION-072 | In the selected first EnterInn caller, EN member+0x5d8 and RU member+0x63c are compared with 2; the unequal direct branch bypasses the local call setup. | Medium | ● active (amended) | [EXP-2022](../experiments/EXP-2022-rom2-entry-stage/) |

### R2-SESSION-071

The selected calls are EN L2.00399 and RU L2.00410; their EnterInn identity is
inherited from the published locator, not a new import-cell or table read.
Their final local fallthrough blocks calculate and push frame-0x14, then frame-0x94. ECX holds
the second address at the call instruction. No scalar catalog or stage value
is produced by this setup. Two pushes do not establish full callee arity or
a receiver convention.

The exact enclosing ranges, EN L2.00425..L2.00426 and RU
L2.00427..L2.00428, match their recorded 12-digit hash prefixes and each hold
161 decoded instructions. Each has one unread indirect switch. The earlier
selector feeds separate direct calls whose effects are unread; no direct
return or argument edge produces the terminal frame addresses. No direct branch
in either admitted range targets the setup interior or call; unread indirect
destinations still prevent an all-path proof. No callee
body or switch table was opened on a guessed stage model.

**Confidence.** Medium for the bounded local setup: exact native ranges and
hashes reproduce the locator and synthetic controls reject scalar, caller
argument, call-return and alias counterexamples. This is one dependency
measured in two locales, not two independent witnesses. Both complete byte
ranges have unresolved CFG edges; no body-level pairing is claimed. Six
install keys were charged before access, with one generated listing display
additionally retained as a retrospective conservative helper receipt.

**Unknown.** The buffer contract and contents, full ABI, stage source,
catalog/stage relationship, effects across unread callees and aliases,
indirect destinations, all-path entry into the setup, runtime reachability,
roster and player route.

**Amended.** R2-ENGINE-215 reads the DLL buffer/count ABI and bank768 selector. The earlier local setup facts stand; unresolved client dispatch and runtime scheduling remain open.

### R2-SESSION-072

The final local compares are EN L2.00429 and RU L2.00415. They compare a
member of a pointer loaded from frame-0xb0, the same local receiver slot, with 2, at
locale-specific offsets+0x5d8 and+0x63c. Their unequal branches at EN
L2.00430 and RU L2.00431 go to L2.00432 and L2.00433, bypassing the local
EnterInn setup. Earlier compares in the same complete caller occur at EN
L2.00434 and RU L2.00414. This extends R2-SESSION-060's unmeasured RU clause
for the selected first caller only. The slot receives entry ECX at EN L2.00435
and RU L2.00436; the final pointer loads are EN L2.00437 and RU L2.00438.

**Confidence.** Medium for these local instruction/branch facts. Both exact
selected ranges were read completely and direct branch targets are verified
instruction boundaries. The indirect switch remains unresolved; the other
three RU EnterInn windows and intervening callee effects were not read.

**Unknown.** The member's semantic name, the values it takes at runtime,
changes across calls or aliases, the other three RU windows, and whether this
path serves any particular catalog record or stage.

**Amended.** R2-ENGINE-215 measures the corresponding gate in all four EN/RU call windows. Complete mode-member producers and runtime admission remain Unknown.

## Four original save-point corpus

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-075 | Four frozen original ROM2 SAVs have consistent Bsg&/0x0bad0002 envelopes and exact codec output; decoded lengths are 4486 for A/C and 72178 for B/D. | High | ● active (branch candidate) | [EXP-2023](../experiments/EXP-2023-rom2-owner-save-corpus/) |
| R2-SESSION-076 | The four measured physical tails tile exactly from label end through inline REG, one pair, a scenario record and nine zero-length buffers; raw payload meanings remain Unknown. | High / Unknown | ● active (branch candidate) | [EXP-2023](../experiments/EXP-2023-rom2-owner-save-corpus/) |
| R2-SESSION-077 | A/C store mission 0/current kind 2 ID 1; B/D store mission 10/current kind 1 ID 10, supporting bounded city-like/mission-like keys without a proven native current pointer. | High / Medium / Unknown | ● active (branch candidate) | [EXP-2023](../experiments/EXP-2023-rom2-owner-save-corpus/) |
| R2-SESSION-078 | Player-list counts are 1/8/1/8; the first Player in each file has Group count 1, where unsupported ROM2 Group/actor programmes leave active-party membership Unknown. | High / Unknown | ● active (branch candidate) | [EXP-2023](../experiments/EXP-2023-rom2-owner-save-corpus/) |
| R2-SESSION-079 | A/C decoded documents are byte-equal despite campaign-tail differences; B/D's parsed first Player states match while head/bank/opaque bytes differ, without causal or actor-state interpretation. | High / Unknown | ● active (branch candidate) | [EXP-2023](../experiments/EXP-2023-rom2-owner-save-corpus/) |

### R2-SESSION-075

Four stable original snapshots have physical sizes A=6348, B=26886, C=6372 and
D=26503. The separate frozen prereg precedes every original content access.
Each capture streams SHA256 and an exclusive external copy after a flushed
before-read charge; original size/mtime before and after agree. The copied
revisions verify against those hashes before each parser run. Symbols have no
filename role or temporal meaning.

Python 3.12 and the bounded standard-library probe read the 16-byte envelope.
All four magic words are 0x26677342, versions are 0x0bad0002 and stored blob
ends equal 16 plus blob lengths. Blob lengths are 794, 21024, 794 and 20753.
Source-bounded literal/run decoding consumes every compressed byte and emits
4486, 72178, 4486 and 72178 bytes, exactly twice each declared word count.
No native executable, other save or asset is an input. Four capture and four
frozen parse keys use 8 of the 16-key cap; replays reuse those revisions.

**Confidence.** High for the four captured revisions' numeric framing and extent
agreement. Independent literal/run, truncated packet, output underflow/overflow,
blob-end and dual-domain byte-coverage controls discriminate a permissive scan
or discarded suffix. This is bounded structural decoding, not native execution.

**Unknown.** Whole document meaning, native load/acceptance, changed future
original revisions, multiplayer scope and save-point chronology.

### R2-SESSION-076

At the exact end of each envelope's 256-byte label, the inline store magic is
0x31415926. Store sizes are A/C=742, B=1050 and D=938; record counts are 22/28/22/28
and pool lengths are 10/126/10/14. R2-SESSION-021 and R2-ASSET-006 supply the
framing. No magic search identifies this boundary.

The following pair count is 1 and its row is (1,1), followed by two zero DWORDs.
Every scenario record has 4096 bank bytes, sixteen raw 20-byte grid cells,
a counted list of 24-byte ID/kind/raw16 records, and one current index.
Availability counts are 1/1/2/1. Every index is zero. Nine following cells each
have two zero WORDs and a zero byte length; the ninth ends exactly at EOF.
Bank offsets are 1828/22366/1828/21983. Physical coverage partitions every input
byte; raw extents remain explicitly distinguished from understood fields.

**Confidence.** High for exact physical order, counts and offsets on these four
revisions, with paired prior writer/reader grammar and independent synthetic
pool-length/file-truncation negatives. Unknown for raw payload semantics.
Native malformed-file responses are not measured by these controls.

**Unknown.** Registry values and references, pair meanings, grid cells,
availability raw16 payloads, general buffer grammar and full live restoration.

### R2-SESSION-077

A/C have document mission 0 and first incoming availability kind 2/ID 1.
B/D have document mission 10 and their sole incoming record kind 1/ID 10.
All current indices are zero. C additionally holds kind 1/ID 10 availability.
The exact nonzero banks are A:{768=10}, B:{754=1,768=10,769=1},
C/D:{768=10,769=1}; every other bank slot is zero in these revisions.

The comparison classifies A/C as city-like stored keys and B/D as mission-like
stored keys. R2-SESSION-023's selected initial kind-2/ID-1 and ordinary mission
paths and R2-ENGINE-048's location-ID relation support this bounded interpretation.
R2-SESSION-032..034 distinguish incoming index zero from a proven current-pointer
match and from native catalog-restored membership. No original code was run.

**Confidence.** High for literal header/record/bank values. Medium for the bounded
city-like/mission-like interpretation through the selected prior location grammar.
Unknown for the native current pointer and the owner's unmapped descriptions.
Synthetic mismatched kind/ID/mission and out-of-list index vectors remain Unknown;
label changes cannot influence classification.

**Unknown.** Which dialogue fired, filename-to-owner-description roles,
chronology, causality, catalog payload restoration, actual UI mode and universal
campaign schedules. Equal stage slot 768 does not establish equal complete state.

### R2-SESSION-078

The Player-list counts are A/C=1 and B/D=8. Only the first reference is reached:
new schema-1 class Player consumes shared class index 1, then object index 2 under shared archive-index framing
(SAV-ARCHREL-253, SAV-758). Those indices are protocol inference, not stored
index words. R2-SESSION-020 supplies its scalar widths, raw2560 block and following Group count.
Every first Player has Group count 1. The parsed decoded prefixes end at A/C=2707
and B/D=2708; the remaining 1779/69470 bytes are explicitly opaque.

The first Player name is represented by length/hash only. Its raw2560 hash and
saved self key 254852752 and stored +0x38 key 262270312 agree across the four.
No actor target is parsed or resolved. Archive object index, saved-address key,
list position and active-client role are separate questions. ROM1 Group, Token,
Unit and Human programmes and field meanings were not imported into ROM2.

**Confidence.** High for the literal first class/schema, prefix, counts, key
values and stopping offsets. First class/object indices are inferred through
the shared archive framing, corroborated only for this first object. Unknown for actor membership/state. Independent opaque fake
presence, edge, same-offset-key and relocation changes cannot produce a resolved
party. Unsupported class and unproved plain-index reference controls stop rather
than resynchronize. These test bounded reporting, not a ROM2 actor programme.

**Unknown.** Inline Group body, subsequent Players, actor references, hero/current
party, owned/equipped objects, stats, progression, world-present discriminator,
world objects, session, trailer and alignment inside the opaque remainder.

### R2-SESSION-079

The generator holds all four decoded documents from the individually ledgered
frozen reads and compares them directly in memory. A/C's 4486 bytes are equal,
although physical labels, inline-store hashes, bank slot 769 and availability
differ. Their decoded
SHA256 is 5224b9f1440e00b16dfa021486b8cceefd39d0523dea9f57dc03208c06556dcc.
B/D have equal parsed first Player state; first head DWORD B=11 and D=1 and
bank slot 754 B=1 and D=0 differ. Their opaque document hashes and inline-store
extents/hashes also differ. All six pairs are represented in the delta table.

Across all four, the first Player stored +0xa44 is A/C=1 versus B/D=2 and +0x41
is A/C=0 versus B/D=1. The name length/hash, raw2560 hash and other admitted
scalar values agree. The XOR-unmasked +0x3c and +0xa48 values are 1000 and 0;
no ROM2 gold, hero or entry-latch meaning is assigned.

**Confidence.** High for byte equality, literal parsed differences and hash
comparisons on the frozen population. A synthetic one-byte bank754 loss must
produce the exact bank.754 delta; an independent expected-value control kills
a wrapper mutation that erases the returned bank value. Unknown for opaque/actor-state meaning.

**Unknown.** The causes and order of differences, equal live gameplay state,
actor inventory/equipment/stats/progression and interpretation of opaque bytes.

## Four frozen first-Group boundaries

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-083 | Four frozen first-Player walks fit group count 1 and Group starts at 2707/2708; R2-SESSION-091 extends the first-member boundary conditionally, while complete extent and identity remain Unknown. | Medium | ✔ promoted (amended) | [EXP-2024](../experiments/EXP-2024-rom2-group-serialization/) |

### R2-SESSION-083

The exact frozen inputs A, B, C and D are verified by SHA256 from the same
buffers consumed by the instrument. Envelope lengths and source-bounded word
codec lengths agree. Their decoded sizes are 4486, 72178, 4486 and 72178.
Only the first serialized Player is walked, through its matching descriptor
digest, CString, published 51 scalar bytes and raw 2560 bytes.

A and C fit group count 1 at decoded offset 2703 and a first Group start at
2707. B and D fit count 1 at 2704 and start at 2708. The head CString length
explains the one-byte offset difference. A and C have equal decoded-document
hashes despite distinct physical revision hashes. This equality establishes
no time, filename, dialogue or owner-observation mapping. R2-SESSION-075,
R2-SESSION-078 and R2-SESSION-079 already report framing, count 1, the prefix
stopping offsets and A/C document equality. This result independently
reproduces those values and adds their link to the selected RU native inline
Group dispatch; count 1 is not a new corpus discovery.

**Confidence.** Medium for the conditional corpus fit. The scalar programme
is published authority; the selected RU native list confirms direct inline
Group dispatch. Both fresh replays reproduce each measured boundary and input
hash. The parser stops before the first unresolved embedded Group programme.
The offset/count fit and local dispatch supply no native identity relation
or complete Group encoding authority. Instrument sanity checks add no native
member-grammar evidence.

**Unknown.** The embedded Group programmes, first member offset, complete
Group extent and remaining Players; which Player is current; actual hero or
party; original acceptance, actor/World LOAD and post-load behavior.

**Amended.** R2-ENGINE-199 and R2-ENGINE-200 supply selected
embedded-programme authority; R2-SESSION-091 extends these same four frozen
first-Player walks to conditional first-member operation offsets 2795/2796.
The original prefix/count facts and grade are unchanged. Constructor
alternatives, short-read/transport/refill behavior, complete Group/member
extent, remaining Players and current-player/hero/party identity, original
acceptance and complete LOAD remain Unknown. The old stopping and
member-offset clauses describe the earlier partial population.

## Conditional RU first-member boundary

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-091 | Under selected RU constructor targets and complete successful archive transfer, four frozen first-Player walks give first-member operation offsets 2795/2796; short-read, transport/refill and LOAD remain Unknown. | Medium | ✔ promoted | [EXP-2025](../experiments/EXP-2025-rom2-group-embedded-programmes/) |

### R2-SESSION-091

The four frozen buffers are size/SHA256-verified from the same buffers
consumed by decoding. The published first-Player prefix gives Group starts
2707 in A/C and 2708 in B/D, as already reported by R2-SESSION-083 and
R2-SESSION-078. New native authority R2-ENGINE-199/200 supplies the selected
embedded load programmes; no prior decoded output seeds this walk.

Under that constructor-selected target and complete successful archive
transfer, both embedded counts are 0 in all four. Each programme consumes
2 bytes; the intervening raw request is 80 bytes. Member count 1 is at
2791 in A/C and 2792 in B/D. Its published u32 width places the first member
operation at 2795/2796. The walk stops there, before any member operation.
The pre-member extent is 84; including its count it is 88. These are
conditional physical boundaries, not decoded member identities or extent.

**Confidence.** Medium for this conditional fit. Both fresh runs reproduce
every consumed-buffer hash, count and boundary. The four zero-count cases
exercise neither nonempty embedded elements nor the extended-count branch.
The raw reader's short-return behavior and unread transport/refill paths
prevent native acceptance or unconditional LOAD authority. No observed
class, alias, current-Player or membership relation follows from the fit.

**Unknown.** Other constructed/runtime targets, incomplete transfers,
member reference/class/alias grammar and complete Group extent; remaining
Players, current participant, actual hero/roster/items/purse; original
acceptance, actor/World LOAD and post-load behavior.


## RU first Group member in four frozen saves

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-099 | In four frozen RU saves the first Group member is a new Human object, class index 3 and object index 4, whose 1218-byte payload ends at 4024 in A/C and 4025 in B/D. | High / Medium | ✔ promoted | [EXP-2026](../experiments/EXP-2026-rom2-member-programme/) |
| R2-SESSION-100 | The four first members each carry a Weapon at Unit+0x74 and five Armor objects in Humanoid slots 7..10 and 12; every other reference is null and no reference aliases an earlier object. | High | ✔ promoted | [EXP-2026](../experiments/EXP-2026-rom2-member-programme/) |
| R2-SESSION-101 | First-member bytes are equal in A/C and in B/D; A and B differ only in four raw Unit blocks. No field of the walked member is identified as the purse. | High / Unknown | ✔ promoted (amended) | [EXP-2026](../experiments/EXP-2026-rom2-member-programme/) |

### R2-SESSION-099

The walk starts at the first member operation that R2-SESSION-091 places
at 2795 (A/C) and 2796 (B/D), with the first Player as class index 1 and
object index 2. The tag is 0xffff: schema 1, name length 5, name Human.
The class takes index 3 and the object index 4. The payload starts at
2806/2807 and follows the Human programme (R2-ENGINE-208, R2-ENGINE-209,
R2-ENGINE-210). It ends at 4024/4025: 1218 bytes in all four. The next
free archive index is 13. The walk stops there; later bytes are not
interpreted.

**Confidence.** High for the byte fit: the nested class names Weapon and
Armor and four earlier-class tags 0x8007 fall exactly where the programme
predicts in all four buffers, the last at 3945/3946, so the anchors hold
through 3947/3948. The last 77 bytes follow the Armor width that the three
earlier 79-byte Armor intervals fix, the complete Armor CFG L2.01181 and
the complete Human CFG, which adds no bytes after Humanoid. Bytes after the
end are not parsed or checked. Two fresh replay roots
reproduce every product byte for byte. Medium for reading this as the
native LOAD result: it inherits the conditional R2-SESSION-091 framing,
assumes complete raw transfers, and the inline Group insertion call
L2.00361 after the member load is unread.

**Unknown.** Group bytes after the member; the second and later Players;
which member is the current participant; original acceptance and
post-load repair.

### R2-SESSION-100

Identical in A..D, with offsets for A/C (B/D one more):

| Reference | Start | Form | Class | Object index | Payload bytes |
|---|---:|---|---|---:|---:|
| Unit +0x74 | 3371 | new class 5 | Weapon | 6 | 103 |
| Weapon +0x88 | 3484 | null | | | |
| Unit +0x78 | 3486 | null | | | |
| Unit +0x68 | 3549 | null | | | |
| Humanoid slots 1..6 | 3606..3616 | null | | | |
| Humanoid slot 7 | 3618 | new class 7 | Armor | 8 | 77 |
| Humanoid slots 8, 9, 10 | 3706, 3785, 3864 | earlier class 7 | Armor | 9, 10, 11 | 77 each |
| Humanoid slot 11 | 3943 | null | | | |
| Humanoid slot 12 | 3945 | earlier class 7 | Armor | 12 | 77 |

The +0x20 reference counts of the Human, Weapon and Armor objects are 0.
All three counted word lists are empty. Gate +0x7c is 1 with a reference
count of 0; gate +0x140 is 0. No earlier-object form occurs, so no
reference points back to the Player, the Human or another object.

**Confidence.** High for these forms and counts in the four buffers.

**Unknown.** What Unit +0x74 and the twelve Humanoid slots mean for play,
for example wielded weapon or worn equipment; Item field meanings.

### R2-SESSION-101

All 219 recorded member fields have equal SHA256 in A and C, and in B and
D. Between A and B four fields differ: the base raw 12 bytes at pointer
+0x10, the 180 raw bytes at pointer +0x1c0, the 184 raw bytes at pointer
+0x1c4 and raw 4 at +0x50. Every scalar, string and nested object field is
equal. The packed u32 holds +0x14c = 21 (R2-ENGINE-105 names 21 as the
selected new-actor value) and the counted string at +0x80 has 5 bytes.

No walked field has a purse label, and none was matched to a gold value.
The four symbols have no established role.

**Confidence.** High for the equality measurements. Unknown for field
meanings, including stats, experience and money.

**Unknown.** Where the purse is stored; whether the Player prefix's
obfuscated fields hold it.

**Amended.** R2-SESSION-146 places the purse in the Player prefix at +0x3c;
R2-SESSION-144 and R2-SESSION-148 give the member's stats, experience and
items.


## Inn stage progression and early bank scope

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-107 | On the published fresh ordinary-departure path, bank768 progresses10→20→30→40 for IDs10/20/30; town2 is added at 30 and an admitted revisit after mission30 uses 40, independently of its catalog ID2. | High / Medium | ✔ promoted | [EXP-2027](../experiments/EXP-2027-rom2-inn-entries/) |
| R2-SESSION-108 | In the published EN/RU action populations for maps 10/20/30, only map20 has instant35, targeting772=1; their instant36 targets753..756, with no fixed inn completion-family target in those nodes. | High | ✔ promoted (amended) | [EXP-2027](../experiments/EXP-2027-rom2-inn-entries/) |
| R2-SESSION-109 | The named NewGame/Leave10/Leave20 and early-map35/36 writer path enables none of the 15 fixed EnterInn continuation stores at stages20/30; this bounded result does not establish all live bank states or exclude the dynamic tail. | Medium | ✔ promoted | [EXP-2027](../experiments/EXP-2027-rom2-inn-entries/) |
| R2-SESSION-110 | The selected initial kind3/topic10 TalkTo stores bank769=1 as well as admitting mission10; R2-SESSION-023's availability-rather-than-bank clause is partially retracted while its NewGame and Leave facts stand. | High | ✔ promoted | [EXP-2027](../experiments/EXP-2027-rom2-inn-entries/) |

### R2-SESSION-107

R2-SESSION-023 gives NewGame return bank768=10. R2-SESSION-049's ordinary
departure rule adds 10 iff the incoming ID is divisible by 10. Type2
departure writes no bank and preserves availability for ID2
(R2-ENGINE-144). Leave10 yields 20; Leave20 yields 30 and adds town2
(R2-ENGINE-146); Leave30 yields 40 and adds no town in its ID case.
R2-ENGINE-215 reads the resulting bank for any admitted EnterInn call.

Thus catalog ID2 first becomes available at bank stage30 on this named
path; an admitted revisit after Leave30 uses 40. There is no fixed
per-catalog stage mapping. Ordinary non-multiples of ten can change
completion slots without changing768.

**Confidence.** High for the conditional published transition algebra
and native selector. Medium for the composed campaign route: no native
playthrough or complete availability/event schedule was observed.

**Unknown.** Restored bank, unrestricted SetVar, other writers, arbitrary
availability restoration and actual scheduling of each town visit.

### R2-SESSION-108

The published R2-ENGINE-041 action/parameter/trigger measurements are
joined for 10.alm,20.alm,30.alm in each locale. Exact action populations
are 32,31,57; instant35 counts are 0,1,0 and instant36 counts4,6,8.
The sole early instant35 is map20 action index22/ID24, literal
slot772/value1. Trigger3 lists it at action position2 after IDs10 and 21,
under signed result(check3)<=result(check5). Check5 has constant4.
R2-ENGINE-043/045/046/059 supply the compiler, bank and trigger semantics.

Instant36 targets753/754 in map10,753..755 in map20 and 753..756 in map30.
Their modes and trigger conditions do not imply unconditional execution.
None of these complete selected35/36 node populations targets949,958,959,
970..973,980..983 or 989..992. Input hashes and every selected row regenerate
from the committed published measurements.

**Confidence.** High for the exact three-map/full-word population and
literal operands, independently of function recovery. This negative
does not cover other script operations, unit packet keys or indirect
bank writers. EN/RU matching data is not two native-code witnesses.

**Unknown.** Whether map20 trigger3 must pass before victory and whether
unreferenced map20 instant36 nodes execute by another route.

**Amended.** Both editions of mission 20 put the victory node on trigger 8 and the 772 write on trigger 3 (R2-ENGINE-041). Check 12 measures from unit 10001 to (42,10), check 3 to unit 62 (R2-ENGINE-1315, R2-ENGINE-4150). Bypassing the latter trigger in play remains Unknown. [EXP-2404 Q4](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q4).

### R2-SESSION-109

NewGame starts every relevant completion-family slot at 0. The named
Leave10/Leave20 path marks906/916, not 949,958,959,970..973,980..983 or 989..992.
R2-SESSION-108's early authored35/36 nodes do not target those families.
Client character-choice slots776/781 may each remain zero or become
nonzero. That does not satisfy an outer family predicate.

Stage20/30 blocks topics79/78/62 by the signed stage bounds. The named
state keeps all three NPC2022 prior-completion predicates false. Known
later positive writers are Leave53/62/63 for 949/958/959, Leave74..77
for 970..973, Leave84..87 for 980..983 and Leave93..96 for 989..992;
Leave60 writes 774=1 and Leave70 writes 770=1.

R2-ENGINE-221 separately establishes the dynamic tail: immediate
post-Leave20/currentID2 returns kind1/ID1. No statement that all
continuation output is absent is made. A synthetic stage20/currentID2
with 959=1 returns topic74, demonstrating the open bank-state alternative.

**Confidence.** Medium for campaign-state closure. The named writer
algebra and conditional static walks agree, but the published contracts
leave the live writer/reachability population open.

**Unknown.** Unrestricted SetVar, ScenarioLoad's raw bank, the packet
writer at 531+unit key, indirect aliases and later visits reached through
non-multiple-of-ten missions. A complete writer and available/TALK graph,
or an authorized original observation, would settle actual early states.

### R2-SESSION-110

The initial record constructorD2.00142 calls the catalog initializer
with type1,ID10 and objectD2.00143. In TalkTo's kind3 arm,D2.00138 first
calls AddMission(topic);D2.00144 reads that object's ID, and equality
atD2.00145 admits the bank769=1 store atD2.00121. Initial topic10
therefore mutates bank769 as well as availability. Topics30/31 do not
meet this equality. R2-SESSION-023's contrary clause is partially
retracted through the recorded correction; its exact DLL NewGame-return
and ordinary Leave facts remain unchanged.

**Confidence.** High for the measured constructor constants, native ID
getter and complete direct branch. Both DLL ranges reproduce and agree
under linear/recursive decoding. This is not a whole-client bank census.

## Remaining inn campaign stages and towns

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-111 | With incoming DWORD stage s, ordinary Leave31 and Leave32 preserve s, while Leave30 gives s+10 modulo 2^32. | High | ✔ promoted | [EXP-2028](../experiments/EXP-2028-rom2-inn-stages/) |
| R2-SESSION-112 | Named fresh paths that postpone mission50 permit town1 at stage10 and town2 at stages30/40/50/60/70 through NewGame and Leave10/20/30/40/60/80; this is not an exhaustive live stage set. | Medium | ✔ promoted | [EXP-2028](../experiments/EXP-2028-rom2-inn-stages/) |
| R2-SESSION-113 | Measured type2 town IDs1/2/3 use global bank768 dispatch; named pre-50 visits use town1 then town2, while a nonzero 775 restoration also appends town2 and town3 independently of stage. | High / Medium | ✔ promoted | [EXP-2028](../experiments/EXP-2028-rom2-inn-stages/) |
| R2-SESSION-114 | In each installed46-map ROM2 corpus, all 4 instant35 and 140 instant36 nodes have literal bank targets and none targets768 or 775; this negative excludes no other writer population. | High | ✔ promoted | [EXP-2028](../experiments/EXP-2028-rom2-inn-stages/) |

### R2-SESSION-111

Ordinary departureD2.00012 reaches tailD2.00026..D2.00200 after its
ID cases. A zero remainder from incoming ID divided by 10 executes
ADD DWORD[D2.00118],10 at D2.00201. ID30 always has zero remainder;
IDs31/32 never do. Their case bodies and the common prelude have no
other exact stage store. The prelude's indexed stores address bank[512+i]
and bank[532+i] for i=0..19, plus bank[896+ID] at D2.00120. For IDs30..32
these address slots512..551 and 926..928, never stage slot768.
Thus Leave30 maps s to s+10 as a DWORD; Leave31/32 preserve s.
R2-SESSION-112 grades composed route outcomes separately.

**Confidence.** High for this conditional algebra over any incoming DWORD.
The complete ordinary body and its resolved tables agree under recursive
and linear decoding. There are 216 native static stage/ID controls across
EN/RU, including zero, unsigned wrap, signed extremes and ID boundaries.
The result is not an assertion of a fixed mission order or incoming bank.

**Unknown.** Incoming stage and intervening writers in an actual playthrough.

### R2-SESSION-112

The positive named paths begin at NewGame stage10 with town1, select
initial mission10 through TALK, then leave town1 and depart10/20.
Leave10 produces stage20 with no remaining town on that path; Leave20
produces 30 and admits town2. Stage30 TALK admits30 and 31; departure31
admits32 without advancing stage. Leave30 produces 40. Stage40 TALK
admits40; Leave40 produces 50 and admits both 50 and 60. Postponing 50,
Leave60 produces 60 and admits80; Leave80 produces 70. Town2 stays
available through these visits. With no intervening stage writer, a
subsequent Leave31 or Leave32 after Leave30 would retain 40. This stage40
route composition is not a generated named visit. The generated
early-departure path retains 30 through Leave31/32.
Keeping31 pending until after Leave80 permits Leave31 and Leave32
at 70 without changing it on the generated postponed-side-mission path.

The measured town visits are town1/stage10 and town2/stages30,40,50,60,70.
NewGame stores 10 at D2.00202; each named divisible-by-ten departure
uses D2.00201. Type2 departure and complete TalkTo add no direct stage store.
The rawD2.00118-address scan covers all raw PE sections of each DLL,
including overlapping byte starts:12 hits per locale, every hit classified.
Two are exact-address stores, the named +10 and =10. It is not a complete
writer census: indexed SetVar, TalkTo's kind1 bank[511+low16] toggle,
bulk bank initialization/restoration, embedded aliases and packet531+key
are outside this selector. R2-ENGINE-221 bounds inn-emitted kind1 low IDs
to 1..20, so those words address slots512..531 rather than stage slot768.

**Confidence.** Medium for the composed positive paths and the conditional
stage40 outcome; the generated Leave31/32 path retains stage70. Every selected
mission admission, available ID and stage selection has a native local
contract and 52 generated path rows. The available/TALK model is deliberately
conditional, not a simulation of the client, an exhaustive graph or an
original playthrough. R2-SESSION-114 bounds authored35/36 writers separately.

**Unknown.** An exhaustive pre-50 stage set and maximum; complete SetVar
inputs, packet-key population, restoration, aliases and actual scheduling.
Close that writer/availability graph or record an authorized original route.

### R2-SESSION-113

The native constructors call initializerD2.00017 with type2 and IDs1,2,3
on objectsD2.00085,D2.00018,D2.00039 respectively. Constructor/call pairs
are D2.00203/D2.00204,D2.00016/D2.00084,D2.00205/D2.00206. Selected catalog
rebuild positions are 0,1,2. Type2 ID1 departure removes its available pointer;
ID2/3 departures preserve availability, as R2-ENGINE-144 states.

R2-SESSION-112's named fresh visits use town1/stage10 bodyD2.00207;
town2/stage30 bodyD2.00208; town2/stage40 bodyD2.00146;
town2/stage50 bodyD2.00155; and town2/stage60/70 bodyD2.00162.
EnterInn's selector is global bank768 for any admitted record. Town3
at the same stage would select the same body, with its currentID3
changing inner gates. Shared-body topic70 requires currentID3,771!=0
and 966=0; Leave50 is a named771=1 writer, not part of that pre-50 route.

Ordinary departure compares775 with 0 at D2.00209; JED2.00116 bypasses
restoration. Nonzero 775 reaches availability clearD2.00210, then
appends town2 at D2.00211 and town3 at D2.00212 before the ID switch.
Their push sites are D2.00213/D2.00214. This local contract is independent
of stage. It does not prove that775 is reached before 50 or that an
actual town3 visit occurs there. R2-SESSION-114 excludes authored35/36
as 775 writers only within its declared full-map population.

**Confidence.** High for the three positive constructor identities,
rebuild references, exact dispatch and conditional restoration additions;
Medium for their composed fresh availability and visit schedule.
All eight selected native bodies have complete linear agreement and
instruction-boundary controls. EN/RU code equality is one dependency.
Dynamic catalog mutation, restore scheduling and allocation remain open.

**Unknown.** Complete775/771 producers, arbitrary restored town membership,
pre-50 town3 admission and native visit acceptance. Closing those producers
or an authorized original observation would settle these alternatives.

### R2-SESSION-114

The full input population is 46 installed ALMs per locale from the hashed
scenario.res. Each has 1334 action and 986 check nodes in total; EN has 715
trigger nodes and RU714. All selected full-word action opcodes35/36 are
joined with all ten parameter rows. Their scalar0/1 types are 1 and their
values are outside the 8000..9999 register-reference interval, so every
selected target is literal under R2-ENGINE-044/045/046.

There are four instant35 nodes per locale: map20 action24 writes 772=1;
map50 action34 writes 780=1; map110 actions11/12 write779=0/1.
There are 140 instant36 nodes per locale, all with n1..4 and target752+n,
therefore753..756. None of these144 nodes targets768 or 775. Mission32
has no35/36 node. A separately labeled numeric-ID-below 50 subset is not
used as evidence of chronological pre-50 reachability.

**Confidence.** High for this exact population and bounded negative.
Two fresh r2script runs produce five TSVs equal byte for byte to each
other and EXP-2008's published measurements. Current full scenario.res
hashes match those inputs. The generator verifies hashes before reuse
and regenerates every join with source/instrument provenance. This census
is independent of function recovery but depends on the measured native
compiler semantics for 35/36. EN/RU agreement is not a second code witness.

**Unknown.** Other operation populations, indexed native or packet writes,
callbacks, raw restoration and arbitrary SetVar inputs. The census makes
no all-writer or complete-runtime-state claim.

## Town presentation route

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-115 | The published named fresh campaign path enters generic town 1 before Kaarg town 2; druid town 3 has conditional later admission, not an established exhaustive visit order. | Medium | ● active (branch candidate) | [EXP-2029](../experiments/EXP-2029-rom2-town-screens/) |

### R2-SESSION-115

R2-SESSION-107, R2-SESSION-112 and R2-SESSION-113 establish
the conditional named fresh visits: NewGame supplies town 1 at
stage 10; the initial TALK admits mission 10; ordinary departures
from missions 10 then 20 yield stage 30 and admit town 2. R2-ENGINE-231
identifies the selected town 1 art as generic and town 2 as Kaarg.
Town catalog ID and stage bank768 are separate selectors.

R2-ENGINE-146 adds town3 on ordinary Leave50. R2-SESSION-113
also establishes that nonzero bank775 restoration appends towns 2
and 3 independently of stage. Those positive additions do
not establish when a live player enters town 3. No new campaign
schedule or original playthrough is claimed by this experiment.

**Confidence.** Medium for the composed named route. It inherits
the published availability/admission boundaries of its cited
claims and adds measured client art binding. EN/RU agreement
does not create an independent playthrough witness.

**Unknown.** Exhaustive visit order, arbitrary restoration,
the complete bank775 producer graph and actual player acceptance. Close the
availability/event graph or record an authorized original route.

## Conditional druid campaign route

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-123 | Selected native campaign paths add druid town3 on ordinary Leave50 or nonzero bank775 restoration; the named fresh town1-to-town2-to-town3 route remains conditional. | High / Medium | ● active (amended, branch candidate) | [EXP-2031](../experiments/EXP-2031-rom2-town-views/) |

### R2-SESSION-123

Town3 constructorD2.00205 callsD2.00017 on objectD2.00039 with
type2 and ID3. InitializerD2.00017 forwards to field setterD2.00086,
which stores those arguments at record+0/+4. Catalog rebuildD2.00005
appends that object as its third initial record. GetterD2.00010 returns
type and D2.00011 returns ID.

The ordinary departure switch at D2.00024 sends incoming ID50 to
D2.00218, which pushes3 and calls AddTownD2.00031 at D2.00219.
The add helper scans catalog type2/ID3 and appends a matching record
only if its pointer is absent from availability, as R2-ENGINE-147 states.

Ordinary departure compares bank775 at D2.00209. The zero arm bypasses
restoration. The nonzero arm clears bank775 and availability, then
appends town2 at D2.00211 and positively identified town3 objectD2.00039
at D2.00212 before the incoming-ID switch. This addition is independent
of global stage768. Type2 departureD2.00013 removes availability only
for ID1 and clears current for every ID, preserving town3 availability.

EnterLocationD2.00006 stores its incoming pointer to currentD2.00007
and clears 16 topic slots. The selected setter has no admission test.
This does not establish the preceding client's actual acceptance.

R2-SESSION-107, R2-SESSION-112 and R2-SESSION-113 supply the named
fresh path through town1/stage10, missions10 and 20, then town2/stage30.
Combining that conditional path with the measured ordinary Leave50
addition supplies a later available druid town3, not a complete live
visit order. R2-SESSION-115 keeps the same scheduling boundary.

Evidence: evidence/measured/campaign/{inputs,bodies,controls,branches}.tsv and
selected native listings. All20 selected EN/RU bodies have complete
linear/recursive instruction agreement and no unresolved indirect edge.

**Confidence.** High for positively identified record fields and the
conditional additions, selector and type2 departure contracts. Medium
for the composed fresh campaign route. EN/RU code equality is one
dependency and supplies no original playthrough.

**Unknown.** Complete bank775 producers, arbitrary restored availability,
the client's accepted-visit conditions, actual town3 visit scheduling
and exhaustive town order. Closing the availability/caller graph or an
authorized original route would settle those alternatives.

**Amended.** R2-SESSION-155 extends the named fresh route with the town-3 SAV identity and current-ordinal boundary. Accepted visits, complete flag producers and exhaustive order remain open; the original conditional additions stand.

## Town-1 gate flag

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-127 | In both ROM2 Scenario.dll images bank slot 769 has one literal store, kind-3 topic-10 TalkTo, plus NewGame's clear and Load's raw restore; no indexed DLL store or client SetVar call site reaches 769. | High | ● active (branch candidate) | [EXP-2033](../experiments/EXP-2033-rom2-town-gate/) |
| R2-SESSION-128 | ROM2 flag 0x301 is 0 at the first town-1 entry of a new campaign, becomes 1 after the stage-10 inn talk with topic 10, is never cleared later, and travels in the SAV as ScenarioSave bank offset 0xC04. | High / Medium | ● active (branch candidate) | [EXP-2033](../experiments/EXP-2033-rom2-town-gate/) |

### R2-SESSION-127

Flag 0x301 is bank slot 769, address `D2.00222` (bank base `D2.00003`,
1024 DWORDs). Population: every byte start in every section of the EN and
RU `Scenario.dll` images, every bank operand of their linear `.text`
sweeps, and every `.text` call or store through the client's eighteen
ordinal cells in both `allods2.exe` images.

- The raw scan finds the slot address once per image, at `D2.00121`:
  `mov [D2.00222],1` in the TalkTo kind-3 arm, after AddMission(topic)
  and an equality with the ID of object `D2.00143` (R2-SESSION-110). That
  object has raw references only at its constructor, the catalog rebuild
  and the getter; its field setter `D2.00086` has one caller, the
  initializer, which passes type 1 and ID 10.
- Bulk writers: NewGame clears 4096 bytes at `D2.00223`; Load reads 4096
  bytes into the bank at `D2.00224`. Save writes the same 4096 bytes at
  `D2.00225`.
- Indexed stores and their slot ranges: SetVar export `D2.00226` (client
  index); EnterLocation `D2.00227` (752..767); Leave and NewGame loops
  `D2.00228`, `D2.00229`, `D2.00230`, `D2.00231` (512..551); ordinary Leave
  `D2.00120` (896+ID; 769 needs ID -127, and all 52 record constructors pass
  positive constant IDs); TalkTo kind-1 toggle `D2.00199` (511+low16; the
  inn emits hire IDs 1..20, R2-ENGINE-247).
- The client calls SetVar from eight `.text` sites per locale (EN
  `L2.00917`, `L2.00918`, `L2.00919`, `L2.00920`, `L2.00921`, `L2.00922`,
  `L2.00923`, `L2.00924`). Their indices are 531+key for key 1..20, 776,
  781 and the literal targets of script instants 35 and 36. Over the 46
  installed maps of `scenario.res` per locale, none of those targets is 769
  (R2-SESSION-114).
- The client reads 0x301 at three sites per locale: EN `L2.00925` (gate
  click), `L2.00926` (gate helper) and `L2.00927` (gate hover); RU
  `L2.00928`, `L2.00929`, `L2.00930`.
- The module handle the ordinal bindings read (EN `L2.00390`, RU
  `L2.00391`) has 21 raw references per locale, all within EN
  `L2.00931..L2.00932` / RU `L2.00933..L2.00934`, the span that holds the
  ordinal bindings. No other client code reuses that handle.

All eleven DLL bodies are equal in EN and RU, address for address.

**Confidence.** High for the searched population. The raw scan and the
operand census exclude a second literal or indexed DLL writer; the call-site
census excludes a client SetVar to 769 through the ordinal cells.

**Unknown.** A second load of `Scenario.dll` by name through LoadLibrary or
GetModuleHandle, and scripts outside the 46 installed maps. A census of
module-name strings and their loader calls would settle the first.

### R2-SESSION-128

1. NewGame clears the bank, leaves slot 768 = 10 and enters type-2 ID 1
   (R2-SESSION-023). Slot 769 is 0 at the first town-1 entry. The gate
   helper selects T08, the guard reverses and a gate click shows
   `plagatguard` (R2-ENGINE-243, R2-ENGINE-241).
2. The stage-10 inn offers NPC 517 with kind-3 topic 10 (R2-ENGINE-247).
   That talk stores 1 (R2-SESSION-127). None of the other kind-3 topics is
   10 (R2-ENGINE-229).
3. No writer stores 0 afterwards. Only NewGame and Load replace the slot.
4. Leaving town 1 removes ID 1 from availability (R2-SESSION-023); the named
   fresh path does not return to town 1 (R2-SESSION-112).

ScenarioSave writes the raw bank first (R2-SESSION-021), so slot 769 is at
byte offset 0xC04 of that record, and ScenarioLoad restores it. Owner saves
B, C and D of R2-SESSION-077 hold 769 = 1; A holds 0.

**Confidence.** High for the static order, the absence of a later clear in
the searched population and the SAV position. Medium that the stage-10
talk with NPC 517 is the only way the value becomes 1 in play: live inn
admission of that speaker is not observed.

**Unknown.** The live order of inn talks and gate clicks in play. An
authorized runtime trace would settle it.

## Character generator state at town 1

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-131 | After the ROM2 generator, a town-1 save carries slots 776 (mage) and 781 (female) at bank offsets 0xC20/0xC34 and the Player gold 1000 at +0x3c; the hero record's SAV bytes remain Unknown. | High / Medium / Unknown | ● active (amended, branch candidate) | [EXP-2035](../experiments/EXP-2035-rom2-chargen/) |

### R2-SESSION-131

Detail Accept in campaign mode calls the DLL SetVar with (776, 1 when the
code has 0x40) and (781, 1 when it has 0x80) (R2-ENGINE-283). SetVar
stores a DWORD at bank base `D2.00003` + 4·index (R2-ENGINE-045), the
same base ScenarioSave transfers as 4096 bytes (R2-SESSION-031), so the
two choices sit at bank offsets 0xC20 and 0xC34.

Gold is owner Player +0x3c: shop buy `L2.00831` compares q·P with hero
owner (+0x14) +0x3c and debits it. Player constructor `R2.0079` writes 0;
server get-or-create `L2.00195` (RU `L2.00196`) sets +0x3c to 1000 when it
is 0. The four frozen saves store 1000 at the first Player's +0x3c
(R2-SESSION-079). No selected generator body writes gold.

The client session (`L2.00805`) stores difficulty index+1 at +0xd8. The
hero's attributes, skills, HP, mana and items belong to the actor in the
Player's group (R2-ENGINE-105; group count 1, R2-SESSION-078), whose
serialized bytes remain unidentified (R2-SESSION-083, R2-SESSION-091).

**Confidence.** High for the slot offsets: both addresses are the same
installed base. Medium for gold 1000 at town 1: the static setter and
the four saves agree, but the get-or-create call order before the first
save was not traced. Unknown for the hero record and the difficulty in
the SAV.

**Unknown.** Which SAV bytes carry the actor and whether +0xd8 is saved;
a save written after a known attribute redistribution would settle the
first. Whether `L2.00195` runs before the first save; a census of its
call sites would settle gold 1000.

**Amended.** R2-SESSION-144, R2-SESSION-145 and R2-SESSION-148 identify the
hero record in the SAV: the first Group member. R2-SESSION-146 gives the
gold position.

**Amended.** R2-ENGINE-4585: a census of the immediate form finds one store of 1000 to +0x3c per client image (EN `L2.19392`, RU `L2.19393`) and two in RU `a2server.exe` (one unconditional, `L2.19395`); the heap routine's test covers the reused "Self" Player too; a loaded character file then replaces the purse unbounded (load order: Medium).

## Cheat state persistence

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-135 | The ROM2 cheat flag, Player byte +0xa78, is absent from the SAV Player body and zeroed by the constructor; a campaign load recreates the server in mode 2, so the unlock must be typed again. | High / Medium | ● active (branch candidate, amended) | [EXP-2036](../experiments/EXP-2036-rom2-cheats/) |
| R2-SESSION-136 | ROM2 cheat money (Player +0x3c) is saved and loaded; +god, inventory and spellbook fields are in unit serializer L2.01090; the map-reveal global is not saved and is reset at application message 0x421. | High / Medium / Unknown | ● active (amended, branch candidate) | [EXP-2036](../experiments/EXP-2036-rom2-cheats/) |

### R2-SESSION-135

The EN Player serializer `R2.0084` names no +0xa78 among its memory
displacements and added offsets; its fields match R2-SESSION-020's list
for RU `R2.0085`, which has no +0xa78 either. The only stores to +0xa78 are the constructor's 0 (`L2.01039`, RU
`L2.01091`), the unlock's 0xff and `#kill cheaters`' 0 (R2-ENGINE-297). The
load path `L2.00826` sets application mode 2, creates the server with it
at `L2.01005`, which leaves +0x74 clear (R2-ENGINE-296), and then passes
application +0x248, the save file name (R2-ENGINE-271), to the server's
`L2.00289` (`L2.01092..L2.01093`).

**Confidence.** High that a SAV does not carry the flag. Medium that LOAD
builds the Player through that constructor, so that a loaded Player starts
locked on the inherited campaign path. Medium that
`L2.00826` is the LOAD path: it rests on the save-name hand-off and
R2-ENGINE-271.

**Amended.** EN LOAD of a new Player record follows class +0xc to L2.00193 and constructor R2.0079. Store L2.01039 clears +0xa78 before deserialization. Existing references reuse their object. [EXP-2404 Q6](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q6).

### R2-SESSION-136

| State | Serializer | Reach |
|---|---|---|
| Money +0x3c (`#create Gold`, `#pickup all`) | Player body, XOR 0x5c073f4d (R2-SESSION-020) | saved and loaded |
| +god words and bytes +0x102..+0x113 | unit serializer `L2.01090` transfers +0xd4..+0x113 raw through `L2.01094`, store and load | Medium |
| Inventory +0x7c, spellbook +0x140 | named by `L2.01090`; bag, item and effect bodies in R2-SESSION-165; spell bodies not read | Medium |
| Map reveal `L2.00989` | none of the 7 instructions naming it is in a serializer; `L2.01095` in the 0x421 arm `L2.01096` stores 0 | not saved |
| Summoned and killed units, debug toggles | not read | Unknown |

**Confidence.** High for money and the map-reveal global. Medium for the
unit rows: the class that writes the hero's unit into a SAV is not
established (R2-ENGINE-192), and the `&YA1` roots `Character`, `SpellBook`
and `Inventory` were not read. Unknown for the rest.

**Unknown.** The hero's SAV path; reading the Group member class and the
`&YA1` writers would settle it. Whether the client grid +0x80 reveal bits
persist.

**Amended.** R2-SESSION-165 reads the bag, Item and Effect programmes
behind the Inventory row.

## Tip state persistence

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-140 | No ROM2 tip state is saved: TipsMode lives in the registry, and the shop and generator latches and every panel pointer live in room objects that each entry resets, so SAVE and LOAD neither keep nor reset a tip. | High / Medium | ● active (branch candidate) | [EXP-2037](../experiments/EXP-2037-rom2-tips/) |

### R2-SESSION-140

The 21 instructions per client naming TipsMode lie in the twelve
creation sites, retext sites 7, 9 and 10, the pre-create paint, the 0x45b
arm, the default constructor, the options bodies, the registry store and
the panel checkbox (R2-ENGINE-273, R2-ENGINE-311). None lies in a SAV
writer or reader.

The tip state is the panel fields (square +0x200, inn +0x80, shop +0x88,
generator +0x80 and +0x1f8), the shop latch +0x8c, the detail latch
+0x100 and the pre-create stage +0x218 (R2-ENGINE-310). Every room entry
or generator activation either overwrites each of them or deletes the
panel it holds and clears it. On the path without a build the square
enter reads +0x200 (EN `L2.01268`), removes and deletes that panel, and
then writes 0 (`L2.01269`). A value restored by LOAD therefore could not
show a tip.

**Confidence.** High for the TipsMode reference census and the
entry-time resets. Medium that no SAV serializer copies those room
fields: the save driver's callees were not read in full
(R2-ENGINE-271).

## Hero record values

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-144 | The four frozen RU town-1 saves hold one Start_MF hero: Body/Reaction/Mind/Spirit 41/34/24/17, Axe 20 and Shooting 10, experience 7320, HP 149/149, mana 0/0, speed 18. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-2038](../experiments/EXP-2038-rom2-hero-fields/) |
| R2-SESSION-145 | In the four frozen RU saves the hero's saved address equals Player +0x38, and the Player's saved address equals hero +0x14 and Group +0x44. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2038](../experiments/EXP-2038-rom2-hero-fields/) |
| R2-SESSION-146 | The four frozen RU saves store Player +0x3c at decoded offset 113 (A/C) and 114 (B/D) as 1543978149, which unmasks to gold 1000. | High | ✔ promoted (branch candidate) | [EXP-2038](../experiments/EXP-2038-rom2-hero-fields/) |
| R2-SESSION-147 | In the four frozen RU saves the first Player ends 48 bytes after its only member: Group +0x1c 0, +0x40 0, +0x44 the Player address, then 36 raw bytes, at 4072 in A/C and 4073 in B/D. | High / Unknown | ✔ promoted (branch candidate) | [EXP-2038](../experiments/EXP-2038-rom2-hero-fields/) |
| R2-SESSION-148 | In the four frozen RU saves the hero holds a Weapon at +0x74 and Armor in slots 7, 8, 9, 10 and 12, each Armor's +0x58 equal to its slot; item identities are Unknown. | High / Unknown | ✔ promoted (branch candidate) | [EXP-2038](../experiments/EXP-2038-rom2-hero-fields/) |

### R2-SESSION-144

The first Group member (R2-SESSION-099) read under R2-ENGINE-319..322
holds, equal in A..D:

| Field | Value |
|---|---|
| +0xc row, +0xe class code | 26 (Start_MF), 0x21 (male fighter) |
| Body, Reaction, Mind, Spirit +0x84..+0x8a | 41, 34, 24, 17 |
| skills General, Blade, Axe, Bludgeon, Pike, Shooting +0xa8..+0xb2 | 0, 0, 20, 0, 0, 10 |
| base school skills +0x118..+0x120 | 0, 20, 0, 0, 10 |
| main skill +0x23c | 2 (Axe) |
| experience +0x240..+0x250, total +0x130 | 0, 5727, 0, 0, 1593; 7320 |
| +0x1c | 57 |
| HP +0x94/+0x96, mana +0x9a/+0x9c | 149/149, 0/0 |
| speed +0x8c, sight +0xa4 | 18, 1617 |
| +0xbe, +0xc0, +0xc4..+0xcc | 42, 4, 8 each |
| modifiers +0xf4, +0xf5, +0xfe, +0x100 | 6, 7, 31, 4 |
| +0x49, +0x4a, +0x4b, +0x4c | 1, 1, 32, 0 |
| +0x134, +0x135, +0x12c, +0x14c | 8, 4, 1, 21 |
| +0x8e, +0x90, +0x92, +0x98, +0x9e, +0xa6 | 246, 246, 411, 100, 50, 75 |
| bag gate +0x7c, spellbook gate +0x140 | 1 with no reference, 0 |

The attributes differ from the Start_MF row (40/36/25/17, R2-ASSET-076)
and give ΣF = 93+35+9+3 = 140 under R2-ENGINE-287. E(20) = 5727 and
E(10) = 1593. +0x1c = trunc(0.01·5727) is the template-time value
(R2-ENGINE-320). The R2-ENGINE-290 formulas with Body 41, Reaction 34,
Mind 24, Spirit 17 and experience 7320 give HP 149, speed 34/5+12 = 18,
sight trunc((58/25+4)·256) = 1617, +0xbe 34/3 = 11 plus modifier 31, and
resistances 17/2 = 8. +0x98 = 100 equals the inner term trunc(41·2 +
log1.1(7320/5000+1)·2) of the HP formula. A/C and B/D differ in
[+0x1c0]+0xa (18 against 16), +0x50 (11 against 12) and the raw blocks of
R2-SESSION-101.

**Confidence.** High for the stored values and the arithmetic matches.
Medium that the attributes, skills, experience, HP, mana, speed, sight,
defence and resistances are the generator's output: they match the
generator arithmetic, but no capture tied a save to its generator inputs.
Two observations stand against the whole record being unchanged generator
state. Template load stores the suffix number 5 into +0x4b after the
parameter routine stores the face, and the saves hold 32
(R2-ENGINE-319). Recompute stores the low byte of +0x8c into
[+0x1c0]+0xa unconditionally (`L2.01329`..`L2.01330`); all four saves hold
+0x8c = 18, and B/D hold [+0x1c0]+0xa = 16, so in B/D that byte was
written after the last recompute or +0x8c changed without one. Unknown
for +0x4b = 32 and for B/D [+0x1c0]+0xa = 16.

**Unknown.** The writers of +0x8e, +0x98 and +0x9e; the meaning of the
Unknown positions in R2-ENGINE-319..322; the cause of the A/B difference
in [+0x1c0]+0xa.

### R2-SESSION-145

Every save stores the hero's own address 262270312 in its Unit base and
the Player's own address 254852752 in the Player prefix (R2-ENGINE-323).
Player +0x38 holds 262270312; hero +0x14 and Group +0x44 hold 254852752.
On load these map to the hero and the Player.

**Confidence.** High for the equal values at the read positions in all
four saves. Medium for the mapping on load: the load arms pass these
values to `L2.01168` and `L2.01323` (R2-ENGINE-323), which were not read.

**Amended.** In EN the load maps Group +0x44 to the registered Player, or to 0
when that Player comes later or not at all (`R2-SESSION-1292`).

### R2-SESSION-146

Player body `R2.0085` writes +0x3c after u16 +0x30 (R2-ENGINE-323). The
stored u32 is 1543978149 in A..D at decoded offset 113 in A/C and 114 in
B/D; XOR 0x5c073f4d gives 1000, the gold of R2-SESSION-131 and
R2-SESSION-136. +0xa48 follows at 119/120 and unmasks to 0.

**Confidence.** High: the position follows from the walked prefix and the
transform from `L2.01271`.

### R2-SESSION-147

The member payload ends at 4024 (A/C) and 4025 (B/D). Then:

| Field | A/C | B/D | Value |
|---|---|---|---|
| Group +0x1c | 4024 | 4025 | 0 |
| Group +0x40 | 4028 | 4029 | 0 |
| Group +0x44 | 4032 | 4033 | 254852752 |
| Player [+0x34] raw 36 | 4036 | 4037 | 2 nonzero bytes |

The first Player ends at 4072 (A/C) and 4073 (B/D). The documents are 4486
and 72178 bytes. The next u16 is 0x8001 in B/D, the tag of an earlier class
with index 1 (R2-ENGINE-207), which the eight-Player B/D documents fit as a
second Player; A/C hold 0x0000 there.

**Confidence.** High for the grammar and the offsets. Unknown for what
follows the first Player.

**Unknown.** The structure after 4072/4073 and the meaning of the 36
bytes.

### R2-SESSION-148

| Reference | Class | Object index | +0x0c | +0x1c | +0x4a | +0x58 |
|---|---|---|---|---|---|---|
| hero +0x74 | Weapon | 6 | 18 | 700 | 30 | 1 |
| slot 7 | Armor | 8 | 15 | 38 | 16 | 7 |
| slot 8 | Armor | 9 | 19 | 700 | 100 | 8 |
| slot 9 | Armor | 10 | 22 | 300 | 40 | 9 |
| slot 10 | Armor | 11 | 26 | 200 | 10 | 10 |
| slot 12 | Armor | 12 | 30 | 400 | 50 | 12 |

Values are equal in A..D. Armor equip writes slot +0x208+4·(armor +0x58)
(R2-ENGINE-322), and each Armor's +0x58 equals the slot it is saved in.
The weapon's +0x58 = 1 adds 0 to hero +0x12c.

**Confidence.** High for the values and the slot match. Unknown for item
identities: +0x0c, +0x1c and +0x4a were not tied to an item table.

**Unknown.** Which items these are; reading the Item base writers or an
item table would settle it.

## Automatic-casting preferences

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-150 | EN Player +0x34 stores 36 preference bytes. EN/RU application AutoCasting at +0x24 wins on delivered mission setup (Medium). | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2042](../experiments/EXP-2042-rom2-autocast/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-150

EN Player serializer excerpt `L2.01534..L2.01535` passes
`[Player+0x34]` and the archive to `L2.01536`. That complete body writes
or reads `0x24` raw bytes from its object, using archive mode `L2.01537`
and transfer calls `L2.01538` / `L2.01539`. The object block therefore
includes byte `+0x20`. RU support reads that byte via actor owner pointer
`+0x14`, Player preference pointer `+0x34` (R2-ENGINE-346).

EN `L2.01540` / `L2.01541` and RU `L2.01542` / `L2.01543` transfer
four bytes of application preference `+0x24` under registry value name
`AutoCasting`. This is a DWORD, not an actor byte. R2-ENGINE-345 gives its
constructor value and cycle masks. A key/option sender passes it with the
current Player ID; the receiving copy into live Player byte `+0x20` was
not read. Do not equate the application DWORD with a SAV offset.

**Acquisition support.** The [clause table](../experiments/EXP-2042-rom2-autocast/evidence/support-other.tsv)
records width/direction arms in navigation run 10 (run-end minimum 55), the
Player call in run 11 (68), and the RU reader in run 5 (19). RU registry
code and strings join by run 5; generation supplies both EN registry arms
by 121. The containing record reuses R2-SESSION-020 at base `77b94c82`.
Local High, semantic-join Medium and lifecycle Unknown remain. Late
reproduction supplies no High rationale.

**Confidence.** High for local block width, direction arms and registry
transfer width/offset. Medium for AutoCasting's complete SAV identity:
the EN Player call and RU preference reader are separate locale witnesses,
and receiver/load-time application paths were not read. Existing Player
serialization establishes the containing record (R2-SESSION-020); an
absolute decoded SAV offset is not supplied.

**Unknown.** Indirect writes and sends lost before delivery.

**Amended.** EN and RU town LOAD retains the saved mask on the paths read. Return keeps the current mask. Mission setup sends the application byte, which wins on delivery (EN R2-ENGINE-5280). [Static case 18](../experiments/EXP-2407-runs-2c/EXP-2407.md#q18) (Medium). This narrows the body's statements that the receiving copy and the lifecycle were not read: the receive arm and the town and mission paths are read now (Medium).

## Automatic-casting constructor and lifetime sources

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-152 | RU Player construction stores 0xff in preferences byte +0x20; its Player serializer transfers that byte within a 36-byte block. This is separate from the application default DWORD 0x19. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2044](../experiments/EXP-2044-rom2-autocast-scope/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-153 | RU selected mission setup sends the application AutoCasting value. Delivery overwrites the saved byte (Medium). | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2044](../experiments/EXP-2044-rom2-autocast-scope/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-152

Player constructor R2.0080 allocates 0x24 bytes, calls L2.01591 at
L2.01592 and stores its result in Player+0x34 at L2.01593. Preference
constructor L2.01591 explicitly stores byte+0x20 = 0xff at L2.01594.
The zero-fill-shaped helper call is not needed to establish that store.
Application preference constructor 0x19 is R2-ENGINE-345, a different object.

RU Player suffix L2.01595..L2.01596 passes Player+0x34 to R2.0175.
That serializer transfers 0x24 bytes in either archive direction and includes
byte+0x20. The paired EN preferences serializer has the same block width.
R2-SESSION-150 supplies the containing ordinary SAV join. A Player preference
therefore has constructor and archive inputs; the final live value cannot be
read from the application constructor alone.

**Confidence.** High for the RU constructor store and selected serializer
width/caller. Medium for ordinary SAV identity through the reused containing
record. Unknown for the final value in a new game or after cold LOAD.

**Unknown.** Final scheduling for a new game and competing indirect writes.

**Amended.** R2-SESSION-562: EN Player preference mask [+0x34]+0x20: one store through that load in the sweep, L2.08856, writing message byte +0xe; the RU constructor gives 0xff and the archive read replaces the 0x24-byte block.

**Amended.** R2-ENGINE-2459: Player +0x34 holds a pointer to a separate 0x24-byte object; the constructor `L2.01591` fills it with 0 through `L2.00342` and stores +8 = +9 = 0, +0x1f = 2, +0x20 = 0xff. The pair scan in RU finds the byte stores `L2.06073`, `L2.11461`, `L2.11462` and `L2.11463` besides the archive; no return-to-town writer is read. RU, Medium.

**Amended.** EN and RU town LOAD retains the saved mask on the paths read. Return keeps the current mask. Mission setup sends the application byte, which wins on delivery (EN R2-ENGINE-5280). [Static case 18](../experiments/EXP-2407-runs-2c/EXP-2407.md#q18) (Medium).

### R2-SESSION-153

RU excerpt L2.01597..L2.01598 invokes several view setup senders,
loads global preference DWORD L2.01504 at L2.01599 and calls L2.01562
on application view+0xd0 at L2.01600. This is a possible application-to-Player
refresh. R2-ENGINE-361 supplies the local receiving byte copy; it does not
establish the complete subtype route or when this setup is reached.

The inherited registry input remains a four-byte AutoCasting value at
application preferences+0x24 (R2-SESSION-150). R2-SESSION-152 adds a different
Player constructor default and serialization source. The setting has both
install-level configuration and Player/save carriers; declaring exclusive
install, Player or SAV ownership would omit one of those observed carriers.

**Confidence.** High for the selected RU global load/sender call. Medium
for its mission setup interpretation. Unknown for entry reachability,
transition preservation and cold-load precedence. No preference-writer census
or native lifecycle observation was made.

**Unknown.** New-game delivery order outside the mission setup path.

**Amended.** R2-SESSION-600: in EN the setup call is straight-line code after the type-0x04 send.

**Amended.** EN and RU town LOAD retains the saved mask on the paths read. Return keeps the current mask. Mission setup sends the application byte, which wins on delivery (EN R2-ENGINE-5280). [Static case 18](../experiments/EXP-2407-runs-2c/EXP-2407.md#q18) (Medium).

## Druid town bank and SAV identity

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-154 | EN/RU ScenarioSave/Load transfers bank 770 at prefix +0xc08. EN cold LOAD shows the fourth Druid category for 1 or 2. Stock also depends on the saved grid and fill (Medium). | High / Medium / Unknown | ● active (amended, branch candidate) | [EXP-2045](../experiments/EXP-2045-rom2-druid-town-remainder/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-155 | The named fresh route offers towns 1, 2, then 3 on Leave50; SAV availability stores town 3 as ID 3, kind 2, with a list ordinal rather than a fixed current-town value. | High / Medium / Unknown | ● active (branch candidate) | [EXP-2045](../experiments/EXP-2045-rom2-druid-town-remainder/) |

### R2-SESSION-154

The first ScenarioSave `D2.00102` transfer writes 4096 bytes from
`D2.00003` through stream virtual slot +0x40 at `D2.00247`.
ScenarioLoad `D2.00103` reads 4096 bytes into that same bank through
slot +0x3c at `D2.00248`, before catalog-list reconstruction.
Slot 770 therefore occupies bytes 3080..3083 (`0xC08..0xC0B`) relative
to this Scenario record's bank prefix. This is not an absolute SAV-file offset.

The paired positive transfer restores the saved slot; a new mission result
or script is not required by this transfer. R2-ENGINE-367 names NewGame
reset and selected later writers. R2-SESSION-031 gives the prefix grammar;
R2-SESSION-033 separates bank transfer from availability reconstruction.

Evidence: EN/RU `evidence/measured/g1/` NewGame-Save-Load and
GetVar-SetVar listings. The selected complete transfer is static evidence.

**Confidence.** High for byte counts, order and slot-offset arithmetic.
Unknown for I/O success, delivered cold LOAD and intervening client writes.
Paired code agreement is one dependency.

**Unknown.** Alternate routes, later edits and a saved shop with a different stock mask.

**Amended.** EN cold LOAD shows the fourth Druid category for both 770 values. Ordinary 1 leaves it empty and 2 admits stock if the matching grid was saved and filled. [Static case 30](../experiments/EXP-2407-runs-2c/EXP-2407.md#q30) (Medium).

### R2-SESSION-155

R2-SESSION-107/112/113/115/123 supply the named fresh route: NewGame
offers town 1 at stage 10; initial TALK admits mission 10; town-1 departure
removes that town; Leave10 gives stage 20; Leave20 admits town 2 at stage 30.
The named continuation takes Leave30, then Leave40, which admits missions
50 and 60. Ordinary Leave50 adds town 3. With no intervening stage writer,
that continuation reaches stage 60. Playing or postponing other admitted
missions can change the stage or timing; this is not an exhaustive order.

Town-3 constructor `D2.00205` supplies kind 2, ID 3 for object `D2.00039`.
Leave50 calls AddTown(3) at `D2.00219`. Nonzero bank 775 restoration clears
that flag and can append towns 2 and 3 independently of stage. Its complete
producer set remains Unknown; bank 775 is not necessary for the named Leave50.

The availability writer emits each record as u32 ID, u32 kind, raw 16 bytes.
Town 3 is consequently ID 3 followed by kind 2, not one exclusive bank flag.
The final current value is an availability-list ordinal with default zero;
it is not a fixed value 3 for town 3. The reader matches catalog kind/ID and
deduplicates pointers; it does not copy the raw 16 payload bytes into the
selected catalog object (R2-SESSION-032/033/034).

Evidence: `evidence/measured/g1/` town3-constructor, AddTown, Leave50,
restore-towns, record-fields-and-serialization and NewGame-Save-Load
listings in EN/RU. The early route reuses the cited claims' evidence.

**Confidence.** High for the local addition and record identity/width.
Medium for the conditional composed fresh route and full restored membership.
Unknown for accepted visits and allocation/I/O behavior. EN/RU selected
DLL paths agree; no original playthrough supplies an independent witness.

**Unknown.** All bank 775 producers, exhaustive mission/town order,
accepted town-3 entry, arbitrary restored lists and post-load scheduling.
Close the availability and admission caller graph, or have the owner follow
the named fresh route through Leave50 and enter town 3 before and after a
cold LOAD. No original game was launched.

## Town shop stock and saved state

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-156 | Selected EN/RU ScenarioSave/ScenarioLoad transfer town-2 shop parameters at relative prefix 0x10a0..0x10ef and town-3 parameters at 0x10f0..0x113f. | High | ● active (branch candidate) | [EXP-2046](../experiments/EXP-2046-rom2-town-shops/) |
| R2-SESSION-157 | Current shop-stock persistence and SAV bytes remain Unknown after the selected owner/base serializers and Scenario record transfers; cold LOAD was not run. | Unknown | ● active (branch candidate, amended) | [EXP-2046](../experiments/EXP-2046-rom2-town-shops/) |

### R2-SESSION-156

EN/RU ScenarioSave D2.00102 first transfers 0x1000 bank bytes, then four rows of four 0x14-byte cells from D2.00104. Row stride is 0x50; cells are transferred in row-major order through stream slot +0x40. ScenarioLoad D2.00103 has the same loop and widths through slot +0x3c.

For location L and category C, the relative prefix start is 0x1000 + L*0x50 + C*0x14. Location 2 therefore occupies 0x10a0..0x10ef and location 3 occupies 0x10f0..0x113f, inclusive. R2-ENGINE-263, R2-ENGINE-329 through R2-ENGINE-331 and R2-SESSION-031 establish the record meanings and preceding bank.

**Confidence.** High for these selected paired transfers and integer offsets. Committed EN/RU listings show complete requested Save/Load spans and equal loop operands. This is a positive transfer contract, not an absence census.

**Unknown.** Absolute SAV-file offsets, arbitrary loaded record values, delivered cold LOAD and subsequent writers. These bytes hold assortment parameters, not an identified list of current stock objects.

### R2-SESSION-157

The selected EN owner table L2.01635 binds serializer slot +8 to L2.01658. That body calls L2.01659 and transfers owner+0xc0. Neither selected body directly accesses owner+0x6c, where the constructors in R2-ENGINE-374 store the shop pointer. The separate serializer at L2.01660 does transfer +0x6c; its object relation and delivered SAVE graph are not closed here.

Scenario transfers in R2-SESSION-156 preserve parameters and do not identify current stock objects. The nine raw client-buffer payloads of R2-SESSION-036 retain unknown producer cones. This population is selected owner/base/alternate serializer bodies, shop constructors and refill paths, paired Scenario transfers and the previously measured client-tail boundaries. No owner SAV or runtime original was read.

**Confidence.** Unknown for current list preservation, omission, rebuilding and cold-load delivery. A local missing pointer access does not rule out referenced objects, raw payloads, callbacks, indirect or bulk transfers elsewhere.

**Unknown.** No SAV byte range is identified as current shop stock. Close all writer/reader and post-load stock producers, or have the owner record stock quantities and item keys, SAVE, terminate the original, cold LOAD and compare before a mission or refill event. Static parameter transfer alone cannot settle that observation.

**Amended.** EN the +0x6c transfer in L2.01660 belongs to Pointer (R2-ENGINE-2757). Membership of the static shop owner in the saved graph remains Unknown. [EXP-2404 Q19](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q19).

## Campaign party bank and actor persistence boundary

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-158 | The selected ROM2 scenario SAVE/LOAD bank carries hire selection, availability, town gates and deferred identity requests separately from serialized Player/Group/Unit members; cold LOAD preserving the same binding is unobserved. | Medium | ● active (amended, branch candidate) | [EXP-2047](../experiments/EXP-2047-rom2-party/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-158

R2-SESSION-031 supplies the 4096-byte raw scenario bank transfer. Slot773 is bytes0xC14..0xC17. Selection512..531 spans0x800..0x84F; availability532..551 spans0x850..0x89F; town552..571 spans0x8A0..0x8EF. R2-ENGINE-379/380 identify their selected producers. These fields are flags/request values, not a serialized vector of actors.

The acquired paired DLL SAVE/LOAD body ranges have equal hashes. R2-ENGINE-209 serializes actor identity14c and owner14. R2-ENGINE-323 supplies Player/Group registration and saved-address resolution; R2-SESSION-144/145 supply the stored one-hero membership and pointer equalities in four frozen RU town-1 saves. Those existing witnesses were reused, not newly acquired save inputs.

**Confidence.** Medium for the party-state synthesis and native restoration relation. Raw bank transfer does not prove the same actor membership or literal resolution after executed LOAD. The acquired RU Player fragment covers903 of its planned905 bytes and is not a complete serializer witness; the load relation relies on the separately scoped existing card.

**Unknown.** Cold LOAD with the same members and first-match identity binding, later-stage save rosters, saved-address map semantics and EN Player restoration. A named-stage save followed by an owner cold LOAD and identity/owner-list observation would settle these.

**Amended.** R2-SESSION-368 preserves the first-frame Unknown and separates raw transfer requests from executed LOAD and actor restoration.

**Amended.** EN town LOAD restores saved groups and hire flags separately. Stage 30 Kaarg offers 22, 2108 and 2110 plus eligible hires on inn entry. Mission creation uses selected available hires. [Static case 34](../experiments/EXP-2407-runs-2c/EXP-2407.md#q34) (Medium).

## Blizzard: EXP-2049

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-161 | Both ROM2 AreaEffect serializers keep a six-byte suffix with the pulse count and countdown; ordinary saves reach them (row 14, R2-ENGINE-5407); an EN run resumed a Blizzard at its saved count, LOAD in the same process (R2-ENGINE-5526). | Medium / Unknown | ● active (amended) | [EXP-2049](../experiments/EXP-2049-rom2-blizzard/RESULTS.md), [EXP-2108](../experiments/EXP-2108-rom2-area-spells/RESULTS.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-162 | The selected EN/RU Blizzard loops agree locally; all 46 campaign maps per root parse, but Blizzard caster counts and complete locale parity remain Unknown. | High / Medium / Unknown | ● active (amended) | [EXP-2049](../experiments/EXP-2049-rom2-blizzard/RESULTS.md) |

### R2-SESSION-161

Both ROM2 AreaEffect serializers keep a six-byte suffix with the pulse count and countdown; ordinary saves reach them (row 14, R2-ENGINE-5407); LOAD resume of a Blizzard is Medium by the code, never seen in a save or a run.

**Fact.** RU AreaEffect vtable L2.01710 slot +8 resolves to L2.01711; the
class table identifies AreaEffect, size 0x54, schema 1. EN vtable L2.01712
slot +8 independently resolves to L2.01713. Both serializers
call a base serializer, then serialize bytes +0x4c,+0x4d,+0x4e,+0x4f and word
+0x50, then the embedded effect at +0x48. The inverse branch restores those
fields. RU writer helpers L2.01714 and L2.01715 advance the archive cursor by
one and two respectively. This local suffix is six bytes after the base prefix,
before nested-object encoding; these are object-relative fields, not absolute
SAV offsets.

Area fields are initialization state +0x4c, radius +0x4d, direction +0x4e,
pulse counter +0x4f, countdown +0x50 and owned effect pointer +0x48. RU base
L2.01716 writes completion +0x40 and +0x41 as bytes after an unread ancestor
serializer. Nested write/read dispatch L2.00356/L2.01717 and the damage
payload serializer are not in the interpreted population.

**Inference.** If ordinary SAVE reaches this class and LOAD recreates it,
the serializer has local fields needed to preserve pulse/countdown state.
This conditional support is not proof that an unfinished Blizzard is stored
in an ordinary SAV or resumes after cold LOAD.

**Confidence.** Medium for the local serializer and six-byte suffix. Unknown
for ordinary SAVE/LOAD behavior and full object encoding.

**Unknown.** Nested damage payload, factory failure and RNG preservation across restart. The pulse prediction assumes successful recreation.

**Amended.** R2-SESSION-330 narrows the ancestor-prefix Unknown: the ancestor writes the position
object, dword `+4`, words `+0xc` and `+0xe`, the mode dword `+8`, word `+0x18`, dword `+0x1c`,
the save key and the owner key `+0x14` before `+0x40`/`+0x41`, for every mode. The nested payload,
SAVE reachability and LOAD continuation stay Unknown.

**Amended.** R2-ENGINE-5407 finds 30 unfinished AreaEffect records of row 14 in three saves (3 in an owner save, 27 in two saves of a game the engine started), so saves reach this body. The resume of a Blizzard with its saved pulse count and countdown is Medium by the code; no save with a Blizzard was found.

**Amended.** EN and RU Blizzard should resume after restart with 32 minus saved count pulses, next on update c+1 for saved countdown c in 0..2. [Static case 19](../experiments/EXP-2407-runs-2c/EXP-2407.md#q19) (Medium).

**Evidence.** [EXP-2049](../experiments/EXP-2049-rom2-blizzard/RESULTS.md); committed derived listings and tables named in that result.

**Amended.** R2-ENGINE-5526: an EN run saved a Blizzard and saw it go on with its saved count after LOAD in the same process; a new process was not run.

### R2-SESSION-162

The selected EN/RU Blizzard loops agree locally; all 46 campaign maps per root parse, but Blizzard caster counts and complete locale parity remain Unknown.

**Fact.** Independent scenario.res registry walks parse every .alm-named
campaign node: 46 EN maps with 4212 type-6 placement records and 46 RU maps
with 4234. No declared map has a structural parse failure. Paired map hashes
agree for 42/46. The differing pairs are 110.alm, 42.alm, 52.alm and 74.alm;
each has EN formatVersion 1600 and RU 1300. Only 110.alm differs in placement
count, 259 EN versus 281 RU. Hash inequality does not identify a Blizzard
difference. Loose maps and magic-based payload discovery were not searched.

Both authored strings in all 241 Units templates per root have zero exact
case-insensitive matches to Blizzard. This excludes only that exact name
filter. Each root has nine Weapons rows containing numeric 7 at main parameter
12: Dagger, Short Sword, Long Sword, Bastard Sword, Club, Spiked Club, Mace,
Morning Star and Pick Hammer. No native spell binding was established for
that field; these are not nine identified Blizzard weapons. The probe did not
establish a placement spellbook offset/bit or creature/item join.

R2-ENGINE-390 through R2-ENGINE-392 independently establish matching selected
area routes, pulse counts, countdown logic and placement RNG in both executables.
R2-ENGINE-395 establishes identical selected client data. Executable hashes
differ; no same-address or whole-game equivalence is inferred.

RU navigation-only listing L2.00056+0x660 contains the offensive candidate loop
L2.01718..L2.01719. It iterates spell IDs 1..28, requires a nonnull spell lookup
from caster+0x140, cost word +0x0c no greater than caster mana +0x9a, and
spell flag byte +0x0a=0. Row 7 has no explicit exclusion. The read population
does not bind stored Defensive signed -1 to that cached byte, so actual row-7
admission remains Unknown. A selected entry can reach cast dispatch L2.01524.
An earlier branch can divert the choice;
candidate admission is not guaranteed selection. This navigation listing is
preserved with its input/window provenance but was not part of final reproduction.

**Confidence.** High for the bounded campaign population/counts and byte-hash
comparisons, reproduced against Git blobs. Medium for selected static runtime
parity and the conditional RU candidate test. Unknown for actual row-7 admission,
Blizzard campaign
caster eligibility and complete locale parity.

**Unknown.** Which campaign maps give row 7 to which placements, creature
spells or weapon spells remains Unknown. Player/owner fields were not measured.
Actual computer selection and EN AI admission/parity require further evidence.
Presentation, full damage parity, ordinary SAVE/LOAD
parity and world_srv.res are outside the reproduced selected population.
A native placement/template/item binding plus an original named cast would
settle eligibility and player-visible locale behavior.

**Evidence.** [EXP-2049](../experiments/EXP-2049-rom2-blizzard/RESULTS.md); committed derived listings and tables named in that result.

**Amended.** Blizzard is eligible for offensive book choice at mana 100 or above (R2-ENGINE-1247, R2-ENGINE-1248). Campaign counts including weapon sources remain Unknown. [EXP-2404 Q2](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q2).

## Human support scheduling

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-163 | EN and RU town LOAD retains saved automatic casting and return keeps the current value on the direct paths read (Medium). | Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2050](../experiments/EXP-2050-rom2-autocast-cadence/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-164 | EN/RU archives request 36 preference bytes. A successful LOAD restores byte +0x20 until a later writer such as the delivered mission setup message (Medium). | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2050](../experiments/EXP-2050-rom2-autocast-cadence/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-163

The acquired population contains EN/RU key, options, setup-send, receiver
and preference serializer windows, plus RU Player construction and order
paths. It contains no Scenario.dll body, preserved save or complete
town/departure/load parent chain. Those EXP-2050 windows did not determine
the Player byte at town entry or after a mission; the Amended paragraphs
below narrow this (Medium).

**Confidence.** Medium for preservation assuming no indirect write.
No absence of town or postmission writers is claimed.

**Unknown.** Indirect writers outside the selected town and return routines.

**Amended.** R2-SESSION-600: no direct automatic-casting send site lies in the three EN town routines it names (EN, direct sites only).

**Amended.** R2-ENGINE-3092: EN mission entry `R2.0026` sends the formation option (sub-id 2) and the automatic-casting value (sub-id 3) from client state each time it runs that block, so the server's `+0x1f` and `+0x20` take the client values once the receive arms run; the EN map builder keeps the first Player without touching `+0x34`; the other 34 bytes have no writer but the constructor and the archive. This sender alone does not establish the return value.

**Amended.** EN and RU town LOAD retains the saved mask on the paths read. Return keeps the current mask. Mission setup sends the application byte, which wins on delivery (EN R2-ENGINE-5280). [Static case 18](../experiments/EXP-2407-runs-2c/EXP-2407.md#q18) (Medium).

**Evidence.** [EXP-2050](../experiments/EXP-2050-rom2-autocast-cadence/)

### R2-SESSION-164

EN L2.01536..L2.01736 and RU R2.0175..R2.0001 each decode 22
instructions and pass size 0x24 and their receiver pointer to both archive
direction arms. The acquired Player suffix subsequences pass Player+0x34
to these serializers. Their trailing partial instructions are not evidence
for a complete Player LOAD program. R2-SESSION-152 supplies the standing
archive-direction binding and RU constructor byte 0xff.

Under a complete successful raw preference-block LOAD, the saved byte+0x20
replaces that constructor byte. This conditional stored-byte result does not
select the final byte after later application policy delivery.

**Confidence.** High for en/ru-preference-serializer size, pointer and branch
facts, and the aligned Player suffix subsequences. Medium for composed LOAD
restoration conditional on complete successful transfer. Unknown for short
transfer handling, later refresh and the final cold-LOAD value.

**Unknown.** Ordering in the presence of subsequent manual edits or failed sends.

**Amended.** EN and RU town LOAD retains the saved mask on the paths read. Return keeps the current mask. Mission setup sends the application byte, which wins on delivery (EN R2-ENGINE-5280). [Static case 18](../experiments/EXP-2407-runs-2c/EXP-2407.md#q18) (Medium).

**Evidence.** [EXP-2050](../experiments/EXP-2050-rom2-autocast-cadence/)

**Amended.** R2-ENGINE-5280: after a mission LOAD the application's value is sent and stored over the saved byte (EN; delivery inside the entry's tick Medium); a town LOAD has no direct send (Medium).

## Hero inventory in SAV

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-165 | A ROM2 SAV stores the hero bag as a gate byte, u32 count, Item references in list order, u32 insert index and u32 weight; an Item is the base, counted Effect references and eight scalars; LOAD appends in saved order (Medium). | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2051](../experiments/EXP-2051-rom2-inventory/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-165

The Unit body (R2-ENGINE-209 step 12) writes a gate byte, 1 when +0x7c is
set, then bag I/O RU `L2.01166`: list I/O `L2.01790` writes u32 count and
each entry head to tail as an object reference (`L2.00356`), then u32 +0x1c
(insert index) and u32 +0x20 (weight sum). LOAD reads the gate and, when it
is nonzero, fills the existing +0x7c object: list I/O removes all entries
(`L2.01791`), reads count references with expected class Item (`L2.01162`)
and appends each at the tail (`L2.01748`), so saved order is kept; +0x1c
and +0x20 are read back, not recomputed. Medium: `L2.01791` as remove-all
and `L2.01748` as append are inferred from position, with no listing.

| Record | Bytes in order |
|---|---|
| Item | base 38 (R2-ENGINE-210; u32 +0x1c is the price, u32 +0x14 the owner's saved address); u32 effect count and Effect references (`L2.01792`, expected class `L2.01165`); u16 ID +0x40; u16 quantity +0x42; u8 type +0x44; u8 class +0x45; u8 material +0x46; u16 +0x48; u16 weight +0x4a; u8 +0x47 |
| Effect | base 38; u8 tag +0x3c; u8 flags +0x3d; u32 +0x40 (both u16 values); u16 +0xc |
| Weapon, Armor | the Item record, then R2-ENGINE-210's additions |

An Item without effects is 54 bytes after its reference tag; each Effect
adds its reference tag and 46 bytes. A second reference to an already
written object is an earlier-object index (R2-ENGINE-207). Worn items are
the references +0x74, +0x78 and Humanoid slots 1..12 (R2-ENGINE-208,
R2-ENGINE-209); a worn item is not in the bag list.

On LOAD the Item record rebuilds descriptor +0x3c from +0xc
(R2-ENGINE-210). Item +0x3c, +0x4c, +0x4d, +0x50, RU +0x54 and Effect +0x44
are not in the stream. EN and RU streams are equal at Medium (R2-ENGINE-407).

**Confidence.** High for order, widths and the load branch of the RU
bodies: complete bag I/O, list I/O, Item, Effect and base serializers in both
directions. Medium that LOAD empties the list and keeps saved order
(`L2.01791` and `L2.01748` have no listing and no earlier claim). Medium that
the EN stream equals the RU stream: the EN list I/O, effect-list I/O, Effect
reference reader and base programme were not read; the EN Unit, Item,
Humanoid and Effect serializers were. Medium that the unsaved fields keep constructor values
(R2-ENGINE-403): the object-reference reader `L2.01162` and its callees
were not read, so construction through the class factory is inferred.
Unknown for the stored +0x1c and +0x20 of a real bag and for nonempty bag
bytes: the four saves of R2-SESSION-100 hold an empty bag, and no other
ROM2 save was read.

**Unknown.** The particular effect values and weight without the two item definitions and quantities.

**Amended.** R2-SESSION-169 gives the stored +0x1c (32767) and +0x20 (0) of the empty bags in the four frozen saves; nonempty bag bytes stay Unknown.

**Amended.** EN and RU two distinct purchases in an empty default bag give two entries in deal order, index 32767 and weight equal to summed quantity times unit weight, assuming both succeed. [Static case 33](../experiments/EXP-2407-runs-2c/EXP-2407.md#q33) (Medium).

**Evidence.** [EXP-2051](../experiments/EXP-2051-rom2-inventory/)

## Hero inventory across a mission

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-169 | The four frozen ROM2 saves each store one first-Player Group hero (class 0x21) with bag gate 1, count 0, +0x1c 32767 and +0x20 0; S01's bag and other Players were not walked. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2052](../experiments/EXP-2052-rom2-inventory-mission/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-169

Population: the four frozen ROM2 saves of R2-SESSION-099 and R2-SESSION-100
(A 6348, B 26886, C 6372 and D 26503 bytes, full SHA256 equal to their
receipts) and the 134 `.sav` files under the preserved saves tree, of
which one carries the ROM2 envelope magic (S01, 1850 bytes, SHA256
`92f7b77f552252c70f37ba7817e95fb62b037e08a8714dcb2587cad15af453e4`).
That is 134 + 4 = 138 files (S01 is one of the 134). Five saves were
decoded with the R2-SESSION-017 envelope and walked only through the first
Player's Group members with the R2-SESSION-165 bag layout: one member in
each of A to D, none in S01. B and D hold 8 Players; the other 7 Players
and every unit outside the first Player's Group were not walked.

| Save | Mission | Players | Group members | Hero row, class | Saved address | Gate | Count | +0x1c | +0x20 |
|---|---|---|---|---|---|---|---|---|---|
| A | 0 | 1 | 1 | 26, 0x21 | 262270312 | 1 | 0 | 32767 | 0 |
| B | 10 | 8 | 1 | 26, 0x21 | 262270312 | 1 | 0 | 32767 | 0 |
| C | 0 | 1 | 1 | 26, 0x21 | 262270312 | 1 | 0 | 32767 | 0 |
| D | 10 | 8 | 1 | 26, 0x21 | 262270312 | 1 | 0 | 32767 | 0 |
| S01 | 10 | 1 | — | — | — | — | — | — | — |

S01's first Player has no Group, so no hero bag was reached. The stored
+0x1c and +0x20 of an empty bag equal the item-list constructor's values
(R2-ENGINE-402).

**Confidence.** High for these bytes in the four first-Player Group members;
the walk reached every member of that Group without a frontier. The bag
of S01 is not known, and nothing is claimed for other Players or units.

**Unknown.** Other players and the actual effect values for an unspecified purchase.

**Amended.** EN and RU two distinct purchases in an empty default bag give two entries in deal order, index 32767 and weight equal to summed quantity times unit weight, assuming both succeed. [Static case 33](../experiments/EXP-2407-runs-2c/EXP-2407.md#q33) (Medium).

**Evidence.** [EXP-2052](../experiments/EXP-2052-rom2-inventory-mission/)

## Campaign graph after mission 20

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-173 | Each ROM2 inn mission option whose body tests a completion flag is withheld once slot 896+topic is nonzero; options 30, 40, 90, 100 and 110 carry no such test; 62, 74..77, 84..87, 93..96 and 103 open on another mission's flag. | High | ● active | [EXP-2053](../experiments/EXP-2053-rom2-campaign-graph/) |
| R2-SESSION-174 | The exact-stage inn options (High) are 31 at 30; 41..43 at 40; 51, 53 at 50; 61, 63 at 60; 72, 73 at 70; 81 or 82 and 83 at 80; 91, 92 at 90; 101..103 at 100; that each is offered only until the next decade departure is Medium. | High / Medium | ● active (amended) | [EXP-2053](../experiments/EXP-2053-rom2-campaign-graph/) |

### R2-SESSION-173

Ordinary departure stores 1 at slot 896+ID for the departed mission
(R2-SESSION-047), and the client departs only on a victory
(R2-ENGINE-422). The inn predicates of R2-ENGINE-217 and
R2-ENGINE-223..R2-ENGINE-227 test these slots, each equal to 896 plus a
mission ID: 927 (31), 937..939 (41..43), 947 (51), 949 (53), 957..959
(61..63), 966..969 (70..73), 970..973 (74..77), 977..979 (81..83), 980..983
(84..87), 987 and 988 (91, 92), 989..992 (93..96), 997..999 (101..103).
Each option in that list (31, 41..43, 51, 53, 61..63, 70..77, 81..87, 91..96,
101..103) is offered only while its own slot is zero. Option 62 needs
949 (53 completed); 74..77 need 959 (63 completed); 84..87 need one of
970..973; 93..96 need one of 980..983; 103 needs 987 (91 completed).
Mission options 30, 40, 90, 100 and 110 have no completion gate and are not
withheld by a flag; the exact stage closes them (R2-SESSION-174).

**Confidence.** High: the slot arithmetic and the predicates are native
reads in the cited claims; this claim joins them.

**Unknown.** Whether LOAD or a script restores a nonzero completion slot
for an uncompleted mission.

**Evidence.** [EXP-2053](../experiments/EXP-2053-rom2-campaign-graph/)

### R2-SESSION-174

Slot 768 rises by ten only on a decade departure (R2-ENGINE-424). The
inn bodies of R2-ENGINE-161 and R2-ENGINE-223..R2-ENGINE-227 give these
exact-stage offers: 31 at 30; 41, 42, 43 at 40; 51 and 53 at 50; 61 and 63
at 60 in town 2; 72 and 73 at 70 in town 2; 81 or 82 at 80 in town 2 and
83 at 80 in town 3; 91 and 92 at 90 in town 3; 101 at 100 in town 3 and
102, 103 at 100 in town 2. A kind-3 TALK admits the mission to the list,
and no read writer removes an admitted mission except its own departure,
the restoration's clear and LOAD (R2-ENGINE-420). An admitted side mission
therefore stays available after the stage moves on; an option not taken
before the next decade departure is not offered again. Options 70 and 71
span stages 60..80, option 62 stage 60 or more, and the 2022 families any
stage.

**Confidence.** High: the exact-stage gates of the list above. Medium: the
lead consequence that an option is offered only until the next decade
departure and an admitted mission stays available, because it needs slot
768 to change only by a decade departure and the slot-768 writer census is
Medium (R2-ENGINE-424).

**Unknown.** Presentation of an option already admitted, and whether the
original warns the player before a window closes.

**Evidence.** [EXP-2053](../experiments/EXP-2053-rom2-campaign-graph/)

**Amended.** EN inn dialogue uses indirect text calls. Stage admission does not resolve whether a warning precedes expiry. [EXP-2404 Q25](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q25).

## Global map party point

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-177 | The ROM2 global map's party point map+0x104/+0x108 is set by an ended travel (the target) and, by inference, by leaving a town (its point); that second store runs through a callee that the victory arm also calls and that was not read. | Medium | ● active (amended) | [EXP-2054](../experiments/EXP-2054-rom2-global-map/) |
| R2-SESSION-185 | In the ROM2 global-map opening arms 0x42d (type-2 record) and 0x41d, set-point stores the current record's catalog point at map+0x104/+0x108 (Medium for every opening); the two LOAD bodies read store none. | High / Medium | ● active (amended) | [EXP-2058](../experiments/EXP-2058-rom2-map-presentation/RESULTS.md) |

### R2-SESSION-177

Writers in the bodies read: the paint stores the target at the end of a
travel (EN `L2.01988..L2.01989`, R2-ENGINE-432). The 0x42d arm passes the
current town record's point to the map view app+0xf0 through the callee EN
`L2.01990` before LeaveLocation (R2-ENGINE-272); the callee was not read,
so that it stores the party point is inferred. The 0x41d arm (EN
`L2.01991..L2.01992`, R2-ENGINE-422) makes the same call sequence with the
current record's point on app+0xf0 before LeaveLocation. The map enter,
its art loader, the init slot +0x78 and the leave slot +0x84 show no store
to the point in the listings read. The open body reuses the view at
app+0xf0 without constructing it, so the point is kept between openings.

A route search starts at the node equal to the party point
(R2-ENGINE-433). Mission 10's point (302,158) is not a PathMap node. After
mission 10's victory no town is available and mission 20 is entered
without the map (R2-ENGINE-422), and after mission 20's victory the map
opens in select mode.

**Confidence.** Medium. The end-of-travel store is read directly in EN;
the 0x42d arm's store and the 0x41d arm both go through the unread callee,
and no displacement census of map+0x104 was run. Unknown what the party
point is after a victory, mission 20's included.

**Unknown.** The body of EN `L2.01990` and its RU equivalent: whether the
0x41d arm's call sets the party point to the finished mission's point, or
leaves it, and so the party point at the map after mission 20's victory.
One disassembly window per root would settle it. Also a writer outside the
read bodies (the 0x468 arm, the mission entry, LOAD) and whether SAV stores
the point; a `.text` census of `+0x104` stores, or an owner save at the map
after mission 20, would settle them.

**Amended.** R2-SESSION-185 reads the callee EN `L2.01990` and RU
`L2.02293`: the 0x42d arm (type-2 record) and the 0x41d arm set the party point, the 0x41d arm to the
won mission's point, so the point after mission 20's victory is mission
20's point. It also bounds the other writers with a `.text` census and
reads the LOAD path. Whether SAV stores the point stays Unknown.

**Evidence.** [EXP-2054](../experiments/EXP-2054-rom2-global-map/)

**Amended.** R2-ENGINE-5340: set-point has two direct callers; LOAD stores no point (Medium).

### R2-SESSION-185

Set-point EN `L2.01990` (RU `L2.02293`) stores [arg] and [arg+4] into
map+0x104 and map+0x108 with no test. Both opening arms call it on the map
view app+0xf0 with `L2.01491(L2.01965(GetCurrentLocation()))`, the
current record's point at record+8 (R2-ENGINE-418), before LeaveLocation:

| Arm | EN window | RU window | Condition of the call |
|---|---|---|---|
| 0x42d | `L2.00873` | `L2.00874` | current record is type 2 (town) |
| 0x41d | `L2.01991` | `L2.02294` | the victory path (R2-ENGINE-422) |

`L2.01491` returns its argument. In the 0x42d arm a current record that
is not type 2 jumps (`jne L2.02295`, RU `L2.02296`) to the map open with
no store. The map open (EN `L2.00876`) and the map enter (EN `L2.00880`)
store no point. `calls.tsv` lists one call of the map open, from this
arm; the openers of `L2.00876` were not enumerated. The 0x42d condition
and the cells `L2.00270`, `L2.02297` (RU `L2.00110`, `L2.02298`) come from
R2-ENGINE-272, the 0x41d victory path from R2-ENGINE-422, and
`L2.02299` (GetAllLocations) from R2-ENGINE-466 and the EXP-2011
exports; this experiment's windows hold the calls, not those bindings. A travel's end stores the target
(R2-ENGINE-432), but the map closes on that paint. So an opening by the type-2 0x42d arm or the 0x41d arm shows
the party at the town just left or the mission just won; an opening by
the 0x42d arm for another record type shows whatever map+0x104 held. After mission
10's victory the map does not open (R2-ENGINE-422); after mission 20's
victory the party point is mission 20's catalog point, which is a
PathMap node (R2-ENGINE-433).

The load entry EN `L2.00826` (RU `L2.00119`) ends by calling app+0xf0
`L2.02300`, which calls `L2.02301` (RU `L2.02302`, `L2.02303`). That body
walks scenario.dll ordinal 19, ScenarioGetAllLocations (export names read
in both roots), appends each record's point to the list at map+0xcc and a
zero word to the list at map+0xa4, and stores nothing at map+0x104 or
+0x108. These two bodies are the whole LOAD read: the load entry's other
fourteen callees are unread, so a LOAD store elsewhere is not excluded.

A `.text` census of direct dword stores at displacement 0x104 or 0x108
(`mov` and `mov imm`, with and without an index byte, both roots) finds
57 rows per root. Two are the travel end (EN `L2.02304`, `L2.01989`; RU
`L2.02305`, `L2.02306`) and two set-point (EN `L2.02307`, `L2.02308`; RU
`L2.02309`, `L2.02310`); the other 53 lie in bodies not read.

**Confidence.** High for set-point storing its argument unconditionally,
both arms' calls with the current record's point, the two LOAD bodies
and the census rows, read in both roots (equal after masking except the
load entry's application-field displacements, R2-ENGINE-466). Medium
for "each opening" (the type-2 condition, the unenumerated openers, the
bindings from earlier experiments) and for the absence of another writer
or a LOAD store: the census
covers direct displacement stores only, not stores through a computed
pointer, and its other 53 rows were not classified.

**Unknown.** Whether SAV stores the party point (a save read); whether
a writer outside the census reaches map+0x104 between the arm's call and
the open (classifying the 53 rows, one window per root each, and an
`add reg,0x104` census); the callers of the map open `L2.00876` (a rel32
`call` scan per root); the load entry's other fourteen callees (one
window per root each).

**Evidence.** [EXP-2058](../experiments/EXP-2058-rom2-map-presentation/RESULTS.md)

**Amended.** R2-ENGINE-5340: set-point and the map open have no direct callers but the two arms named here; no LOAD store of the point was found (Medium).

## Save file names and listing

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-179 | ROM2 EN `game*.sav` names with valid headers sort as signed slots even with non-digits (Medium). Empty Slot takes the first mismatched index, else last + 1. `game000-.sav` and `game0000.sav` give an existing slot 0 (Medium, untested). | High / Medium | ● active (amended) | [EXP-2055](../experiments/EXP-2055-rom2-menu-load/) |

### R2-SESSION-179

Both pages enumerate `\game*.sav` in the directory EN `L2.02014`
returns (EN `L2.02022`, RU `L2.02023`; the callee is unread, read as the
current directory) and list a file only when its first four bytes are
`Bsg&` (R2-SESSION-017), by the 256-byte label at its blob end, newest
last-write time first in EN; the RU order is Medium (R2-ENGINE-438). The load page lists
every such file. The save page skips `game9999.sav` and
`game9998.sav` by two calls of EN `L2.02024`, the names
message 0x442 writes (R2-ENGINE-271); the load page lists them like any
other save.

The save page converts name characters 4..7 of each listed file to a
number (R2-ENGINE-440) and names its Empty Slot `gameNNNN.sav` with the smallest unused number from 0 for distinct numeric slots. Because 9998 and 9999 are not listed
there, the search returns either only when 0..9997 are all used. A
save chosen over a listed row keeps that row's file name. In
application mode 2 (Medium, R2-ENGINE-271) the driver appends the typed
label; in other modes it sends the name in a type-7 record and appends
no label, and the driver was not read here. The Main menu Load button is disabled when no
`game*.sav` exists, whether or not it starts with `Bsg&`
(R2-ENGINE-437).

**Confidence.** High for the name pattern, the Bsg& filter, the Find
calls and the EN order (RU bodies equal after masking). Medium for the
directory, the RU order (its comparator is unread), the exclusion of
9998 and 9999 in RU and the label write (mode 2).

**Unknown.** RU sort comparator, directory source and the outer driver. To test replacement, use copies of two valid EN mission 10 saves with those filenames and distinct labels. Save to Empty Slot with a third label and compare both files and labels.

**Evidence.** [EXP-2055](../experiments/EXP-2055-rom2-menu-load/)

**Amended.** EN nonnumeric game*.sav names can enter the signed sort after the normal file filters. The new slot is the first index differing from its sorted value, else last + 1, or zero for an empty list. With `game0000.sav` and `game000-.sav` the Empty Slot is named `game0000.sav` again. Saving there with a new label would replace that file (Medium, inferred from code without a run, R2-ENGINE-6802 and R2-ENGINE-5351). [EXP-2404 Q17](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q17).

## Shop stock across SAVE, LOAD and New Game

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-187 | A ROM2 load through the load entry redraws all four stock categories on town refill 0x3f or on the next arrival after a mission load. EN `L2.01660` is Pointer Serialize. Whether the shop owner is saved remains Unknown. | High / Medium | ● active (amended) | [EXP-2059](../experiments/EXP-2059-rom2-shop-stock/) |
| R2-SESSION-188 | ROM2 EN New Game sends no shop refill. A second campaign can keep town 1 stock, purchases included (Medium given a surviving shelf, nonempty category 0 and no pending refill). | Medium / Unknown | ● active (amended) | [EXP-2059](../experiments/EXP-2059-rom2-shop-stock/), [EXP-2405](../experiments/EXP-2405-runs-2a/EXP-2405.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-187

The load entry (EN `L2.00826`, RU `L2.00119`, R2-ENGINE-439) loads the save,
then, when the restored location is not a mission, sends refill 0x3f (EN
`L2.02201`, RU `L2.02202`) and posts 0x42e, the town entry. ScenarioLoad
restores the bank, the four shop records (R2-SESSION-156) and the current
location (`D2.00265` stores `D2.00007`). The fill therefore draws all four
categories again, by `rand()`, from the restored current town's restored
record (R2-ENGINE-471). The stock shown before the SAVE, and any item sold
to the shop, are not restored. When the save was made in a mission the load
takes the mission entry, sends no refill, and the next town arrival draws.

The SAV carries the shop records and the current location through the
Scenario prefix. It carries no shop list, open-deal count or pending
counter by any route these passes see: the static owner (EN `L2.00822`, RU
`L2.02205`) has four `.text` references per root (initializer, exit
routine, owner lookup, 0x3f case); the shop vtable's slots 2..4 (EN
`L2.02231..68`) are the no-op stubs `L2.02232`, `L2.02233`, `L2.02234`;
the selected owner serializers write no +0x6c (R2-SESSION-157).
EN `L2.01660` transfers `+0x6c` on Pointer (R2-ENGINE-2757). The shop holds no town field
(R2-ENGINE-472).

**Confidence.** High for the load-entry order in both roots and the
ScenarioLoad restore (committed EXP-2032 and EXP-2052 listings). High for
the four direct references per root and the EN vtable stubs. Medium that no
SAV byte holds the lists: the passes do not see a save reaching the owner
through the server's owner list or a bulk copy. Membership of the static owner is unresolved. The four references per root are
`.text` dword scans (EN and RU); the RU owner-global scan covered `.text`
only. The stub finding reads vtable slots 2..4 as serialize slots by
analogy to the owner table's slot 2; shop vtable slots 7 and 8 (`L2.02235`,
`L2.02236`) are non-stubs and were not read. Medium that the shown stock after a load differs
from the saved one: the draws are random, and equality would need the same
`rand()` state.

**Unknown.** Whether the static owner sits in the server's owner list that
a save walks; reading the save walk, or an owner SAVE, cold LOAD and stock
comparison in a town, would settle it. The fill does not depend on it.
Whether a SAVE includes Pointer objects remains Unknown (R2-ENGINE-2757).
Shop vtable slots 7 and 8 remain unread. The callers of the
session load `L2.00289` were not scanned; a call-target scan of each `.text`
would settle whether a load route bypasses the load entry and so sends no
0x3f (R2-ENGINE-411 bounds LOAD callers to the bodies read).
The fill skips while the in-process shop still counts an open deal
(shop+4 > 0); whether a load can start while a deal is open was not read.

**Amended.** R2-ENGINE-2757: the alternate serializer `L2.01660` is the EN Pointer class Serialize (slot 2 of `L2.02578`), not a Shop serializer.

**Evidence.** [EXP-2059](../experiments/EXP-2059-rom2-shop-stock/)

**Amended.** EN the +0x6c transfer in L2.01660 belongs to Pointer (R2-ENGINE-2757). Membership of the static shop owner in the saved graph remains Unknown. [EXP-2404 Q19](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q19).

### R2-SESSION-188

New Game's campaign start EN `L2.01084` creates the server in mode 2 and
sets application flags; it calls neither the refill builder nor the fill,
and the builder's only callers are the 0x468 arm and the load entry
(R2-ENGINE-470). The static owner and its shop are built once per process
with four empty lists (shop constructor EN `L2.01636`). The first shop
entry draws only when category 0 is empty (R2-ENGINE-471).

In a fresh process that holds. After an earlier game in the same process,
the lists keep whatever the last fill and trades left unless something
empties them. The list-emptying calls found are in the fill, in owner
routine EN `L2.02237`, which no direct call reaches, and in the shop destructor at EN `L2.02238`.

**Confidence.** High for the New Game body (EN) and the static owner build.
Medium for the absence of a refill at New Game (the census of
R2-ENGINE-470). Stock depends on the earlier game.

**Evidence.** [EXP-2059](../experiments/EXP-2059-rom2-shop-stock/)

**Amended.** [EXP-2405](../experiments/EXP-2405-runs-2a/EXP-2405.md) Q43 (Medium). EN a second New Game can retain nonempty shelf zero. The clear at 522426 belongs to destruction. Entry fills on empty, subject to deals and pending refill.

**Amended.** [EXP-2408 Q17](../experiments/EXP-2408-runs-2d/EXP-2408.md#q17). EN, Medium assuming the static shelf survives and no pending refill. A purchase can affect the next campaign. With category 0 still nonempty, L2.00823 keeps the changed shelf. Emptying category 0 instead triggers a draw of all four categories on normal entry.

**Unknown.** RU startup and the last trade, counter and destructor calls on a particular EN return to the menu.

## Inn hire selection

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-191 | A ROM2 Hire or Fire body on a kind 1 entry toggles bank 511+ID, the hire selection slot 512..531; callers were read for the generic inn page only. Kind 2 marks availability 2, written at departure; Hire on it stores nothing. | High / Medium | ● active (amended) | [EXP-2062](../experiments/EXP-2062-rom2-inn-talk/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-191

Hire and Fire (R2-ENGINE-495) send the copied word to TalkTo, whose kind 1
arm stores `bank[511+ID]==0` into bank 511+ID (R2-ENGINE-493). The tail
emits low IDs i+1 for i=0..19 (R2-ENGINE-221), so the toggle addresses
slots 512..531, the selection slots the mission entry reads with
availability 532..551 (R2-ENGINE-380, R2-ENGINE-381). Bit 31 of the copied
word is a client copy: EnterInn sets it when slot 512+i is above zero, Hire
sets it and Fire clears it. The bank carries the selection in the raw SAV
bank (R2-SESSION-158).

The tail emits kind 2 when availability 532+i is 2. Ordinary departure
writes 2 into a nonzero availability slot whose selection slot is nonzero
(R2-SESSION-047), unless its case stores another value (R2-SESSION-048).
Hire on a kind 2 entry shows the reject text and stores nothing. Fire on a
kind 2 entry clears only the client bit, because TalkTo kind 2 stores
nothing.

**Confidence.** High for the toggle and the kind 2 no-store, both from
complete bodies in both roots. Medium for the composed meaning of kind 2
and for the mission-entry use, which rests on R2-ENGINE-381.

**Unknown.** Whether the Kaarg and Druid pages reach Hire and Fire outside the generic inn page.

**Amended.** EN town LOAD restores saved groups and hire flags separately. Stage 30 Kaarg offers 22, 2108 and 2110 plus eligible hires on inn entry. Mission creation uses selected available hires. [Static case 34](../experiments/EXP-2407-runs-2c/EXP-2407.md#q34) (Medium).

**Evidence.** [EXP-2062](../experiments/EXP-2062-rom2-inn-talk/)

## Hire bank at mission end and hires in a mission save

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-195 | A ROM2 client unit update with +0x1dc 1..20 and signed health word below -10 sets bank 531+that value to 0; ordinary departure then makes a nonzero availability 2 if selected, 1 if not, and clears selections. | High / Medium | ● active (amended) | [EXP-2066](../experiments/EXP-2066-rom2-hire-entry/), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-196 | In RU a ROM2 hire's Group is written and rebuilt by the Player group list with the creator's append method, its Unit body carrying class, owner and hire ID; LOAD does not run the hire creator. | Medium | ● active (amended) | [EXP-2066](../experiments/EXP-2066-rom2-hire-entry/), [EXP-2094](../experiments/EXP-2094-rom2-druids-state/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-198 | A ROM2 store census finds one Session-global store to +0x74 per root, the map build's; the rest stay unattributed, so +0x74 is 0 in a campaign (Medium) and the dead-hire update keeps bit 0x80. | Medium | ● active (amended) | [EXP-2067](../experiments/EXP-2067-rom2-hire-placement/) |
| R2-SESSION-199 | Scenario.dll stores availability and town literals only for ROM2 hires 1..7, equal in EN and RU; with the indexed and client writers, hires 8..20 never become available after NewGame (Medium). | High / Medium | ● active | [EXP-2067](../experiments/EXP-2067-rom2-hire-placement/) |

### R2-SESSION-195

The client unit arm (EN `L2.02689..L2.02690`, RU `L2.02691..L2.02692`; the
packet 108 and 110..112 arm of R2-ENGINE-069) stores the word of field bit 1
into the client unit's +0x104 and the word of field bit 0x80 into +0x1dc. It
then sets the state byte +0x184 from signed +0x104: 5 below -600, 4 below
-40, 3 below -20, 2 below -10, 1 at or below 0, and 0 above 0. When +0x1dc
is at least 1 and at most 20 and the state byte is above 1, it calls the
Scenario bank write through the import cell (EN `L2.00450`, RU `L2.00448`)
with index 0x213 + the +0x1dc word and value 0. With the server sender's
field bit 1 sending actor +0x94 and bit 0x80 sending actor +0x14c
(R2-ENGINE-527), and a hire's +0x14c holding its ID (R2-ENGINE-525), a hire
whose health word reached below -10 at its last update gets bank 531+ID,
its availability slot 532+i with i = ID-1, set to 0, where the update
reaches the client with field bit 0x80 set. The EN sender clears that bit
when Session +0x74 is nonzero, for a Humans hire on every pass and for a
Units hire when its key +4 is 0x6000 or more (R2-ENGINE-527); +0x74 was read
as 0 in the map build only, and the key is Unknown. The block from the
+0x104 read to the bank call is equal in EN and RU with addresses and frame
slots masked; the rest of the arm differs (604 of 773 lines after masking
frame slots, from register allocation and app-field offsets).

The departure algebra (R2-SESSION-047, R2-SESSION-191, R2-SESSION-023) then
rewrites every hire pair: a nonzero availability 532+i becomes 2 when the
selection 512+i is nonzero and 1 when it is zero; the 2 of an unselected
hire turns to 1 at the next ordinary departure (a kind-2 departure cannot
hire, R2-SESSION-191); a zero availability stays zero until another writer
of R2-SESSION-048 or R2-ENGINE-380 stores a nonzero value; selection 512+i
is zeroed. A type-2 departure writes no bank slot (R2-ENGINE-144). The
other client bank writes of R2-SESSION-127 do not take an index in
532..551. A selected hire that did not enter the mission meets the same
algebra as a survivor.

**Confidence.** High for the client block in both roots and for the store
of bits 1 and 0x80. Medium that +0x104 is the actor's health and that a
dead hire's update reaches the client before the departure: +0x94 is read
as health from the sender's bit only, the delivery order was not read, and
the packet writer `L2.02684` that R2-ENGINE-527 uses for "sends" was not
read. Medium for the +0x74 gate on bit 0x80 (read in the EN sender's body;
+0x74 and the key are not established for play). Medium for the
composition: the DLL departure prefix and the bank write export were not
read again in this experiment, and the mission-end link (victory arm to
the ordinary departure of type 1) rests on R2-ENGINE-382, R2-ENGINE-412 and
R2-SESSION-047, not on a read here.

**Unknown.** Whether a hire at health -10..0 at its last update counts as
dead elsewhere; a non-hire unit whose +0x1dc is in 1..20 would trigger the
same store, and whether any exists is not established. A census of the
`data.bin` rows whose parameter-24 word (as /10 % 1000) or parameter-55
word is in 1..20 (the template walker exists) would settle the second. The
key `L2.02670` and Session +0x74 at play settle the gate; the delivery
order settles the first Medium. Whether a later writer restores a dead
hire's availability is a search of the writers of R2-SESSION-048 and
R2-ENGINE-380 against that hire.

**Amended.** R2-SESSION-367 adds the guarded-update to successful-later-SAVE boundary; packet delivery and intervening writers retain their grades.  R2-SESSION-198 finds the map build's store as the only
Session-global store to +0x74 in a store census and reads +0x74 as 0 in a
campaign (Medium), so the bit-0x80 gate does not block the update there.

**Evidence.** [EXP-2066](../experiments/EXP-2066-rom2-hire-entry/)

**Amended.** [EXP-2408 Q29](../experiments/EXP-2408-runs-2d/EXP-2408.md#q29). EN, Medium for the whole transition. At each health from -10 through 0 the update preserves hire availability. A selected eligible hire becomes 2 on ordinary departure and town LOAD keeps it, but the mission actor is detached. An already zero bank entry stays zero.

### R2-SESSION-196

The RU Player group list (`R2.0122`) writes each Group of the collection
at owner +0x28 through `R2.0123`; on load it allocates a Group
(`L2.00349`), reads it and appends it with `L2.01781`, the method the hire
creator uses to add its new Group (R2-ENGINE-525). The Unit body written in
a mission save carries class +0xe, owner +0x14 and +0x14c (R2-ENGINE-209).
LOAD reaches mission entry without the 0x468 case (R2-ENGINE-523), so it
does not create hires again; the hire's selection and availability stay in
the bank (R2-SESSION-158).

**Confidence.** Medium: the group list body was read in RU only, and the
mission save path that calls it was not traced in this experiment.

**Unknown.** Re-registration on the mission map and any missing saved group.

**Amended.** R2-ENGINE-732 narrows the EN Unknown: the EN group list
`L2.04008` equals `R2.0122` after masking. Its caller and the collection
identity stay unread.

**Amended.** EN town LOAD restores saved groups and hire flags separately. Stage 30 Kaarg offers 22, 2108 and 2110 plus eligible hires on inn entry. Mission creation uses selected available hires. [Static case 34](../experiments/EXP-2407-runs-2c/EXP-2407.md#q34) (Medium).

**Evidence.** [EXP-2066](../experiments/EXP-2066-rom2-hire-entry/), [EXP-2094](../experiments/EXP-2094-rom2-druids-state/)

### R2-SESSION-198

A store-displacement pass over each `allods2.exe` `.text` (one linear
decode with skipdata) lists every memory write whose bytes overlap
+0x74..+0x77 through a base register other than `ebp` and `esp`, plus those
through `ebp` and `esp` as frame stores. Each hit is classed by the last
writer of its base register within eight earlier instructions. EN and RU
counts: base loaded from the Session global 1 and 1; base loaded from a frame
slot 117 and 119; another writer 9 and 9; no writer found 11 and 10; frame
base 5 and 1.

The Session-global hit is the map build's store (EN `L2.02694`, RU
`L2.02695`; R2-ENGINE-509). The init store of R2-ENGINE-334 writes through
`this` loaded from a frame slot and is among the unattributed hits, as are
the three server-span stores of R2-ENGINE-296 and R2-ENGINE-334 (EN
`L2.01014`, `L2.01015`, `L2.01016`; RU `L2.01029`, `L2.01030`, `L2.01031`),
which the receipts reproduce. With the
map build's value 0 on all 46 campaign maps (R2-ENGINE-509) and campaign
start passing mode 2 to init (R2-ENGINE-334), Session +0x74 is 0 throughout
a campaign unless an unattributed hit writes it.

Then, in a campaign, the unit-state sender keeps field bit 0x80 on the hire
creator's call (R2-ENGINE-525, R2-ENGINE-527), so the client's dead-hire bank
update (R2-SESSION-195) is reachable where the update arrives, and
positioning, which reads +0x74 through `[L2.00805]`, does not skip rows
below 12 (R2-ENGINE-531). Party placement reads +0x74 and +0xc0 through the
receiver of the join (assumed the Session object; its identity with
`[L2.00805]` is not read). If it is that object, party placement starts from
the drop list, not owner +0xa6c (R2-ENGINE-529), and the transition and
respawn calls of party placement do not run.

**Confidence.** Medium. The census is a navigation receipt; 141 EN and 138
RU hits have no owner from this experiment, and a write through a pointer
computed outside eight instructions is classed by the nearest writer only.

**Unknown.** The owners of the unattributed hits. Reading each frame-load
hit's function entry and its `this` source settles them. The identity of the
join's receiver with the Session object: the `ecx` source in the routine
that dispatches the join arm settles it.

**Amended.** R2-SESSION-329 narrows the Session-global part: a chain scan through the global
finds the same map-build store per root and 58 RU and 57 EN reads, and the map-load method seeds
the CRT before it calls the map build. Server init stores `this` into the Session global (RU
`L2.00332`), so its `+0x74` = (mode below 2) store (RU `L2.01030`) is a second known write to the
Session object. The campaign value of `+0x74` is not shown by that experiment: it needs the mode
that server init receives to be 2 or more (R2-ENGINE-334, not re-read there) and the map build to
store 0 (R2-ENGINE-509), and the order of the two writes is unread. R2-SESSION-198 keeps its
grade. The other unattributed hits stay unattributed.

**Evidence.** [EXP-2067](../experiments/EXP-2067-rom2-hire-placement/)

**Amended.** R2-ENGINE-2651: on a start through EN `L2.12276` server init's store precedes the map build's, so at a campaign start +0x74 is 0 exactly when the map's dword 0x84 is 1 or less. Stores through other bases stay unattributed.

### R2-SESSION-199

A dword pass over each `Scenario.dll` `.text` for the bank addresses of
slots 512..571 (`D2.00003` + 4N: selection 512..531, availability
532..551, town 552..571) finds 26 hits per root at equal addresses:

- 14 immediate stores: availability and town of hires 1..7 (slots 532..538
  and 552..558), at the departure and TalkTo writers of R2-SESSION-048 and
  R2-ENGINE-380;
- 2 compares, on availability of hires 2 and 5;
- 10 indexed operands based at 512 (4), 532 (5) and 552 (1).

No immediate store reaches slots 539..551 or 559..571. Four indexed
operands lie in the loops over 512..551 that R2-SESSION-127 lists as the
DLL's indexed stores in this range: three in the departure loops (`D2.00277`,
`D2.00278`, `D2.00279`), which rewrite a nonzero availability as 1 or 2 and
leave 0 as 0 (R2-SESSION-195), and one in the NewGame loop (`D2.00280`),
which runs after NewGame clears the bank. The other six are not in that
list. The SetVar export stores at a client index; the client's indices are
the ones R2-SESSION-127 enumerates, and they reach 531+key only with value 0
(R2-SESSION-195). So, if the NewGame loop stores no nonzero availability,
no hire 8..20 becomes available after NewGame, and the hire loop
(R2-ENGINE-523) passes only IDs 1..7. Each of those takes its own family's template row at stages 30..110
and a neighbouring family's row at stage 10 or 120 (R2-ENGINE-524,
R2-ASSET-125); a victory at stage 120 or more ends in credits
(R2-ENGINE-422).

**Confidence.** High for the census and its classification, generated and
reproduced from Git blobs in both roots. Medium for "hires 8..20 never become
available": the NewGame loop's stored value and the other loop bodies were
not read in this experiment, LOAD
restores the bank as saved, and the TalkTo selection toggle at base 511 lies
outside the scanned range (R2-SESSION-127).

**Unknown.** Whether a hire enters at stage 10.

**Evidence.** [EXP-2067](../experiments/EXP-2067-rom2-hire-placement/)

## The EN original's campaign start, observed

Runtime observation of the EN original `allods2.exe` in a 640x480 client
(EXP-2071 runs B6 and B6b) from New Game to the first mission screen.
Steps are catalogue step ids; the
[receipt](../experiments/EXP-2071-rom2-route/evidence/receipt-en.tsv) gives
each step's screenshot name and PNG SHA-256. The first shot after an input
comes 4 s or more after it. Tip panels, hover-caption boxes and the shop
plaques are R2-ENGINE-563, R2-ENGINE-564 and R2-ENGINE-568.

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-201 | EN New Game opens the pre-create page with MALE FIGHTER, name Aldor and MEDIUM lit; each of four hero windows sets the pedestal figure and a name; difficulty clicks light one icon; RETURN TO MAIN MENU leaves. | High / Medium | ● active | [EXP-2071](../experiments/EXP-2071-rom2-route/) |
| R2-SESSION-202 | The EN detail page opens MALE FIGHTER Aldor at Body 40, Agility 36, Mind 25, Spirit 17, pool 0, BLADE 20, HEALTH 139/142; the inn's hero stats later show HEALTH 142/142 with the other values equal. | High / Medium | ● active (amended) | [EXP-2071](../experiments/EXP-2071-rom2-route/), [EXP-2418](../experiments/EXP-2418-rom2-runs-7/EXP-2418.md) |
| R2-SESSION-203 | At the first EN town-1 inn visit three patrons sit on equal green seats, crossbowman, peasant and mage; for each the first button stays blank, so no Hire shows; the left card gives name, stats and portrait. | High / Medium | ● active | [EXP-2071](../experiments/EXP-2071-rom2-route/) |
| R2-SESSION-204 | The EN inn hero panel shows the hero portrait with PREVIOUS HERO and NEXT HERO icons below and an eye icon above; the eye swaps the portrait for the hero stats and its caption to SWITCH TO PICTURE <TAB>. | High / Medium | ● active | [EXP-2071](../experiments/EXP-2071-rom2-route/) |
| R2-SESSION-205 | EN inn Talk opens a modal box with the speaker's face and one page with Ok; the mage's talk ran 8 pages, mage and hero faces in turn, the peasant's 2 pages; clicks outside the box changed nothing. | High / Medium | ● active | [EXP-2071](../experiments/EXP-2071-rom2-route/) |
| R2-SESSION-206 | The EN town-1 shop opens on six shields with prices, an empty table and the hero row holding gold 1,000; a bought shield takes the first hero cell ahead of the gold, and its sale returns it to its shelf cell. | High / Medium | ● active | [EXP-2071](../experiments/EXP-2071-rom2-route/) |
| R2-SESSION-207 | The EN town-1 square captions INN, SHOP, START MISSION, SCHOOL OF MAGIC AND MARTIAL ARTS and the statue's main-menu hint; seven other spots show none; INN and SHOP open their rooms, whose Exit returns to the square. | High / Medium | ● active | [EXP-2071](../experiments/EXP-2071-rom2-route/) |
| R2-SESSION-208 | The EN first mission opens on a fogged forest map with a one-page dialogue spoken by the hero; after Ok the panel shows a minimap, two rows of four command icons and the hero portrait. | High / Medium | ● active | [EXP-2071](../experiments/EXP-2071-rom2-route/) |

### R2-SESSION-201

Steps s1.43, s2.01..s2.20, s2.22.

The page is a chapel with four stained-glass hero windows (pointer points
(148,166), (212,166), (424,166), (488,166)), three difficulty icons along
the top ((32,36), (320,36), (604,36)), crossed bones bottom left (48,438)
and bottom right (588,438), and the name field `Name: Aldor|` at the bottom
with a blinking-caret bar. Hover captions: MALE FIGHTER, FEMALE FIGHTER,
FEMALE MAGE, MALE MAGE; EASY, MEDIUM, HARD; RETURN TO MAIN MENU, CONTINUE.
A hovered window is drawn brighter.

| Click | Pedestal figure | Name |
|---|---|---|
| FEMALE FIGHTER | a woman with a bow | Sagita |
| FEMALE MAGE | a woman in a purple robe with a staff | Galinel |
| MALE MAGE | a bearded man in a red robe with a staff | Gildarius |
| MALE FIGHTER | a man with a sword | Aldor |

A difficulty click draws that icon coloured and the others grey stone; the
hero stays. RETURN TO MAIN MENU shows the menu; New Game again shows MALE
FIGHTER, Aldor, MEDIUM and the tip panel (s2.20), also in run B6b after B6
had written two saves (s1.43). CONTINUE opens the detail page
(R2-SESSION-202).

Relation to existing claims. It agrees with R2-ENGINE-284 (four heroes,
three difficulties, Cancel, OK and one campaign name field), R2-ENGINE-283
(OK to detail, Cancel to the main menu) and R2-ENGINE-386 (prompt and caret).

**Confidence.** High for the opening values, click results and names
(screens waiting for input). Medium for each hover caption (one shot).

**Unknown.** Typing a name; Enter and Esc on the page; the highlight cycle
of R2-ENGINE-289 (not distinguished in 10-s shots).

**Evidence.** [EXP-2071](../experiments/EXP-2071-rom2-route/)

### R2-SESSION-202

Steps s2.23, s2.31..s2.40, s2.44..s2.46, s2.49, s2.67..s2.70, s2.90, s3.74.

Opening values on the detail page (s2.23, s2.53, s2.67): BODY 40, AGILITY
36, MIND 25, SPIRIT 17, pool 0; HEALTH 139/142, MANA 0/0, DMG 12-19, ATTACK
78, ABSORB 4, DEFENSE 43; BLADE 20, AXE 0, BLUDGEON 0, PIKE 0, SHOOTING 10;
FIRE, WATER, AIR, EARTH, ASTRAL 8 each; WEIGHT 23.6, XP 7320, SIGHT 6.4,
SPEED 19. The hero wears an iron plate cuirass (portrait hover: IRON PLATE
CUIRASS, DEFENSE +12, ABSORPTION +2) and holds a sword.

The pillar holds four weapon icons; a hover shows that weapon class's text
box, and a click moves the skill 20 to it:

| Click | Skills | DMG | ATTACK | DEFENSE | WEIGHT |
|---|---|---|---|---|---|
| axe | AXE 20, BLADE 0 | 12-21 | 75 | 43 | 24.6 |
| mace | BLUDGEON 20, BLADE 0 | 11-18 | 77 | 43 | 23.6 |
| spear | PIKE 20, BLUDGEON 0 | 12-19 | 76 | 45 | not read |
| sword | BLADE 20, PIKE 0 | 12-19 | 78 | 43 | 23.6 |

The portrait shows the chosen weapon (axe, spear). The four attribute
labels show a description box; the stats sheet shows none. Accept opens the
town square, no other screen within 4 s (s2.90). In the inn the hero stats
(s3.74) show the same values except HEALTH 142/142.

Relation to existing claims. It agrees with R2-ENGINE-286 (activation with
the template values and pool 0) and R2-ENGINE-283 (Accept to the town). The
sheet's colours are the 16-bit packings of R2-ENGINE-388's (label
(185,159,73) to (189,158,74), value (107,154,120) to (107,154,123), heading
(150,90,0) to (148,89,0)): agrees. R2-SESSION-131 places the hero's values
in the actor; this claim adds what is shown.

**Confidence.** High for the sheet's rows and headings, the weapon clicks
moving the skill 20 and the portrait showing the chosen weapon (screens
waiting for input). Medium for every number (the attributes, pool, HEALTH
139/142 and 142/142, the weapon table and the resistances): each is read by
eye from the 8-9 pixel font, with no recorded crop, zoom or glyph-template
read.

**Unknown.** Why HEALTH is 139 on the generator and 142 in the inn (the
actor's health regenerating between the two is one reading, not tested);
the SHOOTING weapon the tip's five classes imply (four icons shown).

**Evidence.** [EXP-2071](../experiments/EXP-2071-rom2-route/)

**Amended.** EN character creation sets current health to the recomputed maximum at L2.26485. The default fighter maximum is 142 (R2-ENGINE-290). The full write sequence from the preview remains Unknown. [EXP-2404 Q23](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q23).

**Amended.** [EXP-2418](../experiments/EXP-2418-rom2-runs-7/EXP-2418.md) question 1 answers the Unknown (High for the writes, one run of EN). The page shows 139/142 because two steps set the two numbers. The template load `L2.26673` writes current = greatest = 139 while the experience
is 1. The chosen skill of 20 (`L2.16131`) then raises the greatest value to 142; the recompute only bounds the current value from above (`L2.26675`), so 139 stays. Nothing grows with time: Body 39 shows 132/135, Body 40 again 139/142.
Accept makes a new hero, and `L2.26485` fills him: 142/142 in the inn (only the male fighter was accepted). The other three heroes show the same gap: fighter woman 120/123; mage 41/42, mana 96/99; mage woman 28/29, mana 154/157. Table `evidence/runs/e1-health.tsv`.
This closes that sentence.

### R2-SESSION-203

Steps s3.20..s3.28, s3.31, s3.33, s3.34.

The inn page: the selected patron's stats top left, three buttons top right
(the first blank, Talk, Exit), the selected patron's portrait bottom left,
the innkeeper centre, the hero panel bottom right (R2-SESSION-204) and
three patron sprites at the bottom centre. The seats are the rectangles
(176,416)-(224,480), (224,416)-(272,480) and (272,416)-(320,480); their
green backs are pixel-equal at the sampled points. Patron 0 is selected at
entry.

| Seat | Card heading | Card values |
|---|---|---|
| 0 | MERCENARY CROSSBOWMAN | BODY 32, AGILITY 32, MIND 28, SPIRIT 22, HEALTH 156/156, DMG 23-37, ATTACK 156, DEFENSE 138, SHOOTING 48 |
| 1 | PEASANT | BODY 25, AGILITY 20, MIND 25, SPIRIT 20, HEALTH 55/55, DMG 0-0, ATTACK 3, DEFENSE 6, skills 0 |
| 2 | MERCENARY MAGE | BODY 35, AGILITY 40, MIND 45, SPIRIT 50, HEALTH 158/158, MANA 604/604, DMG 21-43, DEFENSE 39, WATER 99, AIR 99, SPELLCASTER |

A seat click selects it. The first button stays blank for each selection;
the hover of Talk and Exit draws the word lighter; seat hovers show no
caption. No price shows. The left portrait shows the patron in full
figure; its hover shows that patron's armour text (MITHRILL CUIRASS for the
crossbowman). The inn tip names a Hire button and greenish-gray backs for
mercenaries; neither showed.

Relation to existing claims. It agrees with R2-ENGINE-247 (three stage-10
talk entries seated at (176,416), (224,416), (272,416)), R2-ENGINE-246 (button
targets; a selected talk entry has a blank first caption) and R2-ENGINE-497
(no hire seat): the three patrons are talk entries, including the two
labelled MERCENARY. Which NPC ID each seat holds is Medium, by
R2-ENGINE-247's order (third seat NPC 517, topic 10). It narrows
R2-ENGINE-247's Unknown actor-to-art join to these three sprites and
portraits.

**Confidence.** High for the seats, the card headings and portraits and the
blank button (screens waiting for input). Medium for the card numbers (read
by eye from the 8-9 pixel font, no recorded crop, zoom or glyph-template
read), for the NPC IDs and for each hover.

**Unknown.** A click on the blank button; the crossbowman's talk; a hire
offer at a later stage.

**Evidence.** [EXP-2071](../experiments/EXP-2071-rom2-route/)

### R2-SESSION-204

Steps s3.29, s3.30, s3.32, s3.62, s3.72..s3.75.

The hero panel (480,238)-(640,480) in the inn shows the hero's portrait in
an oval frame. Icons and hover captions: bottom left (490,457) PREVIOUS
HERO, bottom right (612,457) NEXT HERO, top right eye (622,253) SWITCH TO
STATS <TAB>; the top-left corner (490,253) has no icon and no caption in
the inn, while the shop's panel draws an icon there (s3.62). The portrait
hover shows IRON PLATE CUIRASS, DEFENSE +12, ABSORPTION +2. A click on the
eye replaces the portrait with ALDOR's stats sheet (the layout of the
patron card) and the caption at the pointer becomes SWITCH TO PICTURE
<TAB>; 10 s later the sheet stays.

Relation to existing claims. R2-ENGINE-246 and R2-ENGINE-249 attach the
campaign hero panel at (640-panelWidth,0); the drawn portrait and icons are
in the lower half under the button area, and whether the panel rectangle
starts at y 0 is Unknown. The sheet agrees with R2-ENGINE-388's layout.

**Confidence.** High for the stats swap (a screen waiting for input).
Medium for each caption (one shot).

**Unknown.** The second eye click (sent 0.1 s before the run was stopped);
the Tab key; PREVIOUS HERO and NEXT HERO clicks; the shop and mission icons.

**Evidence.** [EXP-2071](../experiments/EXP-2071-rom2-route/)

### R2-SESSION-205

Steps s3.40..s3.55.

Talk with the mage selected opens a purple box over the inn: the speaker's
face in a frame on the left, one page of white text in a Gothic-style font,
and Ok. A page waits for Ok (equal shots 10 s apart). Pages and speakers:

| Talk | Pages | Speaker face per page |
|---|---|---|
| mage | 8 | mage, mage, hero, mage, hero, mage, hero, hero |
| peasant | 2 | peasant, peasant |

The hero's face is Aldor's. The mage's face differs from the mage's
full-figure card portrait and from its seat sprite. The mage's pages tell
of Lord Skrakan seeking an envoy and the way to his tower; the hero accepts
the journey. While the box is open, clicks on a seat and on Talk change
nothing. After the last Ok the box closes; the inn shows again.

Relation to existing claims. It agrees with R2-ENGINE-051 (pages with an
optional portrait, advanced by the box's button) and R2-ENGINE-220 (TALK
on a talk actor). With R2-ENGINE-247's order the mage is NPC 517 with topic
10, the talk that sets flag 0x301 (R2-SESSION-128); the gate then worked
(R2-ENGINE-567). Medium: the gate was not tried before the talk.

**Confidence.** High for the page counts, faces and the modal box (each
page waited for input). Medium for the NPC and topic identity.

**Unknown.** The crossbowman's talk; a repeated talk in one visit
(R2-ENGINE-499).

**Evidence.** [EXP-2071](../experiments/EXP-2071-rom2-route/)

### R2-SESSION-206

Steps s3.60..s3.67.

Opening state: left, a grid of six shield cells, 2 by 3, each with a
number at its top right (3, 3, 5, 12, 21, 88) and some with one at the
bottom left (6, 2, 5, 6); centre, the shop room with the shopkeeper; right,
the plaques (R2-ENGINE-568) and the hero panel; below, a row of five empty
wooden table cells and the hero row of five cells with a gold pile of
1,000 in the first. Cell backs: shelf cells dark grey, filled hero cells
teal, empty hero cells an ornate dark pattern. Hover captions: ARMOR (the
armour stand), SHOPKEEPER, YOUR HERO'S INVENTORY; an item hover shows its
text (LEATHER SMALL SHIELD, DEFENSE +3).

The deal: the first shield dragged to the table empties its shelf cell;
Buy moves it to the first hero cell, with 2 at its corner, and the gold
pile to the second cell. The shield dragged from the hero row to the table
and Sell returns it to shelf cell 0 with 3 at its corner; the gold pile is
back in the first hero cell.

Relation to existing claims. It agrees with R2-SESSION-131 (gold 1,000 at
town 1; Medium there, shown here), R2-ENGINE-266 (buy to the hero, sale
back into a category) and R2-ENGINE-267 (the top-right number is the unit
price, the hero cell's (P+1)/2). R2-ENGINE-249's child (0,303,480,390),
named shop inventory there, holds the deal table, and the shelf grid is in
(0,0,164,303); a role narrowing (Medium).

**Confidence.** High for the shown states: the cell layout, the six
shields, where the bought shield and the gold pile sit (screens waiting for
input). Medium for every number (the cell numbers, the plaque and gold
values 1,000 and 997), read by eye from the 8-9 pixel font with no recorded
crop, zoom or glyph-template read, and for the meaning of the cell numbers
beyond the one price checked.

**Unknown.** The bottom-left numbers (quantity is one reading); the other
shelves and room spots; Undo.

**Evidence.** [EXP-2071](../experiments/EXP-2071-rom2-route/)

### R2-SESSION-207

Steps s3.02..s3.14, s3.20, s3.55, s3.60, s3.68.

| Spot, pointer point | Hover caption | Click |
|---|---|---|
| statue (375,330) | CLICK TO BRING UP THE MAIN MENU | not sent |
| left building door (150,370) | INN | the inn |
| far gate (205,170) | START MISSION | the first mission (R2-ENGINE-567) |
| archway (280,300) | SHOP | the shop |
| rotunda (505,340) | SCHOOL OF MAGIC AND MARTIAL ARTS | not sent |

No caption at the hanging sign, the horse and cart, the man and the woman
at the statue, the blue shield sign and the two upper walls. Each room
showed within 4 s of its click; its Exit returned to the square with the
square tip (R2-ENGINE-563). After the inn a covered wagon stood bottom left.

Relation to existing claims. It agrees with R2-ENGINE-241: five captions on
the five selectors with tips (inn, shop, gate, menu, school) and none on
the figure selectors; inn and shop clicks open their rooms.

**Confidence.** High for the room entries and returns. Medium for each
caption (one shot).

**Unknown.** The school and statue clicks (R2-ENGINE-241 reads the school
click as opening no room); spots between the pointer points.

**Evidence.** [EXP-2071](../experiments/EXP-2071-rom2-route/)

### R2-SESSION-208

Steps s4.01, s4.02, s5.01..s5.08.

The first screen is a forest map under fog with a dialogue box: the hero's
face (Aldor) on the left, one page in which the hero remarks that the land
grows deserted near the Great Mage's tower, and Ok; the panel's portrait
oval shows a signpost while the box is open. After Ok (s5.01) the hero
stands near a signpost with a green health bar, and the right panel shows a
minimap with a white view frame, two rows of four command icons and the
hero portrait with two small icons above and two below. Hovers: GUARD <G> at
(575,192) and DEFEND <D> at (607,192), points on the border between the icon
rows; none at (575,160), (607,160), the minimap and the map centre; the
portrait shows IRON PLATE CUIRASS. No hired unit is in view.

Relation to existing claims. It agrees with R2-ENGINE-051 (a dialogue page
with a portrait) and shows no mission tip (R2-ENGINE-309).

**Confidence.** High for the dialogue and the panel layout (screens waiting
for input). Medium for the two captions, whose icons are not identified.

**Unknown.** Which icon each caption belongs to; the other six icons; the
minimap content; the hero's values in memory.

**Evidence.** [EXP-2071](../experiments/EXP-2071-rom2-route/)

## The EN original's town, inn and mission panel, observed further

Runtime observation of the EN original `allods2.exe` in a 640x480 client
(EXP-2072 runs C1, C2 and C3), from the town-1 inn to the first mission.
Steps are catalogue step ids; the
[receipt](../experiments/EXP-2072-rom2-route-rest/evidence/receipt-en.tsv)
gives each step's screenshot name and PNG SHA-256. Shots are at least 10 s
apart. The game menu, the gate and the shop controls are R2-ENGINE-569 to
R2-ENGINE-576.

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-213 | At the first EN town-1 inn visit the crossbowman's Talk is one page with his face and Ok; the blank first button shows no caption, and a click on it changes nothing with any of the three patrons selected. | High / Medium | ● active | [EXP-2072](../experiments/EXP-2072-rom2-route-rest/) |
| R2-SESSION-214 | The EN inn hero panel's eye and the Tab key each swap the portrait and the stats sheet on every press; PREVIOUS HERO and NEXT HERO keep the one hero; a portrait click shows the cuirass text, a right-click nothing. | High / Medium | ● active | [EXP-2072](../experiments/EXP-2072-rom2-route-rest/) |
| R2-SESSION-215 | In the EN town-1 shop clicks on room objects pick one of four shelves, ARMOR, WEAPONS, SCROLLS, BOOKS & POTIONS and MAGIC ITEMS; the first ARMOR page differed between new games. | High / Medium | ● active | [EXP-2072](../experiments/EXP-2072-rom2-route-rest/) |
| R2-SESSION-216 | On the EN town-1 square a school (rotunda) click showed no screen, box or caption at 3 s and 13 s; a statue click opens the game menu of R2-ENGINE-569 over the square. | High / Medium | ● active (amended) | [EXP-2072](../experiments/EXP-2072-rom2-route-rest/) |
| R2-SESSION-217 | In the EN first mission the portrait frame's icons are OPEN SPELLBOOK <Q>,<B>, SWITCH TO STATS <TAB>, OPEN INVENTORY <~>,<I> and MAIN MENU <ESC>; spellbook, stats and inventory open and close on clicks. | High / Medium | ● active | [EXP-2072](../experiments/EXP-2072-rom2-route-rest/) |
| R2-SESSION-218 | The EN generator detail page draws no eye on the portrait frame; hovers at its top corners show no caption, and two clicks at 622,253 and Tab presses leave the page unchanged; the stats sheet always shows. | High / Medium | ● active | [EXP-2072](../experiments/EXP-2072-rom2-route-rest/) |

### R2-SESSION-213

Steps r1.01..r1.08, r1.30, r1.31.

Seat clicks at (247,445), (200,445) and (295,445) select the peasant, the
crossbowman (card MERCENARY CROSSBOWMAN with R2-SESSION-203's values) and
the mage. The blank first button (553,65), with the crossbowman selected,
shows no caption on hover; a click changes nothing but the pointer: no
hire, no price, no box, the seats and the hero panel unchanged. With the
peasant and with the mage selected the button stays blank and a click
changes nothing. Talk (553,112) with the crossbowman selected opens the
modal box of R2-SESSION-205 with his face (helmet, mail) and one page, in
which he declines to travel to distant lands; Ok (315,308) closes it to
the inn. Two clicks on the inn floor after it change nothing.

Relation to existing claims. It agrees with R2-SESSION-203 and settles its
Unknown blank-button click and crossbowman's talk. It agrees with
R2-ENGINE-246 (a selected talk entry has a blank first caption),
R2-ENGINE-497 (no hire seated) and R2-SESSION-205 (the page box with Ok).
The Hire button the inn tip names (R2-ASSET-135) still did not show.

**Confidence.** High for the blank button doing nothing and the one-page
talk (states waiting for input). Medium for the hover (one shot), the card
numbers and the talk text read.

**Unknown.** A hire offer at a later stage. An inn visit after the first
mission would settle it.

**Evidence.** [EXP-2072](../experiments/EXP-2072-rom2-route-rest/)

### R2-SESSION-214

Steps r1.20..r1.28.

| Input | Result |
|---|---|
| eye (622,253), hover | SWITCH TO STATS <TAB> left of the icon |
| eye, first click | the stats sheet ALDOR replaces the portrait |
| eye, second click | the portrait again |
| Tab, first press | the stats sheet |
| Tab, second press | the portrait again |
| PREVIOUS HERO (490,457), click | caption PREVIOUS HERO; Aldor's portrait stays |
| NEXT HERO (612,457), click | caption NEXT HERO; Aldor's portrait stays |
| portrait (555,330), click | the IRON PLATE CUIRASS text box; no screen opens |
| portrait, right-click | no box, no screen |

Relation to existing claims. It agrees with R2-SESSION-204 and settles its
Unknowns: the second eye click, the Tab key and the PREVIOUS HERO and NEXT
HERO clicks. The caption position agrees with R2-ENGINE-564 (a box past
the right edge moves left).

**Confidence.** High for the swaps and the kept hero (each press changed a
state that waited). Medium for each caption (one shot).

**Unknown.** PREVIOUS HERO and NEXT HERO with two heroes. A run after a
hire would settle it.

**Evidence.** [EXP-2072](../experiments/EXP-2072-rom2-route-rest/)

### R2-SESSION-215

Steps r2.01, r2.04..r2.12, rb.01, rb.06, rb.11, rb.16.

| Room object clicked | Caption | First grid view |
|---|---|---|
| shield on the right wall (435,140), helmet on the stand (410,190), armour (385,255), red shield behind the shopkeeper (370,190) | ARMOR | shields |
| polearm rack (200,180), swords and axes (240,240), chains and maces (255,200) | WEAPONS | blades |
| top-shelf bottles (280,90) | SCROLLS, BOOKS & POTIONS | two potions and four scrolls |
| amulets (350,60) | MAGIC ITEMS | six staffs |

First ARMOR view, top-right numbers (eye reads): C1 3, 5, 11, 12, 21, 113;
C3 3, 3, 11, 12, 21, 44; R2-SESSION-206's run 3, 3, 5, 12, 21, 88. The
first WEAPONS view reads 25, 50, 63, 100, 125, 150 in C1 and C3.

Relation to existing claims. It settles R2-SESSION-206's Unknown other
shelves and room spots. Four shelves agree with the four category lists of
R2-ENGINE-266. That stock differs between new games is consistent with
R2-ENGINE-266's refills; the producer of the stock is not observed here.

**Confidence.** High for the shelf each object picks, the item kinds per
shelf and that the first ARMOR view differs between games (different item
icons). Medium for each caption (one shot per object) and every number.

**Unknown.** Room spots not clicked; each item's text. A run with one hover
per cell and a click on each further room spot would settle them.

**Evidence.** [EXP-2072](../experiments/EXP-2072-rom2-route-rest/)

### R2-SESSION-216

Steps r4.01..r4.03, ra.01.

A hover and click on the school rotunda (505,340) leave the square: no
screen, box or caption 3 s after the click and the square unchanged at
13 s. A click on the statue (375,330) opens the game menu box
(R2-ENGINE-569) in C1 and C3.

Relation to existing claims. It agrees with R2-ENGINE-241 (the school
selector opens no room; the menu selector posts 0x41f) and settles
R2-SESSION-207's Unknown school and statue clicks. The statue's caption
"main menu" names the in-game menu of R2-ENGINE-441, not the main menu of
R2-ENGINE-565.

**Confidence.** High that the school opens no screen that waits and that
the statue opens the menu (states waiting for input). Medium that nothing
shows at all after the school click: a screen under 3 s is not excluded.

**Unknown.** The later appearance of the rotunda in play. Compare the same town square after mission 20.

**Evidence.** [EXP-2072](../experiments/EXP-2072-rom2-route-rest/)

**Amended.** The EN school selector in town 1 returns without opening at any stage (R2-ENGINE-241). The druid square has no arm for 4. Kaarg uses 4 for dialogue. [EXP-2404 Q29](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q29).

### R2-SESSION-217

Steps r1.40..r1.50, r2.25, r2.26.

After the opening dialogue's Ok the portrait frame shows four corner
icons:

| Icon, pointer point | Hover caption | Click | Second click |
|---|---|---|---|
| top left (490,255) | OPEN SPELLBOOK <Q>,<B> | a 2x11 grid of empty dark green cells along the map's bottom | the grid closes |
| top right eye (622,255) | SWITCH TO STATS <TAB> | the stats sheet ALDOR | the portrait |
| bottom left (490,457) | OPEN INVENTORY <~>,<I> | a row along the bottom: a gold pile of 1,000 and four empty cells; caption CLOSE INVENTORY <~>,<I> | the row closes |
| bottom right (622,457) | MAIN MENU <ESC> | not clicked | |

In the town-1 shop the top-left icon opens the same 2x11 grid in place of
the table row, with the caption CLOSE SPELLBOOK and a key hint read <D>,<B>
(eye read); a second click restores the table row. In the inn the bottom
corners hold PREVIOUS HERO and NEXT HERO instead (R2-SESSION-214).

Relation to existing claims. It narrows R2-SESSION-208's Unknowns: the
four small portrait icons carry these captions, and GUARD and DEFEND belong
to the command rows. It agrees with R2-SESSION-204 (the shop's panel draws
an icon top left). The grid opens for a hero with MANA 0/0
(R2-SESSION-202) and shows no spell; R2-ENGINE-322's spellbook field is
not observed.

**Confidence.** High for the open and close states (each waited for
input). Medium for each caption and for 1,000.

**Unknown.** The MAIN MENU click and the keys Q, B, I, ~ and Esc in the
mission; what the four inventory cells hold beyond the gold. A mission run
sending them would settle it.

**Evidence.** [EXP-2072](../experiments/EXP-2072-rom2-route-rest/)

### R2-SESSION-218

Steps r5.01..r5.07.

On the detail page, with the tip closed, no icon is drawn at the portrait
frame's corners. Hovers at (622,253) and (490,253), the inn's eye and
top-left points, show no caption. Two clicks at (622,253) and two Tab
presses with the pointer there leave the page digest-equal to r5.01. A
third Tab with the pointer at (320,40) leaves the stats sheet at the bottom
left and the portrait at the right; the PNG differs from r5.01 by the
pointer.

Relation to existing claims. It agrees with R2-SESSION-202 (the stats
sheet on the page). The eye and Tab swap of the inn panel (R2-SESSION-214)
has no counterpart on this page.

**Confidence.** High for the four digest-equal inputs. Medium for the
third Tab (compared by eye) and for each hover (one shot).

**Unknown.** Other keys on the page. A key census run on the page would
settle it.

**Evidence.** [EXP-2072](../experiments/EXP-2072-rom2-route-rest/)

## The EN original's mission portrait block at 1024x768, observed

Runtime observation of the EN original `allods2.exe` launched with
`-1024` (EXP-2074 run K1), in the first mission after the opening
dialogue. Steps are catalogue step ids; the
[receipt](../experiments/EXP-2074-rom2-mission-1024/evidence/receipt-en.tsv)
gives each step's screenshot name and PNG SHA-256, and
[measures](../experiments/EXP-2074-rom2-mission-1024/evidence/measures.txt)
the pixel measurements. The screen layout is R2-ENGINE-588.

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-221 | At 1024x768 the EN mission portrait block has three icons and no stats eye in these shots; two Tab presses left the column unchanged (Medium); the spellbook opens 2x12 cells, the inventory a gold cell and 8 cells. | High / Medium | ● active | [EXP-2074](../experiments/EXP-2074-rom2-mission-1024/) |

### R2-SESSION-221

Steps k3.01..k3.12.

| Icon, pointer point | Hover caption | Click | Second click |
|---|---|---|---|
| top left (872,257) | OPEN SPELLBOOK <Q>,<B> | a panel across the map's bottom, rows 683..768, x 0..848: ornament ends and two rows of 12 empty dark green cells at a 38-pixel pitch | the panel closes |
| bottom left, bag (872,460) | OPEN INVENTORY <~>,<I> | a panel across the map's bottom, rows 678..768: red-gem ends, a gold cell 1,000 and 8 empty cells with a skull ornament at an 80-pixel pitch (9 cells) | the panel closes |
| bottom right, key (1004,460) | MAIN MENU <ESC> | the mission game menu box (R2-ASSET-148); Return to Game closes it | |
| top right (1004,257) | none; no icon is drawn there | not clicked | |

- The stats sheet is drawn below the portrait in every shot of this run,
  k2.03..k3.12 (R2-ENGINE-588); two Tab presses with the pointer on the
  map left the column unchanged apart from the minimap patch in the two
  shots (k3.09, k3.10); no key was shown to reach the game.
- A second click on each panel icon restores the map and the column
  outside the animated explored area and the minimap (k3.03, k3.06).
- Cell counts are repeated-template hits in the panel shots: 12 per
  spellbook row in both rows, 8 skull cells after the gold cell.

Relation to existing claims. At 640x480 R2-SESSION-217 gives four icons
with SWITCH TO STATS <TAB> top right, a 2x11 spellbook grid and an
inventory of a gold pile and four cells; at 1024x768 no eye is drawn
in these shots, the sheet is drawn in every shot, and the panels hold 2x12 and 1+8 cells. It
settles R2-SESSION-217's Unknown on the MAIN MENU click.

**Confidence.** High for the three icons, no eye drawn in the named shots, the sheet
drawn in every shot of this run, the open and close states and the cell
counts (pixel repeats). Medium that Tab changes nothing: the column was
pixel-equal in the two shots after two presses, but no key was shown to
reach the game at 1024x768. Medium for each caption (one
hover shot, small font).

**Unknown.** The keys Q, B, I, ~ and Esc at 1024x768; what the cells
hold beyond the gold; the hero's portrait click.

**Evidence.** [EXP-2074](../experiments/EXP-2074-rom2-mission-1024/)

## The EN original's mission menu, inventory, spellbook, messages and town at 1024x768, observed

Runtime observation of the EN original `allods2.exe` launched with
`-1024` (EXP-2075 runs L1 and L2), in the first town and the first
mission. Steps are catalogue step ids; the
[receipt](../experiments/EXP-2075-rom2-screens/evidence/receipt-en.tsv)
gives each step's screenshot name and PNG SHA-256, and
[measures](../experiments/EXP-2075-rom2-screens/evidence/measures.txt)
the pixel measurements.

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-227 | In the EN first mission at 1024x768 each game-menu button opens its own box; a typed save name and Ok write a new save, Delete asks Yes/No; End Quest and the town's Abort Game reach the main menu with no question. | High / Medium | ● active (amended) | [EXP-2075](../experiments/EXP-2075-rom2-screens/) |
| R2-SESSION-228 | At 1024x768 the EN shop hero row and mission backpack show item captions on hover; eight drag and click inputs, named by step, moved no item between cells; I and ~ toggle the backpack; a portrait right-click deselects the hero. | High / Medium | ● active (amended) | [EXP-2075](../experiments/EXP-2075-rom2-screens/) |
| R2-SESSION-229 | At 1024x768 the EN mission spellbook toggles on its icon, Q and B, stands above an open backpack, draws no page control (one spell, hero without a caster), and shows a bought scroll as one spell icon with no hover caption. | High / Medium | ● active | [EXP-2075](../experiments/EXP-2075-rom2-screens/) |
| R2-SESSION-230 | In the EN first mission at 1024x768 no message appeared in 2 minutes idle after the dialogue nor on the first walk and fight; a signpost click opens a box that pauses the game until Ok. | High / Medium | ● active | [EXP-2075](../experiments/EXP-2075-rom2-screens/) |
| R2-SESSION-231 | At 1024x768 the EN inn behaves as at 640x480 at (192,144): the crossbowman's one-page talk, no hire, the eye and Tab swaps, PREVIOUS and NEXT HERO keeping Aldor; the eye caption reaches x 948 and NEXT HERO x 871, past the 640 picture. | High / Medium | ● active | [EXP-2075](../experiments/EXP-2075-rom2-screens/) |

### R2-SESSION-227

Steps m1.01-m1.34; the file effects were read from the copy's save files after each step; those listings are not retained.

| Button (mission menu) | Opens | Leaving it |
|---|---|---|
| Save Game | the Save Game box of R2-ENGINE-570 | see below |
| Load Game | the Load Saved Game box of R2-ENGINE-571 | Cancel closes box and menu |
| Game Options | a box: Game Speed slider, nine checkboxes, AutoCast for units (Own, Allies, Neutral), radio groups Formation Mode, Retreat Mode, AutoCast mode, Ok, Cancel | Cancel closes box and menu |
| Sound Options | the box of R2-ENGINE-572 with four tracks listed | Esc closes box and menu |
| Quest Objectives | one objective text with Ok | Ok closes box and menu |
| End Quest | a box: Victory! (grey), Exit to Main Menu, Exit to Windows, Return to Game | Return to Game closes it |
| Return to Game | closes the menu (R2-SESSION-221) | |

- Save page: the name field takes typed letters (shown lower case); Ok
  with a new name writes `game0000.sav` in the copy and closes box and
  menu; the list then shows <<< Empty Slot >>> and the name. Ok with that
  row selected rewrites the file with no question. Delete opens a box
  asking whether to delete the named game, Yes and No; No returns to the
  box; Yes removes the row and the file and leaves the box open.
- End Quest, Exit to Main Menu shows the main menu with no question
  (digest-equal 10 s later). The town game menu's Abort Game opens a box of
  Exit to Main Menu, Exit to Windows and Return to Game; its Exit to Main
  Menu does the same. The way back is the main menu's Load Game: Restart
  last mission gives the mission start with the opening dialogue, Abort
  mission and return to town the square.
- Esc on the mission opens the menu, Esc again closes it.

**Confidence.** High for each box opening and closing, the box states
the shots show (one click closes the save box with no question; the list
shows only <<< Empty Slot >>> after Yes) and the screens reached. Medium
for the file effects (the new file, the rewrite with changed time and the
same size, the removal after Yes): their listings are not retained.
Medium for each label and text (eye reads, one shot).

**Unknown.** Victory! and Exit to Windows (not clicked); the Game Options
and Sound Options controls.

**Evidence.** [EXP-2075](../experiments/EXP-2075-rom2-screens/)

**Amended.** EN Victory sends 0x41d and, with the campaign flag set, enters the transition (R2-ENGINE-5436). Exit to Windows sends 0x10. Final close and file effects remain Unknown. [EXP-2404 Q12](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q12).

### R2-SESSION-228

Steps m2.01-m2.29, m3.14, n4.06; measures "region equality".

- Shop hero row (five cells, R2-SESSION-206) and mission backpack (nine
  cells, R2-SESSION-221) hover captions: an item its name and values
  (BRONZE BUCKLER / DEFENSE +3; SCROLL OF HEAL / DAMAGE: 21-42 / RANGE: 7),
  the mission gold MONEY, an empty cell and the shop gold YOUR HERO'S
  INVENTORY, the backpack's end gems SCROLL LEFT and SCROLL RIGHT.
- Items stay packed from the left (buckler, scroll, gold). In the
  mission a drag to an empty cell (m2.12), a click then a click on another
  cell (m2.17), a drag onto the portrait (m2.18), a drag onto the gold
  (m2.19), the gold onto the buckler (m2.20) and a right-click (m2.21)
  each left the row pixel-equal; in the shop a drag of the gold (m2.02)
  and of the buckler (m2.09) left the hero row pixel-equal; the gems
  changed nothing. The pick click m2.16 has no equality line. The shop buy
  drag m2.06 is the control that a drag of this kind works in the town.
- I and ~ each toggle the backpack as its icon does.
- A portrait click changes nothing; a right-click deselects the hero:
  NO UNITS SELECTED in the portrait, an empty stats sheet, NO HERO
  SELECTED in the backpack row; a click on the hero selects him again.

**Confidence.** High for the unchanged rows of those inputs, the toggles and the
deselection. Medium for each caption (one hover shot).

**Unknown.** Whether another input (ground drop, modifier key) moves an
item.

**Evidence.** [EXP-2075](../experiments/EXP-2075-rom2-screens/)

**Amended.** EN mission strip motion with Shift takes all gold into the hand (R2-ENGINE-5557, R2-ENGINE-5586). A completed ground drop remains Unknown. [EXP-2404 Q1](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q1).

### R2-SESSION-229

Steps m3.01-m3.20, m2.22, m2.23; measures "bottom panels".

- OPEN SPELLBOOK, Q and B each open and close the spellbook. With the
  backpack open it stands directly above it, rows 593..677; closing the
  backpack moves it to the bottom (R2-SESSION-221).
- Its ornaments show no caption; a click on the right one changes
  nothing; no page control is drawn in the opened book with one spell,
  hero without a caster, in four shots (m3.05-m3.08).
- After buying a scroll of heal in the town, the spellbook shows one icon
  (a purple heart with a white cross) in the first row's fifth cell; a
  click draws the cell lighter; hovers of 1.5 s and 3.5 s show no caption.

**Confidence.** High for the toggles, the stacking rows and the icon.
Medium that no page control is drawn (one spell, hero without a caster,
four shots) and that a spell icon shows no hover text (two hovers).

**Unknown.** Pages with more spells; a spell's text with a caster hero.

**Evidence.** [EXP-2075](../experiments/EXP-2075-rom2-screens/)

### R2-SESSION-230

Steps m5.01-m5.16, m4.04-m4.06, m5.10, n4.01-n4.05; measures "idle
series".

- Nine shots 15 s apart with no input after the opening dialogue's Ok
  changed only the map animation and the minimap patch; no box or text.
  About 1 minute of walking and 40 s of fighting creatures showed none.
- The signpost shows no hover caption. A click walks the hero to it and
  opens a box to his right with one line and Ok; the screen darkens and
  the frame is digest-equal 10 s later; Ok closes it.

**Confidence.** High for the absence in the recorded shots, the box, its
wait and Ok's close. Medium for its text (R2-ASSET-150).

**Unknown.** Messages later in the mission; a box shown for less than the
shot spacing.

**Evidence.** [EXP-2075](../experiments/EXP-2075-rom2-screens/)

### R2-SESSION-231

Steps m6.01-m6.13; measures "non-black pixels right of x 832".

- R2-SESSION-213 and R2-SESSION-214 hold at 1024x768 with every control
  at its 640 point plus (192,144): the crossbowman's Talk is one page with
  Ok, the blank first button shows no caption and a click leaves the right
  panel pixel-equal, the eye and Tab swap portrait and stats sheet on each
  press, PREVIOUS HERO and NEXT HERO keep Aldor.
- The SWITCH TO STATS <TAB> caption (eye hover) extends past x 832 into
  the black surround to x 948; the NEXT HERO caption to x 871. A 4-px
  column at x 949, y 379..395 stands in the hover shots, is no part of a
  caption and is excluded.

**Confidence.** High for the states and the pixels outside the picture.
Medium for each caption.

**Evidence.** [EXP-2075](../experiments/EXP-2075-rom2-screens/)

## Nine EN saves and selected LOAD path

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-233 | Nine frozen EN ROM2 saves have exact physical and decoded-document partitions under the selected successful-transfer grammar; decoded lengths are 4408..72936 bytes. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2076](../experiments/EXP-2076-rom2-save-load/) |
| R2-SESSION-234 | Four frozen EN ROM2 town-like documents contain one Player, an empty dead list, worldPresent 0, two sentinels and a 400-byte trailer; no world half is stored. | High / Medium | ✔ promoted (branch candidate) | [EXP-2076](../experiments/EXP-2076-rom2-save-load/) |
| R2-SESSION-235 | Five frozen EN ROM2 mission-like documents hold eight Players and a complete world half; game0006 alone has a dead Unit and two world-effect records; all Sack and extra counts are zero. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2076](../experiments/EXP-2076-rom2-save-load/), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-236 | Nine frozen EN ROM2 Player-1 records each hold one Group Human with matching controlled/owner saved keys; measured Human state includes attributes, skills, experience, HP, mana, positions, equipment and bag. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-2076](../experiments/EXP-2076-rom2-save-load/) |
| R2-SESSION-237 | The Player-1 Human books in frozen EN game0005 and game0006 hold all spell IDs 1..29; 0002/0003/0004/9998/9999 hold24, 27; 0000/0001 have no book. Item spells are separate. | High / Medium / Unknown | ✔ promoted (branch candidate, amended) | [EXP-2076](../experiments/EXP-2076-rom2-save-load/) |
| R2-SESSION-238 | All nine frozen EN ROM2 physical tails tile to EOF as inline REG, one pair, Scenario state and nine empty buffers; incoming current keys distinguish four town-like and five mission-like files. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-2076](../experiments/EXP-2076-rom2-save-load/) |

### R2-SESSION-233

The nine SHA-256 identities are in the experiment's inputs.json. Derived
document.tsv and fields.tsv tile every decoded byte; physical.tsv tiles every
physical byte. Decoded lengths in filename order 0000..0006, 9998, 9999 are
4486, 72178, 4418, 4408, 72188, 72482, 72936, 4408, 72092. All nine compressed streams
consume their declared source and produce their declared word count.

Three documents have one final word-suffix byte after their 400-byte trailer:
0000 at 4485, 0004 at 72187 and 9999 at 72091. Each matches the low byte of
its even decoded length. The selected RU writer R2.0162 rounds an odd archive
length upward and writes one byte from that length variable before encoding.
The EN writer was not read; the cause of the suffix in the EN saves is an
inference from the byte match.

**Confidence.** High for the nine hashed revisions' counts, offsets, hashes
and exact partitions. Medium for reading this partition as a native LOAD:
the embedded Group binding and successful-transfer conditions of
R2-ENGINE-199/200 remain. Byte fit is not original acceptance.

**Unknown.** Full semantic coverage, short-read/exception behavior, arbitrary
classes and original completion. The conservative unassigned.tsv retains
unassigned or partially interpreted intervals, including raw blocks.

**Amended.** R2-SESSION-283 narrows the EN writer clause: EN `L2.00861`
writes the one byte from the rounded length at `L2.03878..L2.03879`, as the
RU writer does; the suffix cause is now read in EN.

### R2-SESSION-234

The four files are game0000, game0002, game0003 and game9998. Their decoded
lengths are 4486, 4418, 4408, 4408. Each has mission 0, incoming current kind 2/ID 1,
one Player, one inline Group and one Human. Player lists end at 4072, 4005, 3995,
3995; dead counts occupy the next four bytes and are zero. The world byte is
zero. Sentinel pairs begin at 4077, 4010, 4000, 4000; 400-byte trailers follow.
Only game0000 has the one-byte word suffix of R2-SESSION-233.

**Confidence.** High for literal order and values in these revisions.
Medium for town-like classification from the stored keys. It is not a
runtime current-pointer or displayed-town observation.

**Unknown.** Most head/Player/raw-trailer meanings and the delivered town
frame. Cold LOAD with current-pointer and first-frame observation would
settle delivery.

### R2-SESSION-235

The files are game0001, 0004, 0005, 0006, 9999. Each stores mission10,
worldPresent1 and incoming current kind 1/ID 10. All eight Players, their inline
Groups and nested objects terminate under the measured programmes. Each world
Building list holds 15 Building objects and one Pointer. The world then has
SpellEffects, terrain, 10374 session bytes, Sacks and the extra Token list.

Only game0006 has a dead-list body: one Unit. Its SpellEffects list contains
SpellTransport and PointEffect, with a nested Effect_DirectDamage. The other
four SpellEffects counts are zero. Sack and extra counts are zero in all five.
document.tsv gives every ordered top-level interval; objects.tsv gives each
class/reference/payload interval. No class-name search resynchronizes a walk.

**Confidence.** High for counts, named classes and exact extents on these
hashed buffers. Medium for native interpretation under conditional Group
binding and complete transfer. Unknown for first-frame and effect continuation.

**Unknown.** Native map registration, session raw meanings, nonempty Sacks or
extra-list instances and live post-load effects. A cold LOAD of game0006 with
identified effect/target state at successive ticks would settle continuation.

**Amended.** R2-ENGINE-659/660 and R2-SESSION-260 narrow the static effect-continuation Unknown: the one top-level transport holds the nested point, and its saved countdown feeds the read tick. Live target delivery, same-tick scheduling and applied damage remain Unknown.

**Amended.** [EXP-2408 Q18](../experiments/EXP-2408-runs-2d/EXP-2408.md#q18). EN, Medium assuming no intervening append. The first effect pass queues the point and does zero damage from it. The earliest hit is pass two, conditional on target eligibility. The saved target key does not establish HP loss then.

### R2-SESSION-236

humans.tsv records 14 Humans: nine for Player ID 1 and one for Player ID 8
in each mission document. Every Player-1 Human self key equals Player+0x38,
and its owner key equals Player self key. Each Player-1 Group has one member.
This is a numeric saved-key witness, not list-order identification alone.

semantic.tsv records each Human's name length/hash and field offsets. Name is
Unit+0x80; attributes +0x84..+0x8a; HP +0x94/+0x96; mana +0x9a/+0x9c;
skills +0xa8+2i and bases +0x116+2i; main skill and five experience DWORDs
are Humanoid+0x23c's raw24; experience sum is +0x130. Position bytes 0/1
and 4/5 in the base raw12 give tile X/Y and fractions (R2-ENGINE-055).
equipment.tsv resolves hand/offhand, twelve equipment slots and ordered bag
references separately. Item IDs and quantities are numeric fields, not names.

Player-1 tile positions are 0/0 in the four town-like files, 11/41 in
0001, 0004, 0005, 9999 and 21/41 in 0006. Fractions are 128/128 throughout.
0000/0001 hold attributes41/34/24/17, HP149/149, mana0/0 and experience7320.
The other seven hold19/15/43/25; their individual HP/mana/experience are in
humans.tsv. Native title binding inherits R2-ENGINE-319's Medium clause.

**Confidence.** High for numeric values, byte extents and saved-key equality.
Medium for semantic joins inherited at Medium and for delivered party/active
client identity. Unknown for complete post-load roster and state overrides.

**Unknown.** Which Human is the active party member, displayed names/items,
all enchantment meanings and first-frame state. Observe owner/member keys,
coordinates and inventory after a cold LOAD and again at the first frame
to settle the delivered state.

### R2-SESSION-237

The book is Unit gate+0x140, not the Weapon reference+0x88. The two full
books have array size 30, 29 nonnull references for slots 1..29 and matching
stored IDs 1..29. R2-ENGINE-019 supplies the published 29-spell domain.
Their payloads after the gate are 327 bytes, at decoded3899 in game0005 and
3851 in game0006; gate offsets are 3898 and 3850.

The five sparse books have size 28, 27 slot references, two nonnull Spell
objects (24 and 27) and 80 payload bytes. Their gate offsets are 3648, 3801,
3850, 3801, 3802 in filename order0002, 0003, 0004, 9998, 9999. The two fighter
books are absent at gate offsets3564/3565. spellbooks.tsv retains every
slot, including nulls, reference form, object/payload offset and entry fields.
All 14 Humans are measured separately; Player 8's book is not Player 1's.

**Confidence.** High for the nine buffers' gate, size, slot/ID population and
equality with the inherited1..29 domain. Medium for ordinary native LOAD
delivery under the conditional archive model. Unknown for final UI/castability.

**Unknown.** The cause of outliers in the book index at +0x18, the cause of the full books,
which file the owner meant and post-load refilling/overrides. Cold LOAD of
0005/0006 followed by book inspection and controlled casts would settle
delivery; no original was run.

**Amended.** EN L2.14603 reads book +0x18 and L2.26486 copies it. Getter L2.04377 cannot generate either positive outlier from these book sizes. The first writer and survival across live resave remain Unknown. [EXP-2404 Q3](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q3).

### R2-SESSION-238

physical-summary.tsv gives exact blob, registry and bank offsets, registry
counts/pool lengths, incoming current and all nine buffer lengths. The four
town-like files are 0000, 0002, 0003, 9998, with current kind 2/ID 1; the other five
have kind 1/ID 10. All current indices are 0. Only 9998 has two availability
records; all other counts are 1. Every pair count is 1 and every client-buffer
length is 0. physical.tsv partitions each input through the ninth buffer to EOF.

**Confidence.** High for exact framing and literal measurements on the
nine hashed revisions. Medium for town-like/mission-like classification.
Unknown for complete native catalog/client restoration. Existing Scenario
load contracts R2-SESSION-031..037 retain their grades; raw16 catalog payload
consumption does not establish verbatim restoration.

**Unknown.** Most registry values, pair meanings, bank/grid/raw16 meanings
and nonempty buffers. Observe the exact consumer of a distinct saved value
before and after original LOAD to assign a restoration meaning.

## Mission-like save REG state and restored IDs

Inline REG of the five EN mission-like owner saves (game0001, game0004,
game0005, game0006, game9999), parsed from the offsets of R2-SESSION-238
with the record grammar of R2-ENGINE-614, and IDs joined with the
committed field table of R2-SESSION-233. Values are listed in that file
order.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-244 | Five EN ROM2 mission-like saves store CurrentState/InBattle 1, View 8/29, Selection [1] and no Group keys, and Fog runs over 6400 cells; the book is open in game0005/0006, Speed is 4 or 8, and only game0006 stores a projectile. | High | ✔ promoted (branch candidate) | [EXP-2078](../experiments/EXP-2078-rom2-mission-load/) |
| R2-SESSION-245 | In each of the five EN ROM2 mission-like saves Selection ID 1 equals base +4 of the Player-1 Group-0 Human and of no other object in the Players and Buildings field table; game0006's projectile target 24598 is base +4 of a Player-3 unit. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2078](../experiments/EXP-2078-rom2-mission-load/) |

### R2-SESSION-244

| Key | game0001 | game0004 | game0005 | game0006 | game9999 |
|---|---|---|---|---|---|
| CurrentState/InBattle | 1 | 1 | 1 | 1 | 1 |
| GameOptions Speed | 4 | 4 | 8 | 8 | 4 |
| SpellBook IsOpen | 0 | 0 | 1 | 1 | 0 |
| SpellBook Pressed | -1 | -1 | -1 | 6 | -1 |
| Projectiles FreeIndex | 0 | 0 | 1 | 17 | 0 |
| Projectiles IDs | [] | [] | [] | [16] | [] |
| Fog runs | 29 | 29 | 29 | 33 | 1 |
| Fog cells in set runs | 154 | 154 | 154 | 301 | 0 |
| Character/Name bytes | 6 | 10 | 10 | 10 | 10 |

Equal in all five: View X 8 and Y 29; Selection [1]; no Group0..9 key;
Inventory IsOpen 0; Wimpy 0, ShowHP 0, FlyingHP 1, Formation 1,
ShowTimeFlow 1; SpellBook Shortcuts []; Fog FirstState 0; Fog run lengths
sum to 6400. The game0006 directory Prj16 holds x 6272, y 10624, z 0,
picture 40, dir 4, phase 1, lastaction 1, action 1, actiondir 4,
actiontarget 24598, actionx 6272, actiony 10624, actionz 0, actionphase 3,
actionsegments 0, actionspell 0. Names are kept as length and SHA-256 only.
The stores hold 28 records, 45 in game0006.

**Confidence.** High: a mechanical parse of the hashed saves with the read
getter grammar; each store ends at the published tail boundary.

### R2-SESSION-245

The only object in the field table of EXP-2076 (fields named `*.base.04`
under the `players.*` members and items and under `buildings.*`) with
base +4 = 1 in each save is `players.0.group.0.members.0.humanoid.unit`
(document offset 2819 in game0001, 2823 in the other four). In game0006
base +4 = 24598 (0x6016) belongs to `players.2.group.3.members.1` (offset
17262). That table has no entries for the dead list, the world-effect
records or Sacks, so other objects there are not excluded.

**Confidence.** High for the joins over that table. Medium that the client
object key of R2-ENGINE-614 equals base +4: the client unit creation message
was not read; the key range agrees with the unit objects of the second
creation loop of R2-ENGINE-615 (word entry +0x3c + 0x6000) and with
R2-ENGINE-618.

**Amended.** R2-ENGINE-951 reads the sender storing unit +4 at packet word +0x12 and the
client unit arm keying its object list on that word: the client object key
equals the server unit's +4 (High for those bodies); that it equals the saved
base +4 after LOAD is Medium (R2-ENGINE-950's LOAD clause). The other clauses and grades stand.

## Slot 773 and the party after the stage-30 talk

Static reads of the owned EN and RU `Scenario.dll` and `allods2.exe`
(listings from the plan of one generation, reproduced byte for byte). Bank
slot N is the DWORD at `D2.00003` + 4N. The "addition producer" and the
"owner" are those of R2-ENGINE-633..637.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-254 | In both ROM2 Scenario.dll roots slot 773 occurs twice: the departure entry stores 0, the mission-ID 40 block 23; other writers are LOAD, NewGame, kind-1 word 262 and SetVar (R2-SESSION-127); scripts outside the 46 maps are Unknown. | High / Medium / Unknown | ● active (branch candidate) | [EXP-2080](../experiments/EXP-2080-rom2-iglez-join/) |
| R2-SESSION-255 | From ROM2 TALK 22/30 to mission 30's first frame the routes read change the party only by the hires the entry loop builds; no route read removes identity 22, added at inn entry. | Medium / Unknown | ● active (amended, branch candidate) | [EXP-2080](../experiments/EXP-2080-rom2-iglez-join/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-254

A raw DWORD scan of every section of each `Scenario.dll` for `D2.00113`
finds two hits per root, at the same addresses:

- `D2.00281`: `mov dword ptr [D2.00113], 0`, at the entry of the
  departure routine `D2.00012`, before its slot 775 test;
- `D2.00250`: `mov dword ptr [D2.00113], 0x17`, after AddMission(0x32)
  and AddMission(0x3c) (`D2.00249..D2.00282`), in the mission-ID 40 arm
  (R2-SESSION-048).

The same scans give hire 2's slots:

- selection 513 (`D2.00283`): no hit;
- availability 533 (`D2.00284`): a compare at `D2.00159` (EnterInn) and
  the TalkTo store of 1 at `D2.00139`;
- town 553 (`D2.00285`): the TalkTo store of 2 at `D2.00140`.

The indexed and bulk writers are those of R2-SESSION-127. Four classes of
them are named here:

- LOAD's 4096-byte raw restore, with whatever value was saved;
- NewGame's 4096-byte clear, which writes 0;
- TalkTo's kind-1 toggle bank[511 + low16], at `D2.00199`, only for low
  word 262, and it writes 0 or 1;
- the client SetVar sites (eight per root). Their known indices are 531 + key,
  776, 781 and the targets of script instants 35 and 36; over the 46 installed
  maps those targets are 772, 780, 779 and 753..756 (R2-SESSION-127,
  R2-SESSION-114), so none is 773.

The TalkTo body is 61 instructions per root. The three DLL windows are equal
in both roots after masking. The client getter (EN `L2.00173`, RU
`L2.03309`) returns GetVar(0x305).

**Confidence.** High for the two literal stores and the scan results in
both roots. Medium that no inn kind-1 word has low word 262: the kind-1
words are the tail hire IDs 1..20 (R2-ENGINE-221). Medium that every
departure passes `D2.00281`: the LeaveLocation export `D2.00009` is unread.

**Unknown.** Scripts outside the 46 installed maps, arbitrary SetVar inputs
and a second load of `Scenario.dll` (R2-SESSION-127, R2-SESSION-114).

**Narrowed by the review.** The headline named two further writers only; it
now names NewGame's clear and the SetVar sites, with the citations that
exclude 773 for the 46 maps, and states the scope of that exclusion.

### R2-SESSION-255

Composed from R2-ENGINE-633, R2-ENGINE-635, R2-ENGINE-219, R2-ENGINE-381,
R2-ENGINE-523, R2-ENGINE-525, R2-ENGINE-530, R2-ENGINE-532 and
R2-SESSION-254. In order:

1. Before the talk, the inn entry adds identity 22 (R2-ENGINE-635).
2. TALK 22/30: AddMission(30), slot 533 = 1, slot 553 = 2. No actor.
3. Each later inn entry passes 22 again; the owner match skips the build.
   The non-controlled inn actors are built into a local list; their key
   bits are cleared, and whether the actor objects are freed is unread.
4. Town departure and the 0x41d leave arm: the producer runs only for a
   nonzero slot 773 (stored 0 or 23 by the literal stores; R2-SESSION-254).
5. Mission entry: when the location record's DWORD +0 is 1, the hire loop
   builds hires whose selection and availability are nonzero (R2-ENGINE-523,
   R2-ENGINE-381). Hire 2 needs selection 513, which TALK 22/30 does not set.
6. Map build: the owner builder reuses the owner for its first row
   (R2-ENGINE-525).
7. Party placement walks owner +0x24 in list order, hero first
   (R2-ENGINE-530). Whether it runs at mission 30's start is Unknown
   (R2-ENGINE-532).

**Confidence.** Medium: the composition rests on R2-ENGINE-635 and
R2-ENGINE-525 at Medium. Unknown for placement and for routes that
are not read.

**Unknown.** Whether identity 22 is the companion the talk presents, and how
hire 2 (step 5) relates to him; the talk text was not read.

**Unknown.** In the original: from a stage-30 town-2 save, enter the inn,
TALK 22/30, leave for mission 30 and record the first frame's party and
positions, with hire 2 and the name shown for the talk.

**Narrowed by the review.** The headline said identity 22 "stays through
town, departure and map build"; no route read removes him, which is not a
retention claim (R2-ENGINE-526 reads one predicate). Step 3 said the inn
actors are "released"; only the key-bit clear is read.

**Amended.** EN mission 30 attempts the hero and identity 22 from (12,14), plus hire 2 if selected and available. Final cells depend on draws and occupancy. [Static case 26](../experiments/EXP-2407-runs-2c/EXP-2407.md#q26) (Medium).

## Stored flight and command state

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-259 | Five EN ROM2 hero blocks have Unit +50=12; their saved command selectors differ. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2083](../experiments/EXP-2083-rom2-flight-restore/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-260 | EN ROM2 game0006 has one top-level transport with countdown 1 and a nested point effect. | High | ✔ promoted (amended, branch candidate) | [EXP-2083](../experiments/EXP-2083-rom2-flight-restore/), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-259

The five hashed mission-like saves yield 150 stored Unit rows through
orders.py, using the committed envelope decoder and field offsets. The
Player-1 Group-0 Human Unit in each save has DWORD +0x50=12. In filename
order 0001,0004,0005,0006,9999, its +0x54 values are 0,13,0,3,0 and
+0x58 values are 0,7,0,7,0. Command-block bytes +8/+9 are 0/0,8/2,0/0,
6/1,0/0; command word +0xb0 is zero in all five.

game0006 command +0xc=347558336, +0x28=267371184 and +0x30=48751728.
They numerically match saved self keys in the inherited field table.
Command +0x5c=1 in game0004/0005/0006 and zero in 0001/9999; the number
1 is not a saved-self key in that table. This bounded join says nothing
about an unrecorded key population or the field being a pointer.

**Confidence.** High for numeric values on these exact buffers under the
published decoder/offset grammar. Their native interpretation inherits
R2-ENGINE-209 and R2-ENGINE-662/663 at their stated grades.

**Unknown.** A superseding order delivered before the first movement test.

**Amended.** EN order 12 produces no first movement through either tested selector path, assuming no intervening order or gate change. [Static case 31](../experiments/EXP-2407-runs-2c/EXP-2407.md#q31) (Medium).

**Evidence.** [EXP-2083](../experiments/EXP-2083-rom2-flight-restore/RESULTS.md), questions 1 through 6 and their named committed listings.

### R2-SESSION-260

The immutable field table at add42086 records game0006 SpellEffects
count=1. Its sole top-level SpellTransport contains PointEffect at +0x48;
that point contains Effect_DirectDamage at +0x4c. Transport +0x4c is null.
Transport word +0x50=1. Both SpellEffect completion bytes +0x40 are zero
and +0x41 bytes are one. Point target saved key +0x48=347558336.
The two SpellEffect-derived records are nested, not two top-level members.

data/effect-values.tsv preserves the scalar values and document offsets
from the hashed inherited table. R2-SESSION-235 supplies class identities
and the five-save population; this claim does not regrade its native
composition. The other four mission-like saves have no world effects.

**Confidence.** High for these stored counts, values and nesting under
the existing complete-buffer walk. It is a derived reuse of that table,
not an independent native acceptance witness.

**Unknown.** A live target, applied HP change and same-tick scheduling.
Cold LOAD game0006 with the effect/list/HP watches in R2-ENGINE-660.

**Evidence.** [EXP-2083](../experiments/EXP-2083-rom2-flight-restore/RESULTS.md), questions 1 through 6 and their named committed listings.

**Amended.** [EXP-2408 Q18](../experiments/EXP-2408-runs-2d/EXP-2408.md#q18). EN, Medium assuming no intervening append. The first effect pass queues the point and does zero damage from it. The earliest hit is pass two, conditional on target eligibility. The saved target key does not establish HP loss then.

## Unnamed mission save payloads

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-265 | ROM2 session init sets result register 901 to 1 and 999 to 0, L2.03284 adds 1 to 999, five EN saves hold 901 = 1 and 999 = 0..141; a check 19 and instant 3 and 8 operand census found no other reader, the six L2.00517 compares not censused. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2085](../experiments/EXP-2085-rom2-save-payloads/) |
| R2-SESSION-266 | A ROM2 terrain raw60 entry holds two plane bytes, a layer count, occupant, building, object, six effect and two footprint pointers, a six-byte cell event at +0x34 and its own cell key at +0x3a. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2085](../experiments/EXP-2085-rom2-save-payloads/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-265

The 4,000-byte session block at `+0xc784` holds 1,000 signed DWORD
registers; register n is block bytes 4n..4n+3, so bytes 3604..3607 are
register 901 (`+0xd598`) and 3996..3999 register 999 (`+0xd720`).

- Session init (EN `L2.03643`, RU `L2.03644`) clears the block and the
  unsaved 4,000 bytes at `+0xd724`, then stores registers 902 and 900 as 0,
  901 as 1 (EN `L2.03645`, RU `L2.03646`) and 999 as 0 (EN `L2.03647`).
- EN `L2.03284` (RU `L2.03648`) adds 1 to register 999 (`L2.03649`,
  `L2.03650`), then calls `L2.03283`, the trigger runner `L2.00517` and
  `L2.03651`. Instant 1 adds 1 to register 902.
- The session serializer transfers the whole block in both directions
  (R2-SESSION-019).
- Check 19 reads and instants 3 and 8 write register `[IR+8]`. In each
  root's 46 maps that operand is a scalar 0 or 70..83 in all 209 check 19,
  48 instant 3 and 197 instant 8 nodes. The census covers these three
  node kinds only.
- The trigger runner `L2.00517` reads registers by a computed index in
  six compare branches (`L2.03652..L2.03653`). The operand census does
  not cover these six compares.
- `L2.03642` stores REG "Variables" values into register `[index]`
  (`L2.03654`); its only caller lies in a body from `L2.03655` that has no
  direct branch or raw-DWORD reference in EN.
- Raw-DWORD scans of displacements `0xd591..0xd723` find nine session
  accesses in each root: the five init stores and the increments of 999 and
  902. EN immediate scans of 0x384..0x386 and 0x3e7 find no index use.

Saved values (game0001, 0004, 0005, 0006, 9999, all mission 10): register
901 is 1 in all five; 999 is 1, 1, 17, 141, 0; 900 and 902 are 0. game0001
and game0004 hold equal values in registers 0..20, 70..83, 900..902 and 999.
game0006 differs from game0004 in registers 9, 10, 11, 13, 14, 17 and 999.

**Confidence.** High for the stores, the increment, the operand census and
the saved values, in both roots for the code. Medium that nothing else reads
901 or 999: the scans find direct displacements and literal indices, not a
computed index, a bulk copy or a REG file loaded by `L2.03655`. The
operand census does not exclude a compiled condition whose operand is 901
or 999 and that the six compares of `L2.00517` read.

**Unknown.** The callers of `L2.03284` and their cadence; any reader of 901
or 999 outside the code read, including the six compares of `L2.00517`.
Load game9999 with a read watch on `+0xd598` and a write watch on `+0xd720`
and record callers and values for five minutes and through mission end.

**Evidence.** [EXP-2085](../experiments/EXP-2085-rom2-save-payloads/RESULTS.md), question 1.

**Amended.** R2-SESSION-313 narrows the Unknown: the only direct E8 call site of `L2.03284` in
EN `.text` is `L2.03285` in the turn routine `L2.00503` (E9, indirect and data references are
not scanned; Medium), and, for check ids present in the map, the six compares of `L2.00517`
read registers named by check slots, below 54 in both 46-map corpora; a trigger naming an
absent id is unread (R2-SESSION-313).

**Amended.** R2-ENGINE-2113 narrows the REG Unknown: the caller body `L2.03655` names the file
`World\Mission\scr_` + its argument up to a `.` + `.reg` (argument provenance unread), and `L2.03642` takes the
register index from the `Variable` array and the value from the `Value` array of section `Variables` (helpers
`L2.09818` and `L2.09832` unread; Medium).

### R2-SESSION-266

The terrain sub-object at terrain `+0x54084` maps a u16 cell key
`(y << 8) + x` to 60 bytes (R2-ENGINE-603):

| Bytes | Field |
|---|---|
| +0x00, +0x01 | plane bytes copied from the cell at create and written back by refresh |
| +0x02 | layer count |
| +0x03 | no access found |
| +0x04, +0x08 | occupant of kind 1..2, occupant of kind 3 |
| +0x0c | building |
| +0x10 | object |
| +0x14..+0x2b | six effect-layer pointers |
| +0x2c, +0x30 | footprint occupants, kind other than 3 and kind 3 |
| +0x34..+0x39 | cell event: +0x34 kind; +0x35..+0x39 arguments passed to `L2.03574` / `L2.03575`; for kind 0x17, +0x38 and +0x39 are read as a destination cell |
| +0x3a | the entry's own cell key, u16 |

Saved values: 125 entries in game0001, 0004, 0005 and 9999, 126 in game0006.
In every entry +0x3a equals the key and the key is in the saved cell list.
Bytes +0x02, +0x03, +0x34..+0x39 and DWORDs +0x10..+0x28 are zero in every
entry. Every nonzero DWORD at +0x04, +0x08, +0x0c, +0x2c and +0x30 equals a
saved self key of the same save.

**Confidence.** High for the offsets and widths the read routines use and
for the saved values. Medium for the field names, which come from the uses
R2-ENGINE-673 lists.

**Unknown.** Event kinds other than 0x17; no save holds an event. Load
game0001 with a write watch on terrain `+0x54060..+0x54065` and record each
writer and the six bytes until mission end.

**Amended.** EN a live teleport event and ground effect occupy separate saved fields. LOAD keeps the six event bytes and resolves live effect keys. [Static case 23](../experiments/EXP-2407-runs-2c/EXP-2407.md#q23) (Medium).

**Evidence.** [EXP-2085](../experiments/EXP-2085-rom2-save-payloads/RESULTS.md), question 2.

**Amended.** R2-SESSION-311 narrows the +0x03 row: in the bodies read, create zeroes +0x03 and
only the raw copies move it; it is zero in all 2,432 entries of nine mission files. It narrows
the event Unknown to the nine files: no entry holds an event.

## Saved unit Effect marks

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-273 | Seven unit Effects in EN ROM2 game0004..0006 store base +0xe = 2*(+0xc)+8 (Shield 62, Haste 50), +0x3d 0x1 and duration +0x42; their units store base +0x18 = 2 and Player 0 stores +0x30 = 2. | High / Medium | ✔ promoted (branch candidate) | [EXP-2088](../experiments/EXP-2088-rom2-held-marks/) |
| R2-SESSION-274 | After a ROM2 LOAD a held mark returns, of the writers read, only through a new 0x88: +0x130 is no REG key, and with the saved +0x18 and +0x30 the notify gate is closed for player 0 unless LOAD clears it. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2088](../experiments/EXP-2088-rom2-held-marks/) |

### R2-SESSION-273

From the committed EXP-2076 field table of the frozen EN owner saves
(record of R2-SESSION-165; `u16 +0x40` and `+0x42` are the two halves of
its u32 +0x40):

| Save | Unit | +0xc | base +0xe | +0x3c | +0x3d | +0x40 | +0x42 | unit base +0x18 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| game0004 | player 0 hero | 27 | 62 | 16 | 0x1 | 5 | 563 | 2 |
| game0004 | player 7 unit | 27 | 62 | 16 | 0x1 | 14 | 6042 | 2 |
| game0005 | player 0 hero | 27 | 62 | 16 | 0x1 | 5 | 302 | 2 |
| game0005 | player 0 hero | 21 | 50 | 17 | 0x1 | 2 | 196 | 2 |
| game0005 | player 7 unit | 27 | 62 | 16 | 0x1 | 14 | 5781 | 2 |
| game0006 | player 0 hero | 27 | 62 | 16 | 0x1 | 5 | 50 | 2 |
| game0006 | player 7 unit | 27 | 62 | 16 | 0x1 | 14 | 3801 | 2 |

Base +0x18 of each Effect is 0. In the three saves Player 0 +0x30 is 2 and
Players 1..7 +0x30 are 0. game0001 holds Item Effects only; no save holds a
protection or Bless.

**Confidence.** High for the values, which reproduce from the committed
table. Medium for the meanings: base +0xe as the mark identifier rests on
the 0x88 sender copying Effect +0xe (R2-ENGINE-695) and on the values
equalling 2*row+8 (R2-ENGINE-445); +0x42 as duration on the expiry routine
of R2-ENGINE-695; unit base +0x18 and Player +0x30 as the notify gate
operands on equal offsets and widths only. The meaning of u16 +0x40 (5 for
the hero's Shield, 14 for player 7's, 2 for Haste) was not read.

**Evidence.** [EXP-2088](../experiments/EXP-2088-rom2-held-marks/RESULTS.md), question 5.

### R2-SESSION-274

The client marks +0x130 and overlay +0x11c are not REG keys of the EN
restore (R2-ENGINE-614); the cast object of the six IDs has lifetime 0
(R2-ENGINE-691) and so is never a REG projectile for long. Of the writers read, a
held mark returns only through a new 0x88 (R2-ENGINE-695); the effect update
arm `L2.03740` also appends marks (R2-ENGINE-691), but only for a live effect
object, and none is restored. The other 33 `add ecx, 0x130` sites of the census
(`en-scan-addecx130.txt`) were not classified. The notify resend loop sends 0x88
for every unit Effect with +0xc nonzero only when (unit +0x18 AND receiver
+0x30) is 0 or flag 0x800000 is set. With the saved 2 and 2 (R2-SESSION-273)
that test fails for player 0.

**Confidence.** High for the gate arithmetic and the absent REG keys.
Medium that the saved fields are the gate operands (R2-SESSION-273). Unknown
whether LOAD clears unit +0x18, passes 0x800000 or sends 0x88 by another
path: the LOAD callers of the notify routine were not read.

**Unknown.** Whether a held Shield shows after LOAD and at which phase. A
cold LOAD of game0004 (hero Shield, duration 563) with the first frame and
the next 100 ticks over the hero recorded would settle it.

**Amended.** R2-ENGINE-701 narrows the 33 unclassified sites: of the 38
`add e?x, 0x130` decodes of the EN 0x130 DWORD scan, 34 were classified and
only the 0x88 arm and the effect update arms `L2.03772` (IDs 56 and 60, one update of a
lifetime-1 cast object, R2-ENGINE-700) and `L2.03740` add or overwrite a
mark. The opcode 0x6c arm calls `L2.03773` on the list, whose callee
`L2.03784` is unread; the rest of the 34 build, free, look up or read the
list. Four sites lie in functions of an unread class, and 104
`[reg + 0x130]` and 17 indexed `lea` hits of the same scan were not
classified.

**Evidence.** [EXP-2088](../experiments/EXP-2088-rom2-held-marks/RESULTS.md), question 5.

**Amended.** R2-ENGINE-5347: the base reader stores 0 in unit +0x18, so the gate is open after LOAD and held marks return at a new phase.

## Town SAVE writer

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-283 | A ROM2 SAVE with application mode word 2 runs driver L2.00860: server save L2.00861 writes and closes header, encoded document and blobEnd; the driver reopens it and appends label, REG, pairs, Scenario and nine cells. | High / Medium | ● active (amended, branch candidate) | [EXP-2093](../experiments/EXP-2093-rom2-town-save-writer/) |
| R2-SESSION-284 | The ROM2 document writer takes its head from server +4, +0, +0x90, eleven u32 at +0x174..+0x1a0, +0xd4 and +0xd8; worldPresent and both 0xBADFACE1 are literals; the trailer is 400 bytes of [server+0x170]. | High / Medium | ● active (amended, branch candidate) | [EXP-2093](../experiments/EXP-2093-rom2-town-save-writer/) |
| R2-SESSION-285 | A ROM2 town SAVE's REG keys come from app, client and global fields the driver names; InBattle is app +0x404 bit 0, Projectiles and Fog are written only when it is set, Shortcuts is always empty. | High / Medium | ● active (branch candidate) | [EXP-2093](../experiments/EXP-2093-rom2-town-save-writer/) |
| R2-SESSION-286 | Every byte of the four EN ROM2 town files, as decoded document and as whole physical file, falls in one of 28 writer-source groups; none is unattributed; all four store CurrentState/InBattle 0. | High / Medium | ● active (branch candidate) | [EXP-2093](../experiments/EXP-2093-rom2-town-save-writer/) |
| R2-SESSION-287 | EN ROM2 game0003 and game9998 hold equal documents and equal REG values; their REG record names differ after the NUL in 21 of 22 records, so those bytes are not stable between two saves. | High / Medium | ● active (amended, branch candidate) | [EXP-2093](../experiments/EXP-2093-rom2-town-save-writer/), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-283

Message 0x442 and the save page's 0x445 close reach the save driver EN
`L2.00860` / RU `R2.0166` (R2-ENGINE-271, R2-ENGINE-440). With app `+0x5d8`
equal to 2 it runs, in order:

1. Server save `L2.00861` / `R2.0162` on `[L2.00805]`. It logs `Saving to:`,
   walks the map `[L2.00292]` and calls `L2.03880` on list elements whose
   `L2.02798` returns 0 (callees unread), and opens the file with flags 0x1011.
   An open failure returns 1 and writes nothing.
2. It runs the document serializer `L2.00243` / `R2.0120` into a memory
   archive, rounds an odd length up by writing one byte from the rounded
   length, and encodes `length/2` words through `L2.03881`.
3. It writes `0x26677342`, a zero DWORD, `0x0BAD0002`, the encoded length and
   the encoded bytes, writes the multiplayer label only when server `+0x74` is
   set, seeks to offset 4, writes the end position there and closes the file.
4. The driver stores `timeGetTime` to app `+0x424`, reopens the file with
   flags 2, seeks to its end and writes 256 bytes from app `+0x148`.
5. It writes the REG store (`L2.03882`), the pairs (`L2.00382`, app `+0x598`),
   `ScenarioSave` (`[L2.00392]`, `L2.00395`) and the nine cells (`L2.00387`,
   app `+0x4dc + 12i`), then closes the file.

This closes the EN writer that R2-SESSION-233 left unread: the odd-length byte
is written by `L2.03878..L2.03879`.

**Confidence.** High for the order, flags and literals in the complete EN
driver and server-save CFGs; the RU bodies are equal after masking every
operand of 0x1000 and above, and the literals `0x26677342`, `0x0BAD0002` and
`0x1011` stand at the same instruction positions in both listings
(R2-ENGINE-724). Medium for the effects of unread callees: `L2.03880`,
`L2.02798`, the archive, the encoder and the REG writer, and the file-class
calls named by call shape (`L2.03883` open, `L2.03884` seek, `L2.03885`
write, `L2.03886` position, `L2.03887` the memory-file write of the pad
byte). The stored files agree with those calls: blobEnd equals 16 plus the
wordBlob length in all four files (`physical-summary.tsv` of EXP-2076,
`attribution.tsv` P04) and game0000's pad byte matches the rounded length
(`suffix_matches_rounded_length`).

**Unknown.** What `L2.03880` does to the map lists. A SAVE with a trace of
`L2.03880` calls, taken in a town with a nonempty list, would settle it.

**Amended.** R2-SESSION-690 reads the file-class bodies this card names by call shape (open `L2.03883`, write
`L2.03885`, seek `L2.03884`, position `L2.03886`, close `L2.13386`): flags 0x1011 open with CREATE_ALWAYS and flags 2
with OPEN_EXISTING; none of those routines has a caller in the driver or the server save listings; the other callees of the two routes are unread.

**Evidence.** [EXP-2093](../experiments/EXP-2093-rom2-town-save-writer/RESULTS.md), question 1.

### R2-SESSION-284

The store branch of EN `L2.00243` / RU `R2.0120` writes, in order: u32
server `+4`, u32 server `+0`, CString server `+0x90`, u32 server `+0x174`,
`+0x17c`, `+0x180`, `+0x184`, `+0x188`, `+0x18c`, `+0x190`, `+0x194`,
`+0x1a0`, `+0x19c`, `+0x198`, mission `+0xd4` and difficulty `+0xd8`. The
Player map writer `L2.03888` writes `[L2.00292] +0x20`, calls `L2.03198(0,0)`
on server `+0xdc` and the list writer `L2.03889` (both unread). The dead list
is written by virtual slot 0 of the object at `[[server+0x7c]+0xc]`, called
with the archive at `L2.03890..L2.03891`; the target is unread. worldPresent is the literal u8 1 when
server `+0x94` is nonzero, followed by the world half, else u8 0. Both
sentinels are immediate pushes of `0xBADFACE1`. The trailer writer
`L2.03892` / `R2.0168` writes 400 bytes from offset 0 of `[server+0x170]`.
Player, Group, Unit and Item fields keep the inherited programmes
(R2-SESSION-020, R2-ENGINE-209, R2-ENGINE-210, R2-ENGINE-324).

**Confidence.** High for the sources in the read bodies. Medium for the
Player count and list, written by unread `L2.03889`; Medium for the dead list
(the 4-byte count in these files), whose writer is the unread virtual target,
and for any bytes `L2.03198(0,0)` writes. Field meanings of the head members
and the trailer object are Unknown; names are not assigned.

**Unknown.** Which game state moves the head members and `[server+0x170]`.
Two town SAVEs of one game, the second taken after one input changed (a
mission finished, the difficulty changed, another town entered), with the
decoded heads and the 400 trailer bytes compared field by field, would show
which members follow that input.

**Evidence.** [EXP-2093](../experiments/EXP-2093-rom2-town-save-writer/RESULTS.md), question 2.

**Amended.** R2-ENGINE-3090 reads the EN LOAD arm of the head: `+0xd4` is read back raw, `+0xd8` only when it is 1 to 3; otherwise the server keeps its constructor value 2 (when LOAD built a new server; Medium).

**Amended.** The EN server constructor zeros all eleven saved header dwords and the 400-byte trailer. Later draw-dependent writes remain Unknown. [EXP-2404 Q16](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q16).

### R2-SESSION-285

EN `L2.00860` sets these REG keys before writing the store:
`CurrentState/InBattle` = app `+0x404 & 1`; `Character/Name` = the string at
app `+0x460`; `GameOptions` Wimpy, ShowHP, FlyingHP and Formation = client
`+0xab4`, `+0xab8`, `+0xabc`, `+0xab0` (client = app `+0xd0`), Speed = app
`+0x41c`, ShowTimeFlow = `[L2.03133]`; `View/X`, `View/Y` = client `+0x5c`,
`+0x60`; `SpellBook/IsOpen` = `L2.03135(client)`, `Pressed` = `[app+0xec]
+0x60`; `Objects/Selection` and `Objects/Group%d` from client `+0x9d0`
entries through `L2.02988`, `L2.03893(i)` and `L2.03894`; and
`Inventory/IsOpen` = `L2.03138(client)`. `SpellBook/Shortcuts` is an array
constructed at `L2.03895` and passed at `L2.03896` with no element added. The
`Projectiles` and `Fog` keys are written only when app `+0x404 & 1` is
nonzero (tests `L2.03897`, `L2.03898`). The label is app `+0x148`.

**Confidence.** High for the keys, their order and their sources in the
complete driver CFG. Medium for the values of the unread getters and for the
record layout, which the unread `L2.03882` writes.

**Unknown.** Which writers set app `+0x404` bit 0 on entering a town. A run
that watches app `+0x404` from the end of a mission to a SAVE in the town, and
a SAVE in a town entered from the main menu, with `CurrentState/InBattle` read
from each file, would show when the bit is set and cleared.

**Evidence.** [EXP-2093](../experiments/EXP-2093-rom2-town-save-writer/RESULTS.md), question 2.

### R2-SESSION-286

`coverage.py` assigns every row of the EXP-2076 document and physical
partitions of game0000, game0002, game0003 and game9998 to the first matching
one of 28 groups of R2-SESSION-283..285 and the inherited programmes; all 28
groups carry bytes. The two partitions are two views of one file: the document
(decoded) lengths are 4486, 4418, 4408, 4408 and the physical (whole file,
from offset 0) lengths are 6348, 6274, 6256, 6280, whose encoded word blob is
the document in its stored form. Every byte of both views lies in a group;
none is unattributed. The REG parse gives 22 records per town file and
`CurrentState/InBattle` 0 in all four. This narrows R2-ENGINE-601's Unknown:
the load entry `L2.00826` calls `L2.01829` first, and zero posts 0x421, so the
town preparation is not reached. When `L2.01829` is nonzero, `L2.01830` reads
InBattle through the unread getter `R2.0113` with default 1; if the getter
returns the stored 0, the entry reaches `L2.02974` (Medium). The result of
`L2.01829` is Unknown.

**Confidence.** High that each byte lies in a group, on these hashed files.
Medium for the groups whose writer is an inherited programme or an unread
helper or virtual target (archive tags, saved addresses, counts, raw members,
the dead-list count, REG, pairs, Scenario, cells). A group is a writer source,
not a field meaning.

**Unknown.** Meanings of the head members, the raw blocks and the trailer.
Town SAVEs of one game before and after one changed input (a mission finished,
the difficulty changed), decoded and compared field by field, would show which
of those fields follow that input; fields that never change stay Unknown. The
result of `L2.01829` for a town file: loading one in the original with a
breakpoint or trace on `L2.01829`, and watching for message 0x421, would
settle it.

**Evidence.** [EXP-2093](../experiments/EXP-2093-rom2-town-save-writer/RESULTS.md), question 3.

**Amended.** R2-ENGINE-1402 reads the getter `R2.0113`: a miss returns the default, a hit returns the stored value.

### R2-SESSION-287

game0003 and game9998 decode to documents equal in every field at every
offset, saved addresses included, and their REG values are equal key for key.
Their tails differ in the label, the bank and the availability list. In 21 of
their 22 REG records the 16-byte name field differs only after the NUL, with
nonzero bytes there. Label bytes after the NUL are zero in all four town
files.

**Confidence.** High for the measured differences. Medium that the bytes
after a REG name NUL are uncleared memory: the name copy is inside unread REG
helpers.

**Unknown.** Whether saved addresses stay equal across a reload. Two town
SAVEs in one session with no input between them, and a third after reloading
one, compared field by field, would settle it.

**Evidence.** [EXP-2093](../experiments/EXP-2093-rom2-town-save-writer/RESULTS.md), question 4.

**Amended.** [EXP-2408 Q24](../experiments/EXP-2408-runs-2d/EXP-2408.md#q24). EN, High for the compared pairs. No saved address differs within either equal document pair. Medium for unchanged live addresses on immediate saves. After LOAD self and owner keys follow the new allocations. The exact changed fields are Unknown without that allocator trace.

## Route to the Druids' town and the party in a town file

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-293 | From Kaarg at stage 30 the ROM2 campaign reaches town 3 through Leave30, Leave40 and Leave50; Leave50 alone among departure cases adds town 3, and arrival stage is 60, 70 or 80 by whether 60 and 80 precede 50 (Medium). | Medium | ✔ promoted (amended, branch candidate) | [EXP-2094](../experiments/EXP-2094-rom2-druids-state/), [EXP-2096](../experiments/EXP-2096-rom2-member-23/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-294 | On arrival at stage 60 the ROM2 Druids' inn offers talks 70/680 and 71/681 and hire 3 (534 = 1, 554 = 3); missions 70 and 71 follow, and mission entry builds hire 3 from key 10030 with +0x14c = 3 (Medium). | Medium | ✔ promoted (branch candidate) | [EXP-2094](../experiments/EXP-2094-rom2-druids-state/) |
| R2-SESSION-295 | The EN owner's Kaarg town file game9998 (abort-and-return save, owner's account) holds the hero (21, class 35) and identity 22 (class 33) in two Player 0 Groups and no hire Human while 512 = 1 and 532 = 1 stay; hire 1 is in mission files. | High | ✔ promoted (branch candidate) | [EXP-2094](../experiments/EXP-2094-rom2-druids-state/) |
| R2-SESSION-296 | A ROM2 companion is kept in a town file as a Human in a Player Group (identity in +0x14c, class in +0xe); the one abort-and-return town file read stores no hire Human while 512+i, 532+i, 552+i stay (Medium). | High / Medium | ✔ promoted (branch candidate) | [EXP-2094](../experiments/EXP-2094-rom2-druids-state/) |

### R2-SESSION-293

Composed from R2-SESSION-047, R2-SESSION-048, R2-ENGINE-146, R2-ENGINE-148,
R2-ENGINE-424 and R2-ENGINE-633:

| Step | Stage | Stores | List |
|---|---|---|---|
| Kaarg inn, stage 30 | 30 | TALK 22/30: 533 = 1, 553 = 2; identity 22 built | 30, 31 |
| Leave30 | 30 to 40 | 926 = 1 | |
| Kaarg inn, stage 40 | 40 | | 40..43 |
| Leave40 | 40 to 50 | 773 = 23, 936 = 1 | 50, 60 |
| Kaarg inn, stage 50 | 50 | | 51 (533 nonzero), 53 |
| Leave60 (optional, before 50) | +10 | 537 = 1, 557 = 2, 774 = 1, 956 = 1 | 80 |
| Leave80 (optional, before 50) | +10 | 778 = 1, 976 = 1 | |
| Leave50 | +10 | 771 = 1, 534 = 1, 554 = 3, 946 = 1 | town 3; 52 when 780 is nonzero |

777 = 1 and 770 = 1 belong to Leave70 with 535 and 555 (R2-SESSION-048),
so Leave80 does not set 770, the gate of talk 78/675.

Each ordinary departure first zeroes 773 and 512+i, normalises 532+i,
removes current and stores 896+ID = 1; IDs not divisible by 10 (31, 32,
41..43, 51, 53) keep the stage. Among departure cases only Leave50 adds town
3; the slot-775 restoration also appends it, and 775 has no writer in the
read population except clears and LOAD (R2-ENGINE-419, R2-ENGINE-425).

**Confidence.** Medium: a composition; which order the global map lets the
player choose is not read.

**Unknown.** The origin of identity 23: Leave40 requests it with 773 = 23,
and the stage-50 Kaarg inn's NPC 23 option also reaches the producer
(R2-ENGINE-633); which of them builds it, and its class, are not read. A
save of the original after Leave40 and another after the stage-50 inn
settle both.

**Amended.** R2-SESSION-301 narrows the Unknown on the origin of identity
23: leaving mission 40 through the leave arm requests and builds her, which
reads as the first join (Medium; R2-ENGINE-744); a transfer of the map-40
`Mage_Hero` by an unselected script opcode is not excluded. An inn entry at
stage 50 builds her only when the owner list lacks identity 23
(R2-ENGINE-746). Her class, 0x24 or 0x22, stays Medium (R2-ENGINE-745).

**Amended.** EN campaign allows 60 before 50. Ordinary first town 3 arrival after 50 stores stage 60, 70 or 80 depending on prior departures. [Static case 29](../experiments/EXP-2407-runs-2c/EXP-2407.md#q29) (Medium).

**Evidence.** [EXP-2094](../experiments/EXP-2094-rom2-druids-state/RESULTS.md), question 1;
[EXP-2096](../experiments/EXP-2096-rom2-member-23/RESULTS.md), questions 1 and 2.

### R2-SESSION-294

Composed from R2-ENGINE-217, R2-ENGINE-221, R2-ENGINE-225, R2-ENGINE-229,
R2-ENGINE-493, R2-ENGINE-523, R2-ENGINE-524, R2-ENGINE-525 and
R2-SESSION-293:

- Talks with current ID 3: 70/680 and 71/681 (771 nonzero; 966, 967 zero);
  79/5 when stage is above 60 and 774 = 1; 78/675 when stage is above 60 and
  770 = 1; 83/677 at stage 80 with 536 nonzero and 979 zero.
- Hires: hire i+1 when 552+i = 3 and 532+i is 1 or 2. After Leave50 that is
  hire 3 (Druid, Units). TALK 79/5 stores 536 = 1, 556 = 3 (hire 5); Leave70
  stores 535 = 1, 555 = 3 (hire 4).
- Missions: TALK 70 and 71 add 70 and 71; 83 at stage 80; 52 when 780 was
  set; 60 and 80 while unplayed.
- Mission entry (current type 1): hire i+1 enters when 512+i and 532+i are
  nonzero; for hire 3 the creator looks up 10030 and the stage row 10034 at
  stage 60 (10035 at 70) (R2-ENGINE-524) and writes +0x14c = 3
  (R2-ENGINE-525).

**Confidence.** Medium: a composition of claims graded High and Medium; the
template join is Medium (R2-ENGINE-524).

**Evidence.** [EXP-2094](../experiments/EXP-2094-rom2-druids-state/RESULTS.md), question 4.

### R2-SESSION-295

Population: the seven EN files of the owner's second copy of 2026-10-30,
each matched to its `MANIFEST.sha256` value before parse; decoded with the
EXP-2023 envelope parser and the EXP-2076 measurement. Player 0's Humans
(+0x14c low word, class +0xe, +0xc):

| File | Current | Members |
|---|---|---|
| `game0008`, `game0011` | town 1, town 2 | 21, 35, 28 |
| `game0009`, `game0010` | mission 20 | 21, 35, 28 |
| `game0012` | mission 30 | 22, 33, 30; 21, 35, 28; 1, 15, 264 |
| `game9998` | town 2 | 21, 35, 28; 22, 33, 30 |
| `game9999` | mission 30 | 21, 35, 28; 22, 33, 30; 1, 15, 264 |

Each Human is the only member of its Group; every owner key equals the
Player's saved key; only identity 21 equals Player +0x38; the packed high
bits are 0. Bank: `game0011` 532 = 1, 552 = 2, 768 = 30, 769 = 1, 776 = 1,
906 = 916 = 1; `game0012`, `game9998`, `game9999` add 512 = 1, 533 = 1,
553 = 2 and records 30 and 31. Slot 754 is nonzero in the mission files
`game0009`, `game0010`, `game0012` and zero in the mission-30 file
`game9999` and in every town file. Slot numbers index the DWORDs of the
4096-byte bank (R2-SESSION-158).

`game9998` is the only town file with 512 = 1. By the owner's account it was
written by the automatic save of the abort-and-return from mission 30; no
town file written after a victory is in the population. The save folder's
README calls the second Human of `game9998` the hired mercenary; the stored
values (identity 22, class 33, +0xc 30) differ from the mission files' hire
actor (+0x14c 1, class 15, +0xc 264).

**Confidence.** High for these values in these files. That `game9998` was
written by the abort-and-return save is the owner's account; the file's
own label was not read here.

**Evidence.** [EXP-2094](../experiments/EXP-2094-rom2-druids-state/RESULTS.md), question 5.

### R2-SESSION-296

Composed from R2-SESSION-295, R2-ENGINE-682, R2-ENGINE-731, R2-ENGINE-732,
R2-ENGINE-523, R2-ENGINE-524, R2-ENGINE-525 and R2-ENGINE-526:

- Store: the group list (the Player's, Medium in R2-ENGINE-732) writes each
  Group and its Human; the Unit
  body carries +0x14c in the low word of a packed u32 and the class in base
  +0xe. The Kaarg town file holds identity 22 that way.
- LOAD: the group list rebuilds each Group; Unit LOAD restores +0x14c and
  +0xe; the client copy puts +0x14c into +0x1dc, the field the talk lookup
  reads.
- Hire: in the one town file read, written by the abort-and-return save
  (R2-SESSION-295), no hire Human is stored while selection 512+i,
  availability 532+i and town 552+i stay in the bank; the creator builds the
  hire at the next mission entry with +0x14c = hire ID (R2-ENGINE-525), and
  LOAD does not run the creator. The absence may come from the departure
  transition, which detaches actors outside class 33..63 (R2-ENGINE-526),
  rather than from the record format.

**Confidence.** High for the stored values (R2-SESSION-295). Medium for the
rule: one town file holds a companion; the hire's absence is observed in
one abort-and-return file, not after a victory; the Group body `L2.04045`
and the owner +0x24 rebuild are unread.

**Unknown.** Whether LOAD appends a stored companion to owner +0x24. A read
of `L2.04045` and its member load, or a run of the original that loads
`game9998` and checks the literal identity 10002, settles it.

**Unknown.** Whether a town file written after a victory keeps a hire
Human. A save of the original in the town after a mission won with a hire
settles it.

**Evidence.** [EXP-2094](../experiments/EXP-2094-rom2-druids-state/RESULTS.md), question 5.

## Flag-0x10 map records and stored definition words

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-297 | In the 46 maps of each ROM2 root, 605 type-6 records with d0c bit 0x10 name 77 Humans rows 31..257; the top, 253..257, are Knight rows of 73.alm (256 also 86.alm); one hero record, Mage_Hero in 40.alm; EN = RU. | High / Medium | ● active (amended, branch candidate) | [EXP-2095](../experiments/EXP-2095-rom2-human-row/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-298 | In the 22 ROM2 owner saves, all 216 Humans store +0xc in 1..289 and +0x14c equal to that row's serverID word; 187 store the row typeID in +0xe, 29 hero types 33 or 35; the highest +0xc is 274. | High / Medium | ✔ promoted (branch candidate) | [EXP-2095](../experiments/EXP-2095-rom2-human-row/) |

### R2-SESSION-297

Population: every type-6 record of the 46 `.alm` members of `scenario.res` in
the EN and RU roots. The rule is the person arm of R2-ENGINE-742 and the
template load of R2-ENGINE-739, applied with the file field `d0c` as record
+0x48 and `d14` as record +0x10 (R2-ASSET-172). The player-resolve and
session tests that precede the person arm (R2-ENGINE-742) were not applied,
so the counts are of records that select the person arm if both tests pass,
not of Humans a map places.

- 605 records carry `d0c` bit 0x10, in 37 maps; each resolves to a Humans
  row; they name 77 distinct rows from 31 to 257, 76 of them at or above 128 and 2 at or above
  256. The template index equals the lookup index for all 605.
- Top rows:

  | Row | Name | serverID | typeID | Records |
  |---:|---|---:|---:|---|
  | 253 | 2F_Knight3_73 | 2144 | 4 | 19 in 73.alm |
  | 254 | 2A_Knight3_73 | 2145 | 15 | 7 in 73.alm |
  | 255 | 2H_Knight3_73 | 2146 | 21 | 4 in 73.alm |
  | 256 | 2M_Knight3_73 | 2147 | 24 | 9 in 73.alm, 1 in 86.alm (record 8) |
  | 257 | 2F_KnightLeader3_73 | 2148 | 5 | 3 in 73.alm (records 25, 41, 66) |

- Each top row has typeID below 0x21, so by R2-ENGINE-739 and R2-ENGINE-740
  a Human built from it would be stored as +0xc = row and +0xe = typeID and
  would load row +0xc (a SAVE in mission 73 or 86 settles it); rows 256 and
  257 need the full u16.
- The one hero-flag record is `Mage_Hero` (row 31, 40.alm record 36); the
  rule gives +0xe 0x24, so LOAD takes row 5.
- Rows 258..289 (`*_Knight2_51` and the hire rows) are named by no flag-0x10
  record.
- `w08` equals the row typeID in 510 of 605 records (509 against the census
  +0xe, which differs for `Mage_Hero`); the 95 others are the 86 records of
  82.alm (`w08` 4) and 9 in 20.alm, 30.alm and 100.alm. The person arm passes
  the constructor only the row name, the hero flag and 0.
- EN = RU field for field. Maps 42, 52, 74 and 110 differ in bytes and
  version; in 110.alm the flag-0x10 records sit at 132..143 and 258 (EN)
  and 154..165 and 280 (RU).

**Confidence.** High for the record and row values: the committed tables
reproduce byte for byte. Medium for the record selection and the
record-to-row join: `d0c` as record +0x48 and `d14` as +0x10 are the
R2-ASSET-172 link, and the map loader that fills them is not read. Medium for
the stored words of the top rows, a prediction from R2-ENGINE-739 and
R2-ENGINE-740. Medium for the `Mage_Hero` value 0x24 (R2-ENGINE-739); its
LOAD row 5 holds for every hero value.

**Unknown.** How many of the 605 records the original places; a run that
loads each map and counts its Humans settles it.

**Amended.** EN and RU Knight rows 253..257 store identities 2144..2148 respectively if placed and saved unchanged. Mission 86 uses only 256 of these five. [Static case 39](../experiments/EXP-2407-runs-2c/EXP-2407.md#q39) (Medium).

**Evidence.** [EXP-2095](../experiments/EXP-2095-rom2-human-row/RESULTS.md), question 4.

### R2-SESSION-298

Population: the 22 owner saves of the three copy sets (9, 7 and 6 files),
each verified against its manifest hash; 216 Humans.

- +0xc is at Human payload byte 16 and +0xe at byte 18 in all 216.
- +0xc lies in 1..289 in all 216; the low word of +0x14c equals the row's
  serverID word ((ID / 10) % 1000 above 10000) in all 216.
- 187 Humans store +0xe below 0x21, equal to row +0xc's typeID. 29 store a
  hero type: `Start_MF` (row 26) 33, `Start_MM` (row 28) 35 and
  `Fighter_Hero` (row 30) 33; for them LOAD takes row 5.
- Six hires store rows 264 (`2MercenaryXBowman30`) and 274
  (`2MercenaryKnight30`) in sets B (`game0012`, `game9999`) and C
  (`game0017`, `game9999`): stored +0xc above 255 occurs in original saves.
- 181 Humans store a row that a flag-0x10 record of the map `<mission>.alm`
  names. The saves are
  from missions 0, 10, 20, 30 and 31; none is from mission 73 or 86.

**Confidence.** High for the stored values and checks: reproduced byte for
byte. Medium for the mission-to-map join: `<mission>.alm` is a matching
number.

**Unknown.** Which map a saved mission number loads; a save taken with the
loaded map recorded settles it.

**Evidence.** [EXP-2095](../experiments/EXP-2095-rom2-human-row/RESULTS.md), question 5.

## Party identity 23 on the route and in files

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-301 | On the ROM2 route the first join read for identity 23 is at the exit from mission 40 (stage 40 to 50); an inn entry at stage 50 re-adds her when absent; no producer read re-adds her after stage 50 (Medium). | Medium | ✔ promoted (amended, branch candidate) | [EXP-2096](../experiments/EXP-2096-rom2-member-23/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-302 | None of the 22 files of three copied ROM2 save directories (768 = 10, 20, 30) holds 773 nonzero or a Player 0 Human with identity 23; by the code read a stage-50 file is expected to keep her as a companion and 773 = 23 at 0xC14 (Medium). | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2096](../experiments/EXP-2096-rom2-member-23/) |

### R2-SESSION-301

Composed from R2-SESSION-293, R2-ENGINE-744, R2-ENGINE-745 and R2-ENGINE-746:

1. Stage 40: missions 40..43 are offered. No producer request for identity 23 is read before
   Leave40. The map-40 `Mage_Hero` (player 3) already carries +0x14c 23 through the Humans load
   (R2-ASSET-190); a transfer of that unit to the party by an unselected script opcode is not
   excluded, and it would make the Leave40 build a no-op by the dedup.
2. Leaving mission 40 through the 0x41d arm: 773 = 23, the stage moves to 50, and the producer
   builds her unless the owner list holds identity 23.
3. Stage 50: an inn entry passes `0x00310017` when app +0x5d8 is 2 (Medium, R2-ENGINE-633); the
   producer builds her only when the owner list lacks identity 23. The stage-50 body has no
   current-record gate (R2-ENGINE-224); which towns are reachable at stage 50 is the route
   (R2-SESSION-293, Medium).
4. 773 stays 23 through the town and the next mission entry unless another writer changes it
   (R2-SESSION-302); the next ordinary departure zeroes it, and no departure case after 40 stores
   23.
5. Once the stage passes 50 (Leave50, or Leave60 played first; R2-SESSION-293) no inn word
   read has low word 23, so no read producer re-adds her.

The `npc=23` headers of missions 50 to 110 and of the Druids' talks (R2-ASSET-190, R2-ENGINE-733)
fit a member present from stage 50. Mission 43, offered at stage 40, has two `npc=23` headers in
EN (event 8) and none in RU; the stage at which mission 43 is played relative to mission 40 is not
read.

**Confidence.** Medium: a composition; which exits enter the leave arm, whether an inn entry
reaches the producer, the owner's identity, the script opcodes outside the selected set and the
removal of a dead actor are Medium or Unknown in the claims composed.

**Unknown.** Any independent transfer outside the installed trigger slots.

**Amended.** EN and RU map 40 leaves identity 23 with player 3 before departure on the installed trigger path. [Static case 27](../experiments/EXP-2407-runs-2c/EXP-2407.md#q27) (Medium).

**Evidence.** [EXP-2096](../experiments/EXP-2096-rom2-member-23/RESULTS.md), questions 1 and 3.

### R2-SESSION-302

- Population: `rom2-gog-original` (9 files), `rom2-gog-original-2` (7), `rom2-owner-kaarg-0051`
  (6), each matched to its manifest's SHA-256. Bank 768 is 10, 20 or 30 in every file and no file
  has a nonzero bank 773 (`bank.tsv` lists every nonzero cell). No Human in Player 0's Groups
  (`party.tsv`, the table committed) has +0x14c 23; they hold identities 21 and 22 and hires 1
  and 2. Humans of other Players are not tabulated.
- Rule, expected by the code read: identity 23 is built like identity 22 into her own Group of the
  owner (R2-ENGINE-745), so a town or mission file is expected to keep her as R2-SESSION-296 keeps
  a companion: a Human in a Player Group with +0x14c and +0xe. The hire rule (R2-SESSION-294,
  R2-ENGINE-525) does not apply: the hire creator takes IDs 1..20 (R2-ENGINE-381), and LOAD does
  not call the producer (R2-ENGINE-743).
- Bank, expected by the code read: town departure does not touch 773 (R2-ENGINE-744), so a file
  written in the stage-50 town or a stage-50 mission before its exit is expected to hold 773 = 23
  at bank offset 0xC14 (R2-SESSION-158). That rests on the other 773 writers R2-SESSION-254 names
  (LOAD, NewGame, SetVar and TalkTo's kind-1 toggle of bank 511 + low word, which reaches 773 for
  low word 262) leaving it alone; R2-SESSION-254 holds "no inn kind-1 word has low word 262" at
  Medium.

**Confidence.** High for the population read. Medium for the rule and the bank value: no file
holding identity 23 or a nonzero 773 was read.

**Unknown.** Whether LOAD puts a stored identity 23 back in owner +0x24; if not, the next inn
entry at stage 50 builds a second one. Load a town file written at stage 50, enter the inn, save,
and count actors with +0x14c 23.

**Evidence.** [EXP-2096](../experiments/EXP-2096-rom2-member-23/RESULTS.md), question 4.
**Format surface.** Bank slot 773 and the companion Group; `formats/rom2-sav/campaign.md`.

**Amended.** R2-ENGINE-3093 reads the EN Player LOAD tail: every actor of the Player's groups is appended to the list at Player +0x24 again (`L2.00252`) and gets +0x14 = the Player. The unit LOAD restores word +0x14c, and the producer's test for IDs 0x15..0x1e walks that list. So a stored identity 23 in a Player group is found at the next inn entry and no second one is built (by the code read; the run above still checks it).

**Amended.** R2-ENGINE-3247: one owner-written Kaarg save (label `dinakaarg`) holds a unit of identity 23 (one run of the original); the population of 22 files of this card stays true.

## Mission terrain entries and session parts in files

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-310 | ROM2 SAVE writes every terrain map entry, count first, in bucket order (key >> 4) mod 100, with no cell test; nine mission saves hold 125..475 entries, each keyed in the cell list with plane-two bit 0x20. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2099](../experiments/EXP-2099-rom2-mission-terrain-session/) |
| R2-SESSION-311 | ROM2 terrain entry bytes come from their setters (plane copies, layer count, occupant, building, object, effect, footprint, event, key); +0x03 has no access in the bodies read; nine mission saves give per-group counts. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2099](../experiments/EXP-2099-rom2-mission-terrain-session/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-312 | Nine ROM2 mission saves hold timer frequency 10,000,000, zero +0xa728, +0xa48 and +0xa49, +0xa4c equal to register 999, diplomacy bytes 1 1 0 0 and a 70x70 matrix with 0x12 on 6..8 diagonal cells. | High / Medium | ✔ promoted (branch candidate) | [EXP-2099](../experiments/EXP-2099-rom2-mission-terrain-session/) |
| R2-SESSION-313 | ROM2 registers 100..999 have direct writers only in init, the script tick (999) and instant 1 (902); runner compares read check-slot registers for ids in the map, below 54; nine saves hold only 901 and 999 there. | High / Medium | ✔ promoted (branch candidate) | [EXP-2099](../experiments/EXP-2099-rom2-mission-terrain-session/) |

### R2-SESSION-310

EN addresses; RU is EN + 0x9ff0 for these terrain routines and equal after masking
(R2-ENGINE-761). Planes P0, P1, P2 are terrain +0x0, +0x10000, +0x20000.

- The terrain serializer `L2.03176` (SAVE caller `L2.04219`) writes the key list of
  R2-SESSION-019, then calls the map at terrain +0x54084 through vtable +8, then the terrain
  self key. The map constructor `L2.04173` stores vtable `L2.04174` (`L2.04175`) and
  `L2.04176` calls `[eax + 8]`; that slot +8 is `L2.04172` comes from R2-ENGINE-603 and is in
  no committed listing or table (Medium).
- `L2.04172` store: WriteCount `L2.04220` (u16; 0xffff, then u32, above it), then buckets 0..99,
  each chain node as its u16 key (`L2.04221`) and its 60 raw bytes (`L2.04222`, `L2.01538`). The
  count is the map's entry count. It tests no cell, plane or key.
- The bucket is `L2.04223(key)` = (key & 0xffff) >> 4, modulo the hash size. The constructor
  `L2.04173` sets 17; the tile pass calls `L2.04224` at `L2.04225` with 100 (one of its two call
  sites; the other is `L2.04226`).

Owner saves (`rom2-gog-original` game0001, 0004, 0005, 0006, 9999, mission 10;
`rom2-gog-original-2` game0009, 0010, mission 20, game0012, 9999, mission 30):

| Files | Keys | Entries | Keys without entry |
|---|---|---|---|
| game0001, 0004, 0005, dir 1 game9999 | 1,782 | 125 | 1,657 |
| game0006 | 1,830 | 126 | 1,704 |
| game0009 | 2,131 | 474 | 1,657 |
| game0010 | 2,282 | 475 | 1,807 |
| game0012 | 3,638 | 427 | 3,211 |
| dir 2 game9999 | 3,623 | 430 | 3,193 |

In all nine files the entry keys are distinct, have non-decreasing buckets (the order inside one
bucket is not tested; the insert `L2.04227` puts a new node at the head of its chain), lie in the
key list with plane-two bit 0x20, and no entry is empty by the `L2.04154` test.

**Confidence.** High for the body of `L2.04172`, the bucket walk, the count and the nine files.
Medium that the map is serialized by `L2.04172` (the vtable slot value is not committed;
R2-ENGINE-603). Medium that every entry cell is listed in other saves: create sets bit 0x20 in
plane one only, plane two gets it when refresh runs (R2-ENGINE-758, Medium that every create is
refreshed), and the writer tests no cell.

**Unknown.** The order of nodes inside a bucket, and the vtable slot value in a committed
product. A save holding an entry whose cell has plane-two below 0x10. Load game0006, clear a
building with a debugger write to plane two at its cell, save, and compare the entry and key
lists.

**Format surface.** `formats/rom2-sav/format.md`, Terrain and session.

**Amended.** R2-ENGINE-2391: EN terrain entry map: an absent key is linked at its bucket's head, a present key keeps its place, removal unlinks one node; an archive load inserts in file order, so absent keys of one bucket come out reversed on resave.

**Evidence.** [EXP-2099](../experiments/EXP-2099-rom2-mission-terrain-session/RESULTS.md), question 1.

### R2-SESSION-311

EN addresses (RU EN + 0x9ff0). Sources at SAVE; LOAD keeps each byte as read, pointer DWORDs
remapped on a key hit (R2-ENGINE-676). The layout is R2-SESSION-266.

| Bytes | Writer |
|---|---|
| +0x00, +0x01 | create `L2.03594` copies P0 and P1 |
| +0x02 | effect-layer routine stores 0 or a copied count (`L2.04228`, `L2.04229`, `L2.04230`, `L2.04231`, `L2.04232`, `L2.04233`) |
| +0x03 | create zeroes the scratch record; the raw copies (`L2.04180`, `L2.04222`) move it; no other access in the bodies read |
| +0x04, +0x08 | placement `L2.03570` (create `L2.04145`, `L2.04146`) |
| +0x0c | building setter (create `L2.04149`) |
| +0x10 | object setter `L2.04148` (create `L2.04147`) |
| +0x14..+0x2b | effect setter (create `L2.04150`) |
| +0x2c, +0x30 | footprint `L2.03580` (create `L2.04152`) and `L2.03584` (create `L2.04153`) |
| +0x34..+0x39 | event writer `L2.03589` (create `L2.04151`) |
| +0x3a | create stores the key |

Nonzero entries per file, in the order mission 10 files, game0009, game0010, game0012, dir 2
game9999:

| Bytes | Nonzero |
|---|---|
| +0x00 | every entry; values 6 7 8 9 10 11 12 14 15 16 in the mission 10 files, 6 7 8 in game0009, game0010 and game0012, 6 7 8 9 in dir 2 game9999 |
| +0x01 | 33 in each mission 10 file, 67, 67, 21, 21; value 1 in the mission 10 files, 1 or 5 in missions 20 and 30 |
| +0x04 | 34 (33 in game0006), 45, 43, 109, 116 |
| +0x08, +0x30 | 13, 0, 0, 22, 22 |
| +0x0c | 78, 427, 427, 298, 298 |
| +0x2c | 34 (35 in game0006), 48, 48, 113, 116 |
| +0x02, +0x03, +0x10, +0x14..+0x2b, +0x34..+0x39 | none |

+0x3a equals the key in every entry, and every nonzero pointer DWORD equals a saved self key of
its file. 2,432 entries in all.

**Confidence.** High for the stores in the bodies read and for the counts. Medium for the field
names (from use) and for +0x03: a displacement scan of terrain +0x5402c..+0x54067 finds direct
scratch-record accesses only at +0x00, +0x01 and +0x3a, so users through a record pointer are
bounded only by the bodies read. Medium for the event writer's arguments: its head
`L2.03589..L2.04234` is outside the committed window.

**Unknown.** Other +0x03 users and the actual object keys in a combined event and ground-spell save.

**Format surface.** `formats/rom2-sav/format.md`, Terrain and session.

**Amended.** R2-ENGINE-1212 narrows "+0x0c from the building setter": the setter writes only the cells of the building's `+0x68` mask, and the plane bits of a building cell come from the `+0x64` mask at refresh.

**Amended.** R2-ENGINE-2390: EN L2.11223..L2.11224: no byte access with displacement 3 (base not ebp or esp); word operands at 2 listed, dword operands at 0 or 1 not swept; among swept forms entry +0x03 moves only by the 60-byte copy and raw archive bytes (Medium).

**Amended.** EN a live teleport event and ground effect occupy separate saved fields. LOAD keeps the six event bytes and resolves live effect keys. [Static case 23](../experiments/EXP-2407-runs-2c/EXP-2407.md#q23) (Medium).

**Evidence.** [EXP-2099](../experiments/EXP-2099-rom2-mission-terrain-session/RESULTS.md), question 2.

### R2-SESSION-312

Session part values in the nine mission files of R2-SESSION-310, from the committed EXP-2076
field tables (`out/saves/<dir>/session.tsv`, `diplomacy.tsv`):

- Timer (48 bytes at +0x08): frequency DWORD +0x10 is 10,000,000 and +0x20 is 10,000, equal to
  frequency / 1000, in all nine. Nonzero DWORDs 0, 1, 2, 3, 4, 6, 8, 9, 10; both game9999 files
  add 7 and 11.
- +0xa728 (400 bytes): zero in all nine. +0xa48 and +0xa49: 0. +0xbe0c: 1 in game0010, else 0.
  +0xbe10 and +0xbe14: 0.
- +0xa4c: 1, 1, 17, 141, 0 (mission 10), 1, 91 (20), 5, 0 (30); equal to register 999 in each.
- Latches (1,000 bytes at +0xe6c4): nonzero 1, 1, 1, 1, 0; 2, 6, 3, 0; every nonzero value is 1,
  at indices below 12.
- Diplomacy (4,908 bytes at +0xa8bc): bytes 0..3 are 1 1 0 0 and DWORD 4 is nonzero in all
  nine. The 4,900-byte matrix holds 0x12 on 8 diagonal cells (mission 10), 7 (20) and 6 (30);
  row 0 and column 0 are zero. Value counts: 0:4865 1:25 2:2 18:8 in all five mission 10 files;
  0:4874 1:19 18:7; 0:4873 1:20 18:7; 0:4877 1:13 2:4 18:6 twice.

**Confidence.** High for the values. Medium for the readings "frequency" (the constructor stores
the QueryPerformanceFrequency result there, R2-ENGINE-760) and "player diagonal" (the diagonal
count follows the mission, not a read of the player list).

**Format surface.** `formats/rom2-sav/format.md`, Terrain and session.

**Evidence.** [EXP-2099](../experiments/EXP-2099-rom2-mission-terrain-session/RESULTS.md), question 3.

### R2-SESSION-313

Register n is session +0xc784 + 4n (R2-SESSION-265). EN addresses; RU equal after masking for
the windows of R2-ENGINE-761.

- Direct displacements +0xc914..+0xd723 (registers 100..999) in EN `.text`: 9 sites, the init
  stores of 900, 901, 902, 999 (`L2.04235..L2.03647`), 999 + 1 (`L2.03649`, `L2.03650`) and
  902 + 1 (`L2.04236`, `L2.04237`).
- Indexed accesses of +0xc784: 59 sites, the compile seed `L2.04187`, the init clear, the
  transfer, the 12 of the runner compares, the REG loader `L2.03654` and 42 node-handler sites in
  `L2.04238..L2.04239`.
- The compiler `L2.00201` gives every check the current slot in its id → slot map; a 65538 check
  stores parameter 0 (node +0x48) into register `slot` and takes the next slot; a check below
  65538 takes the next slot when it compiles; a word above 65538 takes none. The trigger loop
  (`L2.04240..L2.04241`) maps each condition's two check ids through the map (`L2.04242`) and
  stores (slot a, slot b, op). The runner compares register a with register b for op 0..5
  (`L2.03652..L2.03653`). The slots are below 54 for ids present in the map; the miss path of
  `L2.04242` is unread.
- Map census, both roots: 46 maps, 986 checks, largest check array 54 (103.alm), 164 checks of
  word 65538, none above, largest trigger array 32. Mission maps: 10.alm 21 checks and 16
  triggers, 20.alm 16 and 12, 30.alm 40 and 29.
- The only direct E8 call site of the script tick `L2.03284` in EN `.text` is `L2.03285` in the
  turn routine `L2.00503`; E9, indirect and data references are not scanned (R2-ENGINE-758).
- Saves: registers 100..999 are nonzero only at 901 (1 in all nine) and 999 (1, 1, 17, 141, 0;
  1, 91, 5, 0). Each 65538 check's parameter 0 equals its saved register in all nine files (6,
  3 and 7 per file of missions 10, 20 and 30) for the EN and the RU maps.

**Confidence.** High for the read bodies, the scans, the census and the values. Medium that
nothing else reaches 100..999: 34 of the 42 node-handler sites lie outside a read window and
their operand values are censused only for check 19 and instants 3 and 8; the REG loader's
caller has no direct reference; `L2.04242` on a missing id is unread. Medium that `L2.03285` is
the only caller of `L2.03284`: the census is an E8 byte scan of EN `.text`.

**Unknown.** The miss path of `L2.04242` for a check id absent from the map: a listing of its
body settles it, and no map of the 46-map corpora needs it. E9, indirect and data references to
`L2.03284`: an E9, indirect-call and dword-data scan settles it. A computed-index write to 100..999. Load game0012 (mission 30) with a write watch on
session +0xc914..+0xd723 until mission end, then save and compare the registers.

**Amended.** R2-ENGINE-1453 reads the body of `L2.04242`: it is find-or-insert, so a missing check id inserts a node; the
value stored for it stays Unknown. R2-ENGINE-893 already stated find-or-insert from this card; R2-ENGINE-1453 reads the body.

**Format surface.** `formats/rom2-sav/format.md`, Terrain and session.

**Evidence.** [EXP-2099](../experiments/EXP-2099-rom2-mission-terrain-session/RESULTS.md), question 3.

## Inn offers on the new-game route, mission 52 and owner saves

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-304 | On a modeled ROM2 new-game route run through the native EnterLocation, EnterInn, TalkTo and departure bodies, all 46 inn options and hires 1..7 are emitted; the card gives each first stage and town. | Medium | ✔ promoted (branch candidate, amended) | [EXP-2097](../experiments/EXP-2097-rom2-inn-offer-gates/) |
| R2-SESSION-305 | ROM2 mission 52 (record D2.00015) enters availability in the windows read through Leave50 (bank 780 nonzero), the 775 list or Load; no inn option or departure request carries 52; map 50 action 34 is the one instant-35 node targeting 780. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2097](../experiments/EXP-2097-rom2-inn-offer-gates/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-306 | EnterInn evaluated on the stored bank and current of the 22 ROM2 owner saves of 2026-10-30 yields the stage-10 options, none (stage 20) or the stage-30 options with hire 1, hires 1 and 2, or no hire; EN and RU agree. | High | ✔ promoted (branch candidate) | [EXP-2097](../experiments/EXP-2097-rom2-inn-offer-gates/) |

### R2-SESSION-304

The route starts from NewGame's state (768 = 10, availability town 1, EnterLocation town 1), sets
776/781 to one of four pairs and runs a fixed order of inn visits, TALKs, town departures and
missions. Every step calls the native bodies of R2-ENGINE-748, R2-ENGINE-750 and R2-ENGINE-752 and
the departures `D2.00013` / `D2.00012`; AddMission and the list helpers are modeled from their
listings (R2-ENGINE-751). Map 50's instant sets 780 = 1 in one variant and not in the other; no
other script write is modeled. 8 variants per root (4 hero pairs, 780 set or not; 16 in all), EN
and RU equal. The statement of the order of inn visits, TALKs, town departures and missions is
`route-visits.tsv` in the experiment's `generated/derived/`, one row per step; this card does not
repeat it.

| Stage | Town 1 | Town 2 | Town 3 |
|---:|---|---|---|
| 10 | 8, 9, 10 | | |
| 30 | | 30, 31, 39, hire 1 | |
| 40 | | 40..43, 48, hire 2 | |
| 50 | | 49, 51, 53 | |
| 60 | | 61, 62, 63, hire 6; one topic each of 74..77, 84..87, 93..96 | |
| 70 | | 72, 73 | 70, 71, 79, hire 3 |
| 80 | | 81 (776 set) or 82 | 78, 83, hires 4 and 5 |
| 90 | | 90 | 91, 92 |
| 100 | | 100, 102, 103 | 101 |
| 110 | | 110, hire 7 | |

The writers that put each option in place on the route: Leave10..Leave110 raise 768; Leave20
admits town 2 and hire 1; Leave50 admits town 3, sets 771 and hire 3; Leave60 sets 774 and hire 6;
Leave70 sets 770 and hire 4; Leave100 sets hire 7; TALK 30 sets hire 2 and TALK 79 hire 5; each
mission departure sets its completion flag; 776/781 come from hero creation. The 780 variant
changes only whether mission 52 becomes available.

**Confidence.** Medium. The stage of an option that tests 768 is forced by its predicate; the
stage of the others is this route's. The mission order and the client's event order are a model,
not a read of the client.

**Unknown.** The client's order of EnterInn, TalkTo and LeaveLocation calls; an original run that
saves at each inn visit would settle it.

**Evidence.** [EXP-2097](../experiments/EXP-2097-rom2-inn-offer-gates/RESULTS.md), question 2;
the order: [route-visits.tsv](../experiments/EXP-2097-rom2-inn-offer-gates/generated/derived/route-visits.tsv).

**Amended.** Before TalkTo 30 the modeled route has 2 EnterInn and 3 LeaveLocation calls. Before TalkTo 79 it has 9 and 27 respectively. Live order remains Unknown. [EXP-2404 Q11](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q11).

### R2-SESSION-305

Mission 52 is the rebuilt record `D2.00015` (R2-ENGINE-418), the 16th the rebuild appends. Its
producers in the windows read:

- Leave50 appends it directly (`D2.00302`) when 780 (`D2.00303`) is nonzero.
- The mission departure's 775 restoration list (775 nonzero) appends it at `D2.00304`, whatever
  780 holds. Slot 775 has no DLL store except the departure's clear and no SetVar index or script
  target (R2-SESSION-114), so this list runs only after a Load restores a bank with 775 nonzero.
- Load restores the saved availability list.

These are the producers found in the windows read; the list is not shown exhaustive (see
Confidence).

No inn option has topic 52 (R2-ENGINE-748), and the departure AddMission / AddTown arguments are
20, 21, 32, 50, 60, 80 and towns 2, 3. Bank 780 sits at bank offset 0xC30 of the scenario
record's 4096-byte bank. Its writers: no DLL store besides NewGame's clear, Load's restore and
the SetVar export; client SetVar of a script-instant target (R2-SESSION-127); in each root's 46 maps one instant-35
node, map 50 action 34, value 1 (R2-ASSET-192). Slot 775 (bank offset 0xC1C) has one DLL store,
the departure's clear, and is neither a SetVar index nor a script target.

**Confidence.** High for the three producers in the windows read; for the DLL stores of 780 (none
besides NewGame's clear, Load's restore and the SetVar export); and for the one instant-35 node
targeting 780 in the 46 maps of each root. Medium for the exclusion of any other writer of 780,
which rests on R2-SESSION-127 and R2-SESSION-114. Medium for the negative over other references to
`D2.00015`: no raw scan of that value was made (the scan budget was not spent), and AddMission by
ID from a TalkTo word with topic 52 is excluded only through R2-ENGINE-421 (Medium), which holds
the client's TalkTo call sites. Unknown whether map 50's trigger runs in play (R2-ASSET-192).

**Unknown.** Actual healing and departure order in a particular playthrough.

**Amended.** EN mission 50 can add 52 if unit 44 reaches positive health at a scan before departure. The initial zero does not unlock it. [Static case 22](../experiments/EXP-2407-runs-2c/EXP-2407.md#q22) (Medium).

**Evidence.** [EXP-2097](../experiments/EXP-2097-rom2-inn-offer-gates/RESULTS.md), question 3.

### R2-SESSION-306

Each save file was matched to its manifest's SHA-256 and parsed with the EXP-2023 envelope
parser. The bank is the first item of the scenario record, 4096 bytes, slot N at bank offset 4N;
all 1024 cells and the stored availability list and current record were decoded. EnterInn ran in
both DLLs on that bank and current.

| Files | Stage, current | Options |
|---|---|---|
| rom2-gog-original: 9; rom2-gog-original-2: game0008 | 10, town 1 or mission 10 | 9, 8, 10 |
| rom2-gog-original-2: game0009, game0010 | 20, mission 20 | none |
| rom2-gog-original-2: game0011; Kaarg: game0015, game0051 | 30, town 2 | 30, 31, 39, hire 1 |
| rom2-gog-original-2: game9998; Kaarg: game0016, game9998 | 30, town 2 | 30, 31, 39, hire 1 (bit 31), hire 2 (bit 31 in the Kaarg files) |
| rom2-gog-original-2: game0012, game9999; Kaarg: game0017, game9999 | 30, mission 30 or 31 | 30, 31, 39 |

Gate cells read at bank offset 4N: 512..571, 768..781 (0xC00..0xC34) and 896..999. Nonzero among
them: 512, 513, 532, 533, 552, 553, 769, 776, 906 and 916. No file holds 770, 771, 774, 780 or a
completion flag of an offered mission. EnterInn does not test the record type. Of the 10 stage-30
files, 3 yield hire 1 only, 3 yield hires 1 and 2 and 4 yield no hire (a mission is the current
record). In all, 11 of the 22 files store a mission as the current record (5 at stage 10, 2 at
stage 20, 4 at stage 30); their result is an evaluation of EnterInn on the stored state, not an
inn display, and what the client calls on such a record is outside this read (R2-ENGINE-421,
Medium, holds its TalkTo and LeaveLocation call sites).

**Confidence.** High for the population of 22 files and the native evaluation.

**Evidence.** [EXP-2097](../experiments/EXP-2097-rom2-inn-offer-gates/RESULTS.md), question 6.

## Town LOAD use of the unassigned town file fields

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-314 | ROM2 town LOAD: Player and base fields with a visible reader call are read into their own fields; base +0x18 is set to 0 after reading; Unit +0x40, +0x44, +0x5c are zeroed when worldPresent is 0; raw blocks go to unread bodies. | High / Medium | ● active (amended, branch candidate) | [EXP-2100](../experiments/EXP-2100-rom2-town-field-sources/RESULTS.md), [EXP-2102](../experiments/EXP-2102-rom2-town-field-values/RESULTS.md), [EXP-2103](../experiments/EXP-2103-rom2-town-field-writers/RESULTS.md) |

### R2-SESSION-314

RU addresses; EN bodies equal after masking (R2-ENGINE-763). Groups as in the format page: P1
the Player scalar prefix, P2 its raw 2,560 and 36 bytes, H the hero positions without a direct
store (R2-ENGINE-319), B the 38-byte object base, K the saved addresses.

- Player load arm `R2.0085` (EN `L2.04266..L2.04267`): the Player prefix fields have a visible
  reader call each and are read into their own runtime offsets: `+0xa48` through the XOR
  `L2.01271`; `+0xa4c` and `+0xa54` stored sign-extended from two 16-bit reads (EN
  `L2.04268..L2.04269`); `+0x30` read and also copied to `+0x32` (EN `L2.04270..L2.04271`);
  `+0x38` receives the raw saved value (EN `L2.04272`) and is replaced in place by the lookup
  (EN `L2.04273`). The arm holds no constant store. P2 goes to `+0x44` and `[+0x34]`.
- Base `L2.01164`: raw 12 passed to unread `L2.02981` for `[+0x10]`; `+4` read and, when
  nonzero, passed to unread `L2.00338`; `+0xc`, `+0xe`, `+8`, `+0x1c` read into their fields;
  `+0x18` read, then set to 0 (`L2.04274`, EN `L2.04275`). The Unit and Item serializers call
  it first.
- K: the own address goes into the saved-address map `L2.01168`; `+0x14` is replaced by its
  lookup `L2.01169` (R2-ENGINE-323). Saved addresses serve as map keys and lookup inputs; in
  the Player arm `+0x38` is replaced in place.
- Unit load arm `L2.01161`: `+0x74` and `+0x78` through the reference reader, u16
  `+0x84..+0x9e` into the fields. The hero raw blocks `+0xa6` and `+0x114` (`L2.04276`), `+0xbe`
  (`L2.04277`), `+0xd4` (`L2.04278`), `[+0x1c0]` (`L2.04279`) and `[+0x1c4]` (`L2.04280`), the
  sub-objects `+0x1c8` and `+0x1e4` (vtable slot +8) and the base raw 12 are passed to callees
  that were not read; the listing shows the address passed, not what each callee stores. The arm
  ends by reading `+0x5c`, `+0x64`, `+0x44`, `+0x40`, unpacking `+0x14c`, `+0x204`, `+0x1a0`,
  calling vtable +0x30 and setting `+0x3c`.
- Zero-worldPresent arm of the document serializer (EN `L2.04281..L2.04282`): when the byte
  `[ebp - 0x18]` tested at the arm is 0, for each Player in `[L2.00292]` with `+0x24` nonnull,
  each element of the list at `[+0x24]+4` gets `+0x40`, `+0x44` and `+0x5c` = 0 (EN `L2.04283`,
  `L2.04284`, `L2.04285`). The window starts inside the reader, so the source of that byte is
  not in the listing. The arm restates R2-ENGINE-616 (the elements of each Player list `+0x24`
  are Units there) and R2-ENGINE-664 with these stores. Four frozen EN town-like documents hold
  the world byte 0 (R2-SESSION-234; town-like classification Medium); the writer emits 1 only
  when server `+0x94` is nonzero (R2-SESSION-284). The values of those three Unit fields in a
  town file whose world byte is 0 are discarded; that every town SAVE has world byte 0 is Medium.
- The load entry callees `L2.04259`, `L2.00170`, `L2.03121` (to their `ret`), the first 0x100
  bytes of `L2.00466` and `L2.01829`, the town preparation tail `L2.03127` and the town entry
  `L2.00266` (EN) store into no Player or Unit field.
- Record order. Order of first references: the group members in list order; per Human the effects
  at `+0x20`, the items `+0x74`, `+0x78`, `+0x68`, the bag head to tail, the Humanoid slots 1..12;
  an Effect record follows its Item. This composes R2-ENGINE-207, 208, 209 and R2-SESSION-165; no
  file was walked. The LOAD appends bag entries in stored order (Medium).

**Confidence.** High for the stores in the read bodies where a read call is visible (the Player
arm, the base fields with a direct reader, `+0x74`, `+0x78`, `+0x84..+0x9e`, the zeroing sites and
the entry callees named). Medium for the fields passed to unread callees (the hero raw blocks,
`+0x1c8`, `+0x1e4`, the base raw 12): the card shows the address passed. Medium that no later
step overwrites a field read into place: the five embedded H serializers, `L2.02981`, `L2.00338`,
the dispatcher `L2.00466` and the town entry's 27 calls are unread. Medium for the Unit identity
of the `+0x24` list elements, which R2-ENGINE-616 states and this window does not show; Medium
that the world byte is 0 in every town file. Medium for the record order (see its bullet).

**Unknown.** Later reads and overwrites of the kept fields; the values of the town files (the
save files were not read: the values pass would settle it, EXP-2076 `measure.py` over the three
save directories with towns selected by R2-SESSION-238, derived values only). Load an original
town file and record the hero's `+0x8`, `+0x78`, `+0x8e`, `+0x98`, `+0x9e`, `+0xd4..+0xd7`,
`[+0x10]`, `[+0x1c0]`, `[+0x1c4]` and the Player's prefix after the document read and at the first
town frame. Not read, open: the town branch `L2.02974` / `L2.03876` (tail readers and key
requests, R2-ENGINE-723), the load entry `L2.00826` / `L2.00119`, the bodies of `L2.01829` past
its first 0x100 bytes, the reachability of `L2.01830` (open in R2-ENGINE-723), the getter
`R2.0113` and the embedded serializers listed above.

**Format surface.** `formats/rom2-sav/format.md`, Town SAVE writer.

**Evidence.** [EXP-2100](../experiments/EXP-2100-rom2-town-field-sources/RESULTS.md), questions 1 and 3;
[EXP-2102](../experiments/EXP-2102-rom2-town-field-values/RESULTS.md), questions 1 to 3.

**Amended.** R2-SESSION-320, R2-SESSION-321 and R2-SESSION-322 narrow the Unknown on the values of
the town files: all 11 kind-2 files of three owner copies hold world byte 0 (Medium for every town
SAVE; copies 1 and 2 EN, copy 3 of unestablished root, no RU file); every party Human in those
files stores `+0x40`, `+0x44`, `+0x5c` = 0, `+0x78` null, `+0x98` 100, `+0x9e` 50 and
`+0xd4..+0xd7` zero; base `+0x18` is stored 2 in Human records and 0 in item records; the
hero's `+0x8`, `+0x8e`, raw blocks and the Player prefix values are in R2-SESSION-321 and
R2-SESSION-322. The values after a LOAD and at the first town frame stay open; a SAVE written
before and after one LOAD of the same town, read with the EXP-2102 generator, would settle them.

**Amended.** R2-SESSION-325 narrows the Unknown on the unread bodies: the RU serializers
`L2.02981`, `L2.04276`, `L2.04277`, `L2.04278`, `L2.04279` and `L2.04280` request 0xc, 0x18, 0x16,
0x40, 0xb4 and 0xb8 raw bytes through two unread helpers and also call routines that were not
read; `L2.04280` rebuilds its sub-object at `+0xb4` through `L2.00350` and the sub-object's slot +8; `L2.00338` sets one bit of the table at `L2.00340`. The hero's raw blocks are
restored as stored (Medium while the two helpers and the other callees are unread), except the
sub-object at +0xb4, rebuilt as a list.

**Amended.** RU command +0xb4 is rebuilt as a list. Slot +8 restores the encoded count of 16-bit values in order at node +8. List +0xc counts them. Constructor argument 10 is the allocation step. [EXP-2404 Q21](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q21).

## Book state in owner saves

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-318 | In 25 ROM2 owner saves, 38 book records at 11 positions hold 176 nonnull elements, each with ID equal to its index; book +0x18 is 0 or an own ID in 34 and unexplained in 4; the SAVE body stores no mask. | High / Medium / Unknown | ✔ promoted (branch candidate, amended) | [EXP-2101](../experiments/EXP-2101-rom2-spellbook-slots/) |

### R2-SESSION-318

Population: the 25 files the manifests of the copies `2026-10-30/rom2-gog-original` (9),
`2026-10-30/rom2-gog-original-2` (7) and `2026-10-31/rom2-gog-original-3` (9) name, each verified
by SHA-256 and measured with the EXP-2076 chain (`out/save-inputs.tsv`, `out/books.tsv`,
`out/book-elements.tsv`, `out/book-header.tsv`). Of 272 humans, 38 have a book (12, 7 and 19 per
copy). Book sizes are 28 (36 books) and 30 (2 books, IDs 1..29). The 176 nonnull elements all have
ID equal to their index; 854 indices are null (indices 1..size-1; index 0 is not serialized,
R2-ENGINE-602). Book ID sets: {24, 27} in 21 books, {10, 18, 24, 27} in 5, {1, 4, 20, 21, 24, 27}
in 8, {2, 10, 24, 27} in 2, 1..29 in 2. The counts are over saved files, not independent heroes: by
copy and serializer path the 38 books are 11 positions repeated across consecutive saves of the
same games (`out/book-header.tsv`).

Book DWORD +0x18: 0 in 5 books, 21 in 5, 24 in 8, 27 in 16 (each an ID of the same book), and 4
books outside 0..29: 1818325620 in one and 24621 in three. The three 24621 values are one position
(copy 3, `players.0.group.2.members.0`, in game0027, game9998 and game9999). 1818325620 is the bytes
`0x6c617274`, four printable characters; 24621 is `0x602d`. The server getter EN `L2.04332` stores
the last fetched nonnull index there, after its size and null tests (`L2.04377`, R2-ENGINE-767), which
fits the 34.

Masks: when the update flags hold 0x100000 the server passes the book's row mask to `L2.04301`
(unread) and the client derives object +0x18, client +0x148 and +0x150 from a stored mask and from
items (R2-ENGINE-766). The SAVE body of R2-ENGINE-602 serializes no mask field. So K1 holds for the
fields read: the SAVE keeps the book header, size and elements; the masks are not among them.
REG `SpellBook/Pressed` is described in R2-ENGINE-768.

**Confidence.** High for the measured values and the ID-equals-index count over the 25 files.
Medium for the meaning of book +0x18 in the 34 books where it is 0 or an own ID: the getter's store
fits every such value. Medium that no SAVE path stores a mask: the client fields are not unit
fields, but no census of SAVE writers of client +0x148/+0x150 was run, and three of the four callers
of the mask builder `L2.04288` (EN `L2.04290`, `L2.04292`, `L2.04293`) were not read. Unknown for the
meaning of +0x18 in the 4 books outside 0..29: neither value is an index, which fits a field that
is not always initialized, but that is a reading, not a result.

**Unknown.** The writer of the 4 out-of-range +0x18 values.
A run: LOAD a save, cast one book spell, SAVE, and compare +0x18 with the cast's row (this confirms
the getter's store and whether LOAD keeps a value; it does not explain a value such as
`0x6c617274`); then LOAD and SAVE the copy-3 game0027 hero unchanged and compare whether 24621
survives.

**Evidence.** [EXP-2101](../experiments/EXP-2101-rom2-spellbook-slots/RESULTS.md), question 4.

**Amended.** EN L2.14603 reads book +0x18 and L2.26486 copies it. Getter L2.04377 cannot generate either positive outlier from these book sizes. The first writer and survival across live resave remain Unknown. [EXP-2404 Q3](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q3).

## Stored values of the original town files

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-320 | ROM2 three owner save copies: 11 of 25 files are town files (current record kind 2, worldPresent 0, mission 0) at town1/10 x5, town2/30 x2, town2/40, town2/50 x2, town3/60; all 14 kind-1 files have worldPresent 1. | High / Medium | ● active (branch candidate) | [EXP-2102](../experiments/EXP-2102-rom2-town-field-values/RESULTS.md) |
| R2-SESSION-321 | ROM2 11 town files: Player +4 1, +8 1, +0x2c 0, +0x30 2, +0x41 0, +0xa4c/+0xa50/+0xa54 0, +0xa5c 0x5f; party Humans +0x18 2, +0x40/+0x44/+0x5c 0, +0x78 null, +0x98 100, +0x9e 50; cells empty; each in the files holding the field or kind. | High / Medium | ● active (branch candidate) | [EXP-2102](../experiments/EXP-2102-rom2-town-field-values/RESULTS.md) |
| R2-SESSION-322 | ROM2 town files: Player +0x40, +0xa44, +0xa48, raw blocks, tail DWORDs, Selection differ between stages, equal within town1/10 and town2/30 (town2/50 files identical); stage and copy overlap; no tie to one write event established. | High / Medium | ● active (amended, branch candidate) | [EXP-2102](../experiments/EXP-2102-rom2-town-field-values/RESULTS.md), [EXP-2103](../experiments/EXP-2103-rom2-town-field-writers/RESULTS.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-323 | ROM2 town files of one stage: copy3 game0027 equals game9998 in the 400 compared fields and listed raw blocks (physical files differ in 100 bytes); other pairs differ in gold, counts, keys; EN against RU Unknown. | High / Unknown | ● active (branch candidate) | [EXP-2102](../experiments/EXP-2102-rom2-town-field-values/RESULTS.md) |

### R2-SESSION-320

Population: the files the three `MANIFEST.sha256` name in the owner copies `rom2-gog-original`
(9), `rom2-gog-original-2` (7) and `rom2-gog-original-3` (9), each matched to its full SHA-256.
The document walk reaches the end of all 25. Town rule as R2-SESSION-238 gives it.

- 11 files have current Scenario record kind 2; each has worldPresent 0 and mission 0. Each of
  the 14 files with current kind 1 has worldPresent 1. No file meets one half of the rule only.
- Town (current ID, R2-ENGINE-231) and stage (the value of bank slot 768 as stored, R2-SESSION-107;
  40, 50 and 60 are raw slot values): town1/10 copy1
  game0000, game0002, game0003, game9998 and copy2 game0008; town2/30 copy2 game0011, game9998;
  town2/40 copy3 game0024; town2/50 copy3 game0027, game9998; town3/60 copy3 game0030.
- Party identities (low word of the packed `+0x14c`, R2-SESSION-295): 21 alone at town1/10 and in
  copy2 game0011; 21 and 22 in copy2 game9998 and copy3 game0024; 21, 22 and 23 at town2/50 and
  town3/60.
- Availability (kind/id): 2/1 at town1/10, copy1 game9998 adding 1/10; 2/2 as the first entry
  from town2/30 on; eight entries in game0030 (2/2, 1/31, 1/43, 1/41, 1/42, 1/60, 2/3, 1/52), current index 6;
  current index 0 in the other ten.
- Copy1 game0000's Player name differs from the other ten (length 5 against 9); its hero has
  class 33 and `+0xc` 26 against 35 and 28, and it shares no saved address with copy1's other
  town files.

**Confidence.** High for the classification and the stages of these 25 files: both halves of the
rule agree in every file and every value is decoded by the reused walkers. Medium that every
original town SAVE has worldPresent 0 and mission 0: 11 files in three copies, copies 1 and 2 EN
(R2-SESSION-233, R2-SESSION-295) and copy 3 of unestablished root; no RU file.

**Unknown.** Town files of other copies, of RU and of stages this population does not hold. An RU
town SAVE at town1/10, read with the generator of EXP-2102, would settle RU at that stage; town
files of further owner copies would settle the other copies and stages.

**Format surface.** `formats/rom2-sav/format.md`, Town SAVE writer.

**Evidence.** [EXP-2102](../experiments/EXP-2102-rom2-town-field-values/RESULTS.md), question 1.

### R2-SESSION-321

Population: the 11 town files of R2-SESSION-320; XOR removed where R2-SESSION-020 names it.
Fields are named by offset; no meaning is assigned.

- Player prefix in all 11: `+4` = 1, `+8` = 1, `+0x2c` = 0, `+0x30` = 2, `+0x41` = 0, `+0xa4c` =
  0, `+0xa50` = 0, `+0xa54` = 0, `+0xa5c` = 0x5f. The raw 36 bytes after the group list are
  nonzero only at bytes 31-32.
- Party Humans (the hero in 11 files, identity 22 in 5, identity 23 in 3): `+0x18` = 2; `+0x40`,
  `+0x44`, `+0x5c` = 0; `+0x78` a null reference; `+0x98` = 100; `+0x9e` = 50; `+0xd4..+0xd7`
  zero. Identity 22's `+0x8` is 0 and identity 23's is 71 in each file holding them.
- 38-byte base, per record kind and only in the files that hold the kind (`out/base.tsv`; the
  record counts are not independent): Human `+0x18` = 2 in all 19 Human records (11 files);
  `+8` and `+0x18` = 0 in every Armor (64 records of 25 distinct items, 7 files), Weapon (34
  records of 10 items, 11 files), Shield (1 record, 1 file) and Item (6 records of one item, 3661,
  6 files) record; Effect (57 records of 17 roles, 10 files) `+0xc`, `+0xe`, `+0x14`, `+0x18`
  = 0; Item `+0x1c` = 0xFFFFFFFF in all six Item records (one item) and in no record of another
  kind (Medium as a rule of Items).
- Keys, per file: saved addresses distinct and multiples of 8; Player `+0x38` equals the hero's
  saved address; every Human `+0x14`, every Group `+0x44` and every nonzero Armor or Weapon `+0x14`
  equals the Player's saved address; every Group `+0x40` is 0. All 9 saved addresses of copy2
  game0008 recur in game0011 and game9998, all 31 of copy3 game0024 in the three later copy3
  files; copy1 game0002 and game0003 share 7 of 9; game0000 shares none with copy1's other files
  (so the files of one Player name in a copy share some saved addresses, not all);
  no saved address occurs in two copies (40 pairs).
- Tail: pair count 1 and row (1, 1); the raw 16 bytes of a place are equal in every file holding
  the same kind and ID at the same list index; all nine client cells have both words 0 and length
  0.

**Confidence.** High for these values in the 11 files, each in the files that hold the field or
record kind. Medium for each as a rule of town files of copies 1 and 2 (EN) and copy 3 (root not
established); no RU file; three copies, five stages.

**Unknown.** Whether a value differs in another copy, a RU file or another stage: an RU town SAVE
at town1/10 and town files of further copies, read with the EXP-2102 generator, would settle it.
The meaning of each field: for the raw blocks and the hero's `+0x8` and `+0x8e`, a read of the
callees R2-SESSION-314 lists as unread (`L2.02981`, `L2.04276`, `L2.04279`, `L2.04280`).

**Format surface.** `formats/rom2-sav/format.md`, Town SAVE writer.

**Evidence.** [EXP-2102](../experiments/EXP-2102-rom2-town-field-values/RESULTS.md), questions 2 and 3.

### R2-SESSION-322

Population: the 11 town files of R2-SESSION-320, five stages. A field is a stage field when it
differs between stages and no difference is found within a stage in the stages with two or more
files that hold it (town1/10, town2/30, town2/50). The two town2/50 files are identical in all 400
compared fields (R2-SESSION-323), so that stage adds no independent test: the independent
within-stage tests are town1/10 (five files, two copies) and town2/30 (two files, one copy,
differing in group count and place count). Per row, the column `stages_with_two_or_more_files` of
`out/classes.tsv` names the stages that test it: all three for the Player prefix, raw 2,560 and
36, tail DWORDs, current index, place 0, Selection and the hero's Group; town2/50 alone (the
identical pair) for the rows of identities 22 and 23, Group(id22) and places 1, 2, 5 and 6.

Copy caveat. Town2/30 occurs only in copy2 and town2/40 to town3/60 only in copy3, so every
comparison of town2/30 with a later stage, and of copy1 with copy3, also differs in copy. The
within-copy stage transitions are copy2 town1/10 to town2/30 and copy3 town2/40 to town2/50 to
town3/60 only. A between-stage statement below holds in that bounded sense.

- Player `+0x40`: 0 at town1/10 and town2/40, 1 at town2/30, town2/50 and town3/60.
- Player `+0xa44`: 1 at town1/10, 2 at every later stage: one transition, town1/10 against all
  later stages (within copy2, game0008 against town2/30).
- Player `+0xa48` (XOR removed): 0, 6, 6, 23, 46 at town1/10, town2/30, town2/40, town2/50,
  town3/60.
- Raw 2,560 at Player `+0x44`: zero at town1/10; nonzero at byte 640 at town2/30 and town2/40
  (one SHA-256); at 637, 640, 694, 703, 2104-2107 at town2/50; at 617, 637, 640, 658, 694-696,
  703, 716, 2104-2107 at town3/60.
- Raw 36 after the group list: byte 32 has one value at town1/10 and another at every later
  stage: one transition, town1/10 against all later stages.
- Two DWORDs after the pair rows: 0/0, 184/6, 350/6, 781/24, 1487/60 by stage.
- Availability: each entry (kind/id) at a list index is equal within a stage in the files that
  hold that index, as R2-SESSION-320 lists them; the lists as wholes are not equal within a stage,
  because the count differs (W): at town1/10 copy1 game9998 adds 1/10 to 2/1, at town2/30
  game9998 holds 2/2, 1/30, 1/31 and game0011 holds 2/2. Place 0 is the current town record
  itself. The current index follows the same bound.
- `Objects/Selection` is `[1]` in 10 files and `[2]` in copy3 game0024 only, so "differs by stage"
  rests on one file at town2/40. It equals the hero's base `+4`, which is 1 in every file, so ten
  files do not discriminate; game0024, where identity 22's base `+4` is 2, is the one
  discriminating file (Medium, a matching number). Hero position and first member do not fit
  game0030 (hero third, Selection `[1]`; first member identity 23 with base `+4` 6).
- Identity 22's `+0x8e`: 400 at town2/30 (copy2, one file), 314 at town2/40, town2/50 and
  town3/60 (copy3, all three). It does not change between copy3 stages: it is a copy2 against
  copy3 difference that stage and copy cannot separate. Identity 23's `+0x8e`: 15 at town2/50, 21
  at town3/60 (copy3). The raw 12, 180 and 184 blocks of identities 22 and 23 differ between the
  stages that hold them; their within-stage test is the identical town2/50 pair only. The hero's
  raw 12 and raw 180 differ by stage over the 10 files with the majority Player name.
- Group `+0x1c`, for the groups held at two stages: the hero's group 0, 49745792, 4294967289 at
  town1/10, town2/30, town2/50 (tested within all three); identity 22's group 6365300 at town2/30
  (copy2), 8 at town2/50 (copy3), tested within a stage on the identical town2/50 pair only.
- Gold, the hero's `+0x8e` and raw 184, the group count, the availability count and the keys
  differ within a stage (R2-SESSION-323). Gold is about 99.9 million in copy3 and 44 (1000 in
  game0000) in copies 1 and 2: a visible copy difference that the classes list only as a W field.
- Sources. R2-SESSION-314 names LOAD readers; the search over the text of R2-SESSION-314 and
  R2-ENGINE-762 found no stage change that maps to them one to one. The bodies at the write sites
  were not read, so this is no tie established, not a tie excluded: the data cannot tie or untie
  a stored value to an event whose body is unread. R2-SESSION-314 discards Human `+0x40`, `+0x44`,
  `+0x5c` (stored 0) and base `+0x18` (stored 2 in Humans, 0 elsewhere). R2-ENGINE-762's
  construction stores (0, `+0xa5c` 0x5f) equal the stored `+0xa4c`, `+0xa50`, `+0xa54`, `+0xa5c`;
  the three zeros match non-specifically (a field no writer touched also holds 0), only `+0xa5c`
  0x5f is specific. `+0xa44` (1 at town1/10) differs from the construction store 0; the Player
  load arm has a reader call for each prefix field (R2-SESSION-314), so a write other than the
  construction store happened in this or an earlier session. `+0xa48` is not the construction
  value; the sites R2-ENGINE-762 names for them (EN `L2.04255..L2.04256`; `L2.04253`/`L2.04254` and
  `L2.04257..L2.04258`) have unread events. Player `+0x40` is outside its census.

**Confidence.** High for the values and the stage classes over these 11 files, with the
within-stage tests as stated above (independent at town1/10 and town2/30). Medium that a field
equal within the tested stages is equal within every stage, and that a difference between stages
is not a copy difference: every comparison of town2/30 with a later stage, and of copy1 with
copy3, also differs in copy. Medium for the construction match: the three zeros are not
specific, `+0xa5c` 0x5f is, and the character-file load and play-time sites could store the same
values. No tie to a named source is established; this data cannot test one while the events at the
named sites are unread (R2-ENGINE-762).

**Unknown.** Events outside the kill path that move +0x40, +0xa44, +0xa48, the raw block and tail
DWORDs. Two town SAVEs at one stage before and after one event (a purchase, a fight with one enemy
killed), compared with the same generator, would show which field follows it; so would a read of
the bodies at the R2-ENGINE-762 sites (EN `L2.04255..L2.04256`, `L2.04253`/`L2.04254`,
`L2.04257..L2.04258`, `L2.04247..L2.04248`). Whether a stage difference at town2/30 to town3/60
is a copy difference: town files of the same stage in another copy.

**Format surface.** `formats/rom2-sav/format.md`, Town SAVE writer.

**Amended.** R2-ENGINE-5406 finds that the Group constructor does not store Group +0x1c, and no store was found just after the party creators' constructor calls. The hero group's differing values are leftover memory of a kept object (Medium), not a stage field.

**Amended.** EN k credited hostile monster kills of one valid kind add k to Player +a48 and saturate the kind byte at 14. Hall +8 counts qualifying deaths independently. [Static case 38](../experiments/EXP-2407-runs-2c/EXP-2407.md#q38) (Medium).

**Evidence.** [EXP-2102](../experiments/EXP-2102-rom2-town-field-values/RESULTS.md), question 3.

**Amended.** R2-ENGINE-772..775 and R2-SESSION-324 narrow the Unknown on the events: for a
unit in state 0x10 with a live killer the unit list routine of the tick adds 1 to `+0xa48` or
`+0xa4c` and to a `+0x44` byte (the meaning "kill" is named from the conditions, Medium); the join
and the map Player builder store `+0xa44`; the result tick, the unit death and three clears
store `+0x40`; the pair object's `+4` is added to at `L2.04422` on a branch of the application
routine and `+8` at `L2.04425` (a "mission end" meaning is named from the conditions, Medium).
The `+0x44` bytes also come from a character-file copy and from LOAD. For the counters every
non-negative value lies in the writer's set; the event counts between two saved points stay
open, so no field is tied one to one.

### R2-SESSION-323

Population: the 12 pairs of town files of one stage among the 11 of R2-SESSION-320.

- Copy3 game0027 and game9998 (town2/50): equal in all 400 compared fields and in the raw blocks
  listed in `out/raw.tsv`. The decoded documents are equal (7,718 bytes, a direct comparison by
  the confidence review); the physical files differ in 100 of 8,633 bytes (29 runs, the first at
  offset 2947) in bytes the generator does not read, not attributed here.
- Copy1 game0003 and game9998 (town1/10): only the availability count differs (1 against 2,
  game9998 adding 1/10). This agrees with R2-SESSION-287 (equal documents and REG values).
- Copy2 game0011 and game9998 (town2/30): the group count and the availability count differ;
  identity 22's records exist only in game9998.
- Copy1 game0002 and game0003: gold and the hero's `+0x8e` differ.
- Copy1 game0002, game0003 and game9998 against copy2 game0008 (town1/10): 10 to 12 fields differ:
  the keys and the hero's raw 184 in all three pairs, gold and the hero's `+0x8e` with game0002,
  the availability count with game9998.
- Copy1 game0000 against each other town1/10 file: 18 to 20 fields differ, the Player name among
  them.
- EN and RU: copies 1 and 2 are EN (R2-SESSION-233, R2-SESSION-295); copy3's root is not
  established; no file of the population is established as RU, so no stage holds both roots.

**Confidence.** High for the 12 pairs over the compared fields and the listed raw blocks.
Unknown for EN against RU.

**Unknown.** EN against RU: an original RU town file at a stage this population holds (for
example town1/10), or the established root of copy3, read with the same generator.

**Format surface.** `formats/rom2-sav/format.md`, Town SAVE writer.

**Evidence.** [EXP-2102](../experiments/EXP-2102-rom2-town-field-values/RESULTS.md), questions 4 and 5.

## Town file field writers and raw-block bodies

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-324 | ROM2 town file stage values against the read writers: counters (+0xa48, +0x44 bytes, tail DWORDs) accept any value, so the fit is consistency; +0xa44 = 2 is unexplained; event counts are unread; no field fits one to one. | Medium | ● active (amended, branch candidate) | [EXP-2103](../experiments/EXP-2103-rom2-town-field-writers/RESULTS.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-325 | ROM2 RU bodies L2.02981, L2.04276, L2.04277, L2.04278, L2.04279, L2.04280 request 0xc, 0x18, 0x16, 0x40, 0xb4, 0xb8 raw bytes via two unread helpers (L2.04280 also rebuilds a sub-object); L2.00338 sets one bit. | High / Medium | ● active (branch candidate, amended) | [EXP-2103](../experiments/EXP-2103-rom2-town-field-writers/RESULTS.md) |

### R2-SESSION-324

Values from R2-SESSION-322 (11 town files, five stages; town2/30 copy2 only, town2/40..town3/60
copy3 only); writers from R2-ENGINE-772..775 (EN).

| Field | Stored values | Writers' values | Fit |
|---|---|---|---|
| Player `+0xa48` | 0, 6, 6, 23, 46 (the XOR of R2-ENGINE-323 removed, EXP-2102) | + 1 per counted kill (the name is Medium); LOAD restores; character-file load; constructor 0 | consistent: any non-negative integer lies in a counter's set; non-decreasing within copy2 and copy3 |
| raw 2,560 at `+0x44` | positions only | + 1 at `+0x44 + victim +0x14c`, below 14; character-file copy of 0xa00 bytes; LOAD restores | consistent: each nonzero position is below 0xa00, a bound the unit list, the character-file copy and LOAD all give; 2104..2107 match Humans serverIDs of 40.alm (R2-ASSET-172, a matching number) |
| `+0xa4c`, `+0xa54` | 0 in all 11 | + 1 per kill of a class 0x21..0x3f victim; + 1 per death of the owner's hero | consistent: no counted event |
| Player `+0x40` | 0 or 1 | 0, 1, 2, low byte of `+0xbe14`, identity − 19 | in part: 1 is the result tick's store (victory counter `+0xbe0c`, or reason 1); 0 a constructor or clear store |
| Player `+0xa44` | 1, then 2 | requested number or smallest free (join); map entry `+0xc` + 1 (builder) | 1 lies in the join's set (smallest free) and in the builder's (entry `+0xc` = 0); 2 lies in the builder's set only if the entry `+0xc` is 1 (a data read, Unknown); which writer ran last is unread; the kind of the difference is not explained |
| tail `+4` | 0, 184, 350, 781, 1487 | += Session `+4` / 16 | consistent: any non-negative integer lies in the set; non-decreasing |
| tail `+8` | 0, 6, 6, 24, 60 | += 1 | consistent: non-decreasing; differs from `+0xa48` at town2/50 and town3/60, so they are not equal counts of one event over the same span; resets (the constructor, the character-file load, the three clear sites of the pair object) are not excluded |
| hero's Group `+0x1c` | 0, 49745792, 4294967289 | none found in the RU Group constructor chain read | not testable |

Byte 32 of the raw 36, the availability entries, `Objects/Selection`, the hero's raw 12 and 180
and the rows of identities 22 and 23 were not searched for play-time writers.

**Confidence.** Medium for each row: the value sets come from read bodies (High in
R2-ENGINE-772..775 where those cards say so), the number of events between two saved points does
not, a stage difference from town2/50 on is also a copy difference, and for a counter the set
holds every non-negative value, so the fit is consistency and not explanation. The map builder's
and the join's order and the map entries `+0xc` are unread. No field fits one to one.

**Unknown.** Actual elapsed ticks and deaths without credit in a particular mission.

**Format surface.** `formats/rom2-sav/format.md`, Town SAVE writer.

**Amended.** EN k credited hostile monster kills of one valid kind add k to Player +a48 and saturate the kind byte at 14. Hall +8 counts qualifying deaths independently. [Static case 38](../experiments/EXP-2407-runs-2c/EXP-2407.md#q38) (Medium).

**Evidence.** [EXP-2103](../experiments/EXP-2103-rom2-town-field-writers/RESULTS.md), questions 1
and 5.

### R2-SESSION-325

RU addresses, `out/q4/code/listings/`, each read to its first `ret`; not compared with EN.

- `L2.02981` (base raw 12, `[+0x10]`), `L2.04276` (hero `+0xa6`, `+0x114`), `L2.04277` (`+0xbe`),
  `L2.04278` (`+0xd4`), `L2.04279` (`[+0x1c0]`): each tests the direction with `R2.0017` and
  calls `L2.00547` or `L2.00548` with 0xc, 0x18, 0x16, 0x40 and 0xb4 bytes. The listings also call
  other routines that were not read (`L2.01277`, `L2.01278`, `L2.01279`, `L2.01280`, `L2.04511`,
  `L2.04512`, `L2.03294`, `L2.04513`, `L2.04514`, `R2.0080`, `L2.04515`, `L2.04516`, `L2.04517`,
  `L2.01148`, `L2.00354`, `L2.04518`, `L2.04519`, `L2.04520`, `R2.0174`, `L2.04521`, `L2.04522`,
  `L2.04523`, `L2.04524`, `L2.04525`, `L2.04526`, `L2.01323`).
- `L2.04280` (`[+0x1c4]`): the same with 0xb8 bytes, which include the pointer at `+0xb4`; on one
  direction it calls slot `+4` of the sub-object at `+0xb4`, allocates 0x1c bytes, constructs them
  with `L2.00350(0xa)` and stores the pointer at `+0xb4`; both directions then call the
  sub-object's slot `+8` with the archive.
- `L2.00338` (base `+4` when nonzero): when the value is below 0x6000 it sets bit `value & 0x1f`
  of the DWORD at `L2.00340 + (value >> 5) · 4`.

The direction test `R2.0017` is graded by R2-ENGINE-739 (it returns 1 when bit 0 of archive `+0x14`
is clear). The requested sizes are not guaranteed: the reader of the helper pair can return less
than requested and the field helper ignores the return (R2-ENGINE-200, EN). In the bodies read no
step other than the callees above handles the block bytes; what the unread callees do with a stored
field is not shown.

**Confidence.** High for the call sequences in the bodies to their first `ret` (RU only). Medium
that the two helpers transfer without transforming (unread), that the other callees compute no
stored value, and for the field each body serves, taken from R2-SESSION-314. The sub-object of
`L2.04280`: Medium for the call sequence, Unknown for the count in a particular town file.

**Unknown.** What the other callees and the two transfer helpers do to the transferred values.

**Format surface.** `formats/rom2-sav/format.md`, Town SAVE writer.

**Evidence.** [EXP-2103](../experiments/EXP-2103-rom2-town-field-writers/RESULTS.md), question 4.

**Amended.** RU command +0xb4 is rebuilt as a list. Slot +8 restores the encoded count of 16-bit values in order at node +8. List +0xc counts them. Constructor argument 10 is the allocation step. [EXP-2404 Q21](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q21).

## Summoned creatures in a mission save

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-326 | ROM2 EN summoned Unit members store owner +0x14 and +0x1a0. The ordinary constructor leaves +0x148 zero on LOAD, excluding them from the caster count. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2104](../experiments/EXP-2104-rom2-summon-lifetime/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/), [EXP-2412](../experiments/EXP-2412-cited-asks-2b/EXP-2412.md) |

### R2-SESSION-326

The class the Summon arm builds stores vtable RU `L2.02314` (R2-ENGINE-777). Its slot +8 holds
`L2.01161` (EN table `L2.04102` slot +8 `L2.01090`; the two 64-slot tables are equal as
partitions), the Unit serializer of R2-ENGINE-209. That programme stores the owner `+0x14` in the
base, `+0x1a0` in bits 24..31 of the packed u32 and the u32 `+0x144`; no step of its list covers
the bytes `0x148..0x14b`, so `+0x148`, the caster key the cap of R2-ENGINE-776 counts, is not
stored. A linear decode of RU `.text` finds no displacement 0x148 in `L2.04413..L2.04414` or
`L2.04415..L2.04416`, which hold the serializer and its helpers; those ranges are chosen around
the serializer and exclude the known sites `L2.04393` and `L2.04395`, so the step list is the
stronger evidence. The creature's Group is written by the Player group list (R2-ENGINE-732,
R2-SESSION-196). After LOAD the creature keeps `+0x1a0` (R2-ENGINE-535).

This claim reads the class slot, not a file: no save was read, the four saves fit the programme
with Human units (R2-SESSION-099), and the path that selects which units a mission save writes (for
example a kind-5 or flag filter) was not read. Whether and where the original writes a summoned
creature into a mission file is not shown.

**Confidence.** High for the slot value and for the stored field list (R2-ENGINE-209's grade,
which covers the load branch of the programme). Medium for the Group (R2-SESSION-196) and for
`+0x1a0` after LOAD (R2-ENGINE-535, whose save and load sites are Medium). The selection of units written and
`+0x148` after a LOAD were read later (the last paragraph).

**Format surface.** `formats/rom2-sav/format.md`, First Group member.

**Amended.** R2-ENGINE-4042 reads the EN factory path (EN twins of `L2.04417`, `L2.01295`, `L2.03294`): init stores +0x148 = 0 for every unit built through the constructor; the +0x148 Unknown after LOAD narrows to whether LOAD builds through it and whether anything stores the key afterwards (both Medium/Unknown).

**Amended.** R2-ENGINE-6881: the maker sets `+0x148` to 0 and the archive body leaves it, so it is 0 after a LOAD (High). A save writes every member of every group of a player without a test, so it holds the summoned creature (Medium: no save was read).

**Evidence.** [EXP-2104](../experiments/EXP-2104-rom2-summon-lifetime/RESULTS.md), question 4.

**Amended.** [EXP-2408 Q21](../experiments/EXP-2408-runs-2d/EXP-2408.md#q21). EN, Medium for a living group member returning alive. Its owner link can survive but the saved summon no longer counts for the old caster. With one new summon that caster has one counted creature even if several old ones remain. This gives no immunity from unrelated deaths.

**Amended.** [EXP-2412](../experiments/EXP-2412-cited-asks-2b/EXP-2412.md) Q6 (High, EN = RU): a mission save writes the summoned creature with its group, the reader leaves +0x148 at 0, and the list of raised units is empty after the LOAD (R2-ENGINE-7494). This closes the Unknown.

## Spell 22 raised units in a mission save

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-327 | ROM2 spell 22 placed unit carries owner +0x14 and +0x1a0. RU LOAD should keep ownership given ordinary group serialization and, for a reused body, the ordinary unit serializer (Medium). | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2105](../experiments/EXP-2105-rom2-spell22-raise/RESULTS.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-327

A unit the spell 22 arm constructs has vtable RU `L2.02314` (R2-ENGINE-781), whose slot +8 is the
Unit programme of R2-SESSION-326 and R2-ENGINE-209. The arm stores, only after the placement
succeeds (R2-ENGINE-782), owner `+0x14` = the caster's `+0x14`, `+0x1a0` = 1 and `+0x148` = 0. The
template serverID reaches `+0x14c` only if init calls the loader, which rests on the CString length
layout (Medium, R2-ENGINE-781): 657 F_Zombie.1, 664 F_Skeleton.1, 628 Ghost (R2-ASSET-202). The programme writes `+0x14` in the
base and `+0x14c` and `+0x1a0` in the packed u32, and covers no byte of `+0x148`. The unit's Group
is in the owner's group list (R2-ENGINE-782), which the Player group list writes (R2-SESSION-196). A
unit the arm reuses from the dead-unit pool keeps its own class, whose programme was not read.

**Confidence.** High for the class and the owner's store of a constructed unit (R2-ENGINE-209's
grade for the field list), and for `+0x1a0` = 1 and the owner once placement succeeds. Medium for
the serverID in `+0x14c` (the loader call), the Group (R2-SESSION-196) and the reused unit's class.
Medium for inclusion through a nonempty group on the traced archive path.

**Unknown.** Failed placement and any raised unit left outside the serialized group list.

**Format surface.** `formats/rom2-sav/format.md`, First Group member.

**Amended.** RU spell 22 should retain the caster's player on LOAD for either successful placement, assuming a reused body has the ordinary unit serializer. [Static case 17](../experiments/EXP-2407-runs-2c/EXP-2407.md#q17) (Medium).

**Evidence.** [EXP-2105](../experiments/EXP-2105-rom2-spell22-raise/RESULTS.md), question 4.

## Session +0x74 through the Session global

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-329 | Through the ROM2 Session global the chain scan finds one +0x74 store per root (the map build's, map +0xd8 above 1) and 58 RU and 57 EN reads; server init also stores this+0x74 = (mode below 2) into the object it makes that global. | Medium | ✔ promoted (amended, branch candidate) | [EXP-2107](../experiments/EXP-2107-rom2-summon-place/RESULTS.md) |

### R2-SESSION-329

A chain scan of each `allods2.exe` `.text` for a load of the Session global (RU `[L2.01317]`, EN
`[L2.00805]`) followed by an access at `+0x74` finds one write per root, RU `L2.02695` (EN
`L2.02694`), the map build's store of map `+0xd8` above 1 (R2-SESSION-198), and 58 RU and 57 EN
reads. The map-load method RU `L2.00112` (EN `L2.00222`) calls the CRT seed `L2.04658` at
`L2.04712` (EN `L2.04713`; R2-ENGINE-790) and later the map build `L2.00113` at `L2.04714` (EN
`L2.00186` at `L2.04715`) with `ecx` = its object + 0x98. Server init RU `R2.0010` stores
`this+0x74` = (mode below 2) at `L2.01030` (EN `L2.01015`) and `+0x70` = (mode above 0); it then
stores `this` into the Session global `[L2.01317]` at `L2.04716`, `L2.00332` (EN `L2.00331` into
`[L2.00805]`), so server init's store is a second write of `+0x74` to the Session object, made
before the global holds `this`.

Summon's readers are positioning RU `L2.04717`, `L2.04718` (EN `L2.04719`, `L2.04720`), which skip
a candidate y below 12 when `+0x74` is nonzero, and the state sender RU `L2.04721`, `L2.04722`,
`L2.04723`, `L2.04724`, `L2.04725` (EN `L2.04726`, `L2.04727`, `L2.04728`, `L2.04729`,
`L2.04730`), whose first read defers a message to a player id 16..31 that does not cover the unit
(R2-ENGINE-788).

**Confidence.** Medium. The scan follows the global's load to the access; a store through `this` or
another computed base is outside it, and server init's store was read in the body, not found by the
scan. Two stores are known: server init's (mode below 2) and the map build's (map `+0xd8` above 1).
No other store was traced; R2-SESSION-198's unattributed hits are not tied to the Session global.
The object identity of server init's `this` with the global is read at `L2.00332`.

**Unknown.** The value of `+0x74` in a campaign: server init's store gives 0 only when its mode
argument is 2 or more, and the order of the two writes and the mode a campaign passes are not shown
here (R2-SESSION-198 grades the campaign value Medium from R2-ENGINE-334). A store census by
function entry with each `this` source traced settles the other writers; a run of the original that
hosts a multiplayer map and casts Summon at a map edge with y below 12 settles the skip.

**Format surface.** `formats/rom2-sav/format.md`, First Group member.

**Evidence.** [EXP-2107](../experiments/EXP-2107-rom2-summon-place/RESULTS.md), question 3.

**Amended.** R2-ENGINE-2651: the global has three stores per root (creator, a store of 0, init); the creator calls init after its store, and on a start through EN `L2.12276` the map build runs later, so the campaign value of +0x74 is the map build's (map dword 0x84 above 1). Medium for a start through `L2.00285`.

## Stone Curse in a mission save

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-328 | A ROM2 save made under Stone Curse stores the Effect's +0xc, +0xe, tag, flags and u32 +0x40, unit +0x144 and the raw 184 command block; the values (18, 44, tag 0, duration in high word +0x42) are predicted, Medium. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2106](../experiments/EXP-2106-rom2-stone-curse/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-328

The Unit programme (R2-ENGINE-209) writes the `+0x20` references, u32 `+0x144` and the raw 184
bytes at the `+0x1c4` command object. The Stone Curse effect is in `+0x20`. Its Effect record
(R2-SESSION-165) is the base, with u16 `+0xc` and u16 `+0xe`, then:
- u8 tag `+0x3c`;
- u8 flags `+0x3d`;
- u32 `+0x40`, which holds the u16 values `+0x40` and `+0x42`;
- u16 `+0xc`, the trailing field as R2-SESSION-165 lists it.

Predicted from code, not read in a save: `+0xc` 18 (the spell id the arm writes); `+0xe` 44 (the
mark rule `2 * (+0xc) + 8` of R2-SESSION-273, with R2-ENGINE-695); tag 0 (the blank effect of
R2-ENGINE-453, Medium); the timed bit in `+0x3d`; the magnitude `+0x40` 0; and the remaining
duration `+0x42` in the high word of the u32 at `+0x40`, which follows from the in-place
little-endian dword and is not shown by a listing of this experiment. While the effect holds,
`+0x144` has bit 18 (0x40000), and command byte +9 is 4 once the hold is installed
(R2-ENGINE-399, R2-ENGINE-553). These fields are stored, so LOAD restores what they hold.

**Confidence.** High for the field list (R2-ENGINE-209, R2-SESSION-165). Medium for the predicted
values and the word order of the u32: no save holding Stone Curse was read. Medium that after LOAD the timer resumes from the stored `+0x42` and that the notify resends mark 44
to the client: live effect continuation after LOAD is unobserved (R2-SESSION-235), and no save
holding Stone Curse was read.

**Unknown.** The stored bytes of a real save. A save made during Stone Curse and read at the unit's
Effect record, then loaded once, would settle them.

**Amended.** [EXP-2408 Q20](../experiments/EXP-2408-runs-2d/EXP-2408.md#q20). EN, Medium for resumed scheduling. SAVE retains the remaining +42 word in the high half of effect +40, mask 0x40000 in unit +144 and the actual command. The hold sets byte +9 to 4 only from idle. After that many admitted actor steps expiry clears the bit. A held command clears at the next hold test and a later dispatch can act. Exact remaining time needs the draw and save tick.

## AreaEffect save programme

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-330 | A ROM2 AreaEffect record of every mode holds the effect ancestor (row +0xc, ID +0xe, mode +8, keys), bytes +0x40/+0x41 and the area suffix; the three bodies read write no caster +0x3c, words +0x42/+0x44/+0x46 or map cell registration. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2108](../experiments/EXP-2108-rom2-area-spells/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-330

AreaEffect slot +8 RU `L2.01711` (EN `L2.01713`) calls the SpellEffect serializer `L2.01716` (EN
`L2.03421`), which calls the ancestor `L2.01164` (EN `L2.03196`). The save branch writes, in order:

1. Ancestor:
   - `L2.00543` (not read);
   - the position object `+0x10` through `L2.02981` (not read);
   - dword `+4`;
   - word `+0xc`, the row;
   - word `+0xe`, 2*row+9;
   - dword `+8`, the mode;
   - word `+0x18`;
   - dword `+0x1c`;
   - the object's own pointer, its save key;
   - dword `+0x14`, the owner key.
2. SpellEffect: byte `+0x40` (completion), byte `+0x41`.
3. AreaEffect (R2-SESSION-161):
   - bytes `+0x4c` (first update done), `+0x4d` (radius), `+0x4e` (direction), `+0x4f` (pulse
     index);
   - word `+0x50` (countdown);
   - the owned object `+0x48`.

The load branch reads the same fields. It sets `+0x18` to 0, registers the key in session
`[L2.01317]+0xdc` (`L2.01168`) and resolves `+0x14` through `L2.01169`. The programme does not
depend on the mode. The three bodies read do not write the area's caster `+0x3c`, words `+0x42`
and `+0x46` (R2-ENGINE-796) or word `+0x44`, which the base constructor zeroes (`L2.04785`) and no
listed body writes. The owned effect's `+0x44` holds a copy of the caster (R2-ENGINE-792); it is
not written by the payload serializer (see the amendment). The cell registrations of a mode-1 area
(R2-ENGINE-793) live in the map's cell records, not in the object. A loaded area with `+0x4c` = 1 does not rerun its first update.

These are object-relative fields, not file offsets.

**Confidence.** High for the field order of the three bodies in both roots (equal after masking).
Medium for:

- the dword width of `L2.00354`, taken from its use and not read (`L2.01714` writes one byte and
  `L2.01715` two, R2-SESSION-161);
- the unread `L2.00543` and `L2.02981`.

For the separate map transfer, the nested caster copy and the loaded mode-1 pulse, see the amendment below.

**Unknown.** A save made during a Wall of Fire, read at the AreaEffect record and loaded once,
would settle all three.

**Format surface.** `formats/rom2-sav/format.md`, AreaEffect local scalar suffix.

**Evidence.** [EXP-2108](../experiments/EXP-2108-rom2-area-spells/RESULTS.md), question 4.

**Amended.** [EXP-2408 Q27](../experiments/EXP-2408-runs-2d/EXP-2408.md#q27). EN, Medium for a restored active Wall of Fire with valid links. Each pulse tests the radius-two square for nonzero kind-0 slots at cell +14 and applies to the walking occupant at +4, without restored caster credit. With s positive ticks saved, decrement first and pulse at multiples of 16 including zero. End on pass s+1. Exact cells and s require a particular save. The wall's payload serializer is EN `L2.07730` (`L2.00356` is RU, a reference writer): it calls `L2.07731` and writes 24 bytes at `+0x48`, not the caster copy `+0x44`, which the constructor leaves 0. Cell records are saved in a separate map transfer (`L2.03176`, `L2.04173`, `L2.04172`, `L2.04222`), whose slots `L2.03627` turns back.

## Original-client stop on the supplied mission save

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-335 | The supplied ROM2 mission-10 save stores packed Unit state 0 in all 30 actors; five original-made mission-10 files have nonzero low-word keys in all 150 actors; every saved HPmax is nonzero. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2112](../experiments/EXP-2112-rom2-load-crash/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-336 | Among the 30 Human/Unit records of the supplied save, one has HP 1229 (Unit archive index 26, ID 32, row 92); the fault object's identity is an inference from the number 1229, Medium. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2112](../experiments/EXP-2112-rom2-load-crash/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-335

The supplied file's SHA256 is
c7e8d536cb26bd3ed2555d0ebf264c6cb252dcedd094a0594fb4fe8432fa5a5f.
Its decoded document has 70878 bytes and walks to its exact end. Thirty
Human/Unit object payloads have packed state 0, thus low-word +0x14c 0
and both packed Boolean bands 0. Their HPmax words are 20..1229, none 0.

The first named original population has nine files; five have mission 10:
game0001, game0004, game0005, game0006 and game9999. The second has
seven files and no mission-10 head. The five complete mission documents
have 30 actors each, 150 total, all with nonzero packed low-word keys and
nonzero HPmax. inputs.tsv records each full SHA256; actors.tsv records
every relevant record and offset. No filename/byte resynchronization is used.

The supplied file has 28 Unit-class records with key 0: twelve have
signed HP above zero and sixteen are in the dead list with HP below zero.
Two other zero-key records are Humans: not examined; the flag-0x20 arm is unread.
zero-key-units.tsv enumerates all 28 records. This is not a claim that all
28 are visible or reach the same division: the owner test, life state,
view and packet flags still gate it.

**Confidence.** High for exact byte values, hashes, partitions and counts
recomputed from committed TSV rows. Medium for native composition under
the inherited Group binding and complete archive-transfer assumptions.
No first-frame survival claim is made for any original-made file.

**Unknown.** Which of the 28 zero-key Units next reaches the division.
Reload an isolated copy with valid keys, then visit each live candidate's
cell while recording client HPmax and the draw branch; inspect dead-unit
state separately. The original was not run here.

**Amended.** [EXP-2408 Q3](../experiments/EXP-2408-runs-2d/EXP-2408.md#q3). EN, High for the failing client maximum 0 and current HP 63908 / (446 − 386 − 8) = 1229. Medium for ID 32, row 92. Its candidate saved maximum 1229 would survive an unchanged copy, so that copy alone cannot explain the fault. The dump lacks the receiver.

### R2-SESSION-336

The fault's rectangle width is 446 - 386 - 8 = 52 from the saved frame
locals. The listed numerator is signed client HP times that width.
EDX:EAX = 0:63908 gives HP = 63908/52 = 1229, with no signed-16-bit
multiplication overflow possible at width 52.

Among the 30 Human/Unit records of the supplied save, only
players.4.group.0.members.0 has that HP. Its archive object index is 26,
record starts at decoded offset 17540,
payload at 17542, ID is 32, template row is 92 and class word is 68.
Current HP at 18135 and maximum at 18137 are both 1229 (word 0x04cd).
Packed state at 18166..18169 is 0. Codec value bytes at physical offsets
2029 and 2030, both 0, repeat into those four decoded bytes; the packet
control is at 2028. HP source bytes are at 2011/2012, maximum at 2013/2014.

Every one of the five original-made mission-10 files has a row-92 Unit
with low-word key 623; the first has packed state 0x0100026f. Installed
EN row 92 is named Troll.4 and also has parameter-55 key 623.

**Confidence.** High for measured bytes, source offsets, arithmetic and
the unique saved HP match. Medium for identifying the faulting heap
receiver with this record: the dump omits the receiver, so the join is an
inference from the number 1229, not a captured object ID. It assumes saved
+0x94 was copied through R2.0075 into client +0x104 and still held that
value at the first draw; regeneration or a later writer is not excluded.

**Unknown.** A dump holding this client's ID or a traced LOAD of this
save recording ID 32, HP 1229 and HPmax at the failing draw would settle
the join. Replacing only the packed key in a scratch copy and observing
the first frame would test the causal explanation, not prove every other
field valid.

**Amended.** [EXP-2408 Q3](../experiments/EXP-2408-runs-2d/EXP-2408.md#q3). EN, High for the failing client maximum 0 and current HP 63908 / (446 − 386 − 8) = 1229. Medium for ID 32, row 92. Its candidate saved maximum 1229 would survive an unchanged copy, so that copy alone cannot explain the fault. The dump lacks the receiver.

## Mission-10 command inputs and resave census

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-337 | Eight manifest-verified ROM2 mission-10 documents measure 240 actors and 64 Players; supplied Gildarius has state54 0 and 13 live nonhero actors have zero posts, equal at the same parser path in game0029, game0038 and game0039. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2114](../experiments/EXP-2114-rom2-no-control/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-338 | Eight ROM2 mission-10 walks partition all decoded bytes into 11 sections each; both supplied resaves change six sections while zero posts and nonhero group modes are equal at the same parser path in game0029, game0038, game0039. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2114](../experiments/EXP-2114-rom2-no-control/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-337

The three supplied files are game0029, game0038 and game0039. Five
original-made comparisons are game0001, game0004, game0005, game0006 and
game9999 in the first original population. Eleven other allowed saves
have non-mission-10 heads and are excluded from body claims. Full hashes
are in inputs.tsv; exact values, decoded offsets and physical codec sources
are in actors.tsv, players.tsv, groups.tsv and operands.tsv.

The supplied file has 14 live-group actors and 16 dead Units. All live
state54 values are 0; dead state54 values are 16 and remain 16 in both
resaves. Hero ID 1 belongs by saved-key join to Player 1. Its state50/54/58
is 0/0/0 in all three, whereas original-made heroes have state50 12.
The listed local state54 predicate therefore does not exclude this hero
conditional on successful roster restoration and delivered input.
The Player-1 raw8+0x10 pair is 0/0 in the three supplied files; its causal
meaning is not established. The original heroes/levels are not matched states.

All seven live nonhero groups have programme mode 1 and group post 0;
all 13 nonhero live actors have command post 0, equal at the same parser
path in game0029, game0038 and game0039. The
corresponding original-made nonhero groups use mode 18 and nonzero posts.
Data row names link Human Mage row 178 to CH_Scrakan, Unit Dragon.4 row
127, Troll row 89 and Bat_Sonic.4 row 97. Mapping the owner's informal
names to these records is an inference. The two troll rows stay distinct.

**Confidence.** High for measured bytes, hashes, counts and within-file
numeric joins. Medium for restored pointers, admission composition and the
owner-name identity links. Zero-goal composition is R2-ENGINE-824, Medium.

**Unknown.** The specific saved bytes causing hero control loss, delivered
commands and first-tick goals. RESULTS questions 1-4 name discriminating runs.

**Evidence.** [EXP-2114](../experiments/EXP-2114-rom2-no-control/RESULTS.md).

**Amended.** [EXP-2408 Q1](../experiments/EXP-2408-runs-2d/EXP-2408.md#q1). EN, Medium. In game0038 and game0039 hero 1 passes the state test (0), stays put and fog changes from 99 runs to one of 6400. No selected destination or chat history follows from that pair. Delivery and the first goal require the actual selection and click.

### R2-SESSION-338

The eight documents yield 88 sections, 846 object payload records and
31794 parsed fields under the inherited successful-transfer grammar.
Sections.tsv gives offsets, lengths and full SHA256 hashes. References.tsv
also lists prior-object and null forms; record-census.tsv counts every
form/class and embedded Group. Physical.tsv covers outer physical parts.

Versus game0029, both game0038 and game0039 differ in head, players,
dead, buildings, terrain and session. SpellEffects, sacks, extra,
worldPresent and sentinels-and-trailer are byte-equal. Field changes
include Player, Group, Human, Unit, Armor, Weapon, Item, Spell and Effect
inside players, Building, and dead Unit. The full seven-comparison section,
record-kind and field tables also cover the five original-made files.

Operand-comparisons.tsv records hero state50/state54/state58, zero command
posts, nonhero group modes and the Player raw8 identity pair as equal at
the same parser path in game0029, game0038 and game0039;
changed address keys and other state do not repair these measured values.

**Confidence.** High for parser-path byte/hash comparisons and counts
recomputed from committed TSVs. Medium for semantic state equivalence:
group splitting, archive-reference changes and dead/live movement can
change path identity. Opaque blocks have hashes without full semantics.

**Unknown.** Semantic differences inside opaque session/terrain/preferences
blocks and which differences cause behaviour. Decode their programmes,
then isolate changed fields in controlled LOAD/action comparisons.

**Evidence.** [EXP-2114](../experiments/EXP-2114-rom2-no-control/RESULTS.md).

**Amended.** [EXP-2408 Q1](../experiments/EXP-2408-runs-2d/EXP-2408.md#q1). EN, Medium. In game0038 and game0039 hero 1 passes the state test (0), stays put and fog changes from 99 runs to one of 6400. No selected destination or chat history follows from that pair. Delivery and the first goal require the actual selection and click.

## Mission-10 relation diagonal, fog and command timing bytes

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-339 | In 13 ROM2 mission-10 files the five original-made store relation diagonal 0x12 and command +0x16 65500; the eight Againrom-written files and resaves store diagonal 2, no 0x10 cell and +0x16 0. | High | ● active (branch candidate) | [EXP-2115](../experiments/EXP-2115-rom2-sight-control/RESULTS.md) |
| R2-SESSION-340 | Original resaves keep diagonal 2 and command +0x16 0; game1040 to game0040 moves 13 of 30 live units, game1041 to game0041 0 of 14; game0040 stores all 6400 fog cells explored. | High / Medium | ● active (amended, branch candidate) | [EXP-2115](../experiments/EXP-2115-rom2-sight-control/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-339

The 13 manifest-verified mission-10 documents are try game1040, game1041,
game0040, game0041; owner game0029, game0038, game0039; testhis game0028;
original1 game0001, game0004, game0005, game0006, game9999. In the session
matrix at +0xa8c4 the five original1 files store M[i][i] = 0x12 for
i = 1..8 and eight cells with bit 0x10. The other eight store M[i][i] = 2
and no cell with bit 0x10; game1041, game0029, game0028 and their resaves
also store M[5][1] = 1. Command word +0x16 is 65500 in all 150 Unit and
Human records of the original1 files and 0 in all 240 records of the
others. Head second (server +0) is 1 in game1040 and 444 in game1041,
game0029 and game0028. The command post +0 is nonzero in every live record
except those of game0029, game0028, game0038 and game0039, where all 14 are
0. The seven nonhero groups of those four files store mode 1; the matching
groups of game1040 and game1041 store mode 18. The fog REG of game1040 holds
131 explored cells, of game0001 154 and of game1041 1502.

**Confidence.** High for byte values at the parser paths and counts
recomputed from the committed TSVs. The fog decoding takes cells row-major
with width 80 from 6400 cells.

**Unknown.** Which Againrom writer stores diagonal 2 and +0x16 0 is outside
this research. The original's writer of 65500 is unread.

**Evidence.** [EXP-2115](../experiments/EXP-2115-rom2-sight-control/RESULTS.md).

### R2-SESSION-340

Four resave pairs: game1040 to game0040, game1041 to game0041, game0029 to
game0038, game0038 to game0039. Each resave keeps the input's relation matrix
SHA256 and command +0x16 0. Live units moved: 13 of 30 (11 nearer to cell
(0,0)), 0 of 14, 8 of 14 (all 8 nearer) and 8 of 14 (all 8 nearer). The
hero's cell is unchanged in all four. game0040 and game0039 store fog
FirstState 32768 with one run of 6400 cells: all explored, border cells
included. game0041 and game0038 keep their input's 99 runs. Both try
resaves drop REG CurrentState/AgainromForm and store Objects/Selection []
where the input stores [1]. Outside objects and terrain they differ only in
head first, head second and the session section; in its 1000-register part
register 999 changes 0 to 19 and 0 to 5. game1040's Aldor stores base +0xc
3, +0x1c 0, +0x4b 1, DWORD +0x54 1 (0 after resave), +0xa4 1443 and no
tagged equipment slot; game0001's Aldor stores 26, 57, 32, 0, 1617 and five.

**Confidence.** High for byte comparisons and recomputed counts. Medium for
the composed movement cause through R2-ENGINE-828 and R2-ENGINE-824: the
arm predicts movement for all mode-18 members, 13 of 30 units moved
(walks of 1 to 4 cells) and the non-movers are unexplained. game0001 to
game0005 moves 0 of 30 units (recomputed from out/units.tsv, outside the
committed movement tables). No
stored byte is shown to refuse command of game1040's hero; the listed
admission (R2-ENGINE-822) passes state54 1.

**Unknown.** The hero command refusal and whether game0040's full fog
comes from the reveal of R2-ENGINE-827. An original LOAD of game1040 with a
selection, a move order and no chat input would settle both.

**Evidence.** [EXP-2115](../experiments/EXP-2115-rom2-sight-control/RESULTS.md).

**Amended.** [EXP-2408 Q1](../experiments/EXP-2408-runs-2d/EXP-2408.md#q1). EN, Medium. In game0038 and game0039 hero 1 passes the state test (0), stays put and fog changes from 99 runs to one of 6400. No selected destination or chat history follows from that pair. Delivery and the first goal require the actual selection and click.

## Mission-10 creature records, life states and resave census

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-341 | 18 ROM2 mission-10 files hold 4 Bat_Sonic.4, 6 Squirrel and 10 Foot_Animated records each; game0044 stores all 20 alive, game0045 6 squirrels and 4 feet in the dead list, game0046 all 16 there. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2116](../experiments/EXP-2116-rom2-mice-revival/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-342 | Original resaves keep the Againrom creature values (+0x136 0, names, bag +0x1c 0, dead +0x58 0, +0x48 10; bat spell slots 0); game0043 to game0046 changes keys, position, health by -1, command blocks, bat +0x138, +0x1c0. | High / Medium | ✔ promoted (branch candidate) | [EXP-2116](../experiments/EXP-2116-rom2-mice-revival/RESULTS.md) |

### R2-SESSION-341

Units rows of the EN data.bin: 97 Bat_Sonic.4 (typeID 70, movementType 3,
Spell 1 14 with Probability 10, serverID 627), 109 Squirrel (74, 1, no
spell, 636) and 114 Foot_Animated (75, 1, no spell, 640). Of the 29 type-6
records of the EN 10.alm, 4 carry (typeID, serverID) (70, 627), 6 carry
(74, 636) and 10 carry (75, 640). In every save record of these kinds
+0xc is the row and word +0xe the typeID; the packed key low word is the
serverID in 17 files and 0 in game0028. The bats are in group 1 of the Player at list position 4 (id 5, name
Troll4); the squirrels are in groups 1 and 2, and the Foot_Animated in groups
3, 4 and 5, of the Player at list position 2 (id 3, name Enemy)
(out/players.tsv, out/creatures.tsv).
The owner's «мышки», «белки» and «сороконожки» are taken to be
Bat_Sonic.4, Squirrel and Foot_Animated.

Life states (group / dead list; squirrels, then Foot_Animated):

| File | Writer | Squirrel | Foot_Animated |
|---|---|---|---|
| game0028, game0043 | Againrom | 0 / 6 | 0 / 10 |
| game0042 | Againrom | 6 / 0 | 10 / 0 |
| game0044 | original | 6 / 0 | 10 / 0 |
| game0045 | original | 0 / 6 | 6 / 4 |
| game0046 | original | 0 / 6 | 0 / 10 |
| game0001, game0004, game0005, game9999 | original | 6 / 0 | 10 / 0 |
| game0006 | original | 6 / 0 | 9 / 1 |

The four bats are in group 1 in every file. In game0045 the dead are
squirrel IDs 23..28 (health -50..-70, +0x13c 4) and Foot_Animated 39..42
of group 5 (health -23..-37, +0x13c 3); all have +0x50 = +0x54 = 16, +0x58
5 or 7, +0x48 0, and +0x40 = +0x5c = the hero's record. In game0046 the 16
dead have +0x13c 4, health -47..-194, +0x58 0, +0x48 10, +0x5c 0 and +0x40
the hero. game0006 holds one Foot_Animated in the dead list (health -11,
+0x13c 2) and one in a group with health -7, +0x13c 1, +0x50 = +0x54 = 0.

The owner, asked which file was loaded, answered «Сейв оригинала» (README of
the sight run), so the loaded file is one of the three original-written
files game0044 to game0046. Only game0044 (GOG time 10:01:09, before
game0045 at 10:02:28) stores the squirrels and the group-5
Foot_Animated alive. A LOAD of game0044 therefore shows them alive from
stored state alone; a LOAD of game0045 or game0046 finds them only in the
dead list, which LOAD keeps as the corpse list in the bodies read
(R2-ENGINE-830).

**Confidence.** High for the rows, placements, counts, joins and values,
recomputed from life-states.tsv, creatures.tsv, data-rows.tsv and
alm10-units.tsv. Medium for the owner-name ties: «белки» to Squirrel by name; «мышки» to
Bat_Sonic.4 by name (a bat is a "мышь" in Russian) and by the Darkness spell
(R2-ASSET-179); «сороконожки» to Foot_Animated by name only. Medium for
game0044 as the revival LOAD (it rests on R2-ENGINE-830's Medium and on the
owner's narrowing to three files). The owner's single centipede that comes
alive and vanishes does not discriminate between a LOAD of game0044, where
all ten Foot_Animated are already alive, and a dead-list revival from
game0045 or game0046. Unknown why one centipede
appears and then vanishes: no stored field singles out one Foot_Animated in
game0044 or game0045.

**Unknown.** Load copies of game0045 and game0044 in the original, watch
cells (20, 29..31), (25..27, 22) and (37..39, 14..16) for two minutes and
note which creatures are drawn, move or vanish.

**Evidence.** [EXP-2116](../experiments/EXP-2116-rom2-mice-revival/RESULTS.md).

**Amended.** R2-ENGINE-5282: +0x58 is the strike substate and +0x5c the strike or cast target, which death leaves as they were.

**Amended.** [EXP-2408 Q2](../experiments/EXP-2408-runs-2d/EXP-2408.md#q2). EN, Medium for continued list membership. In game0045 IDs 23–28 and 39–42 occupy the three queried clusters as corpses. IDs 29–31, 35–37 and 43–46 remain in groups. All twenty are group members in game0044. Neither snapshot specifies two minutes of movement or camera visibility.

### R2-SESSION-342

The census pairs records of one kind by record ID, and by sorted record ID
when the ID sets do not intersect: the records of game0001 are paired with
game0044's by sorted record ID for all three kinds. It lists every walk field whose bytes differ
(census.tsv, census-summary.tsv):

| From, to | Bat_Sonic.4 | Squirrel | Foot_Animated |
|---|---|---|---|
| game0042, game0044 | 9 | 7 | 7 |
| game0044, game0045 | 3 | 14 | 14 |
| game0043, game0046 | 9 | 6 | 6 |
| game0001, game0044 | 20 | 15 | 15 |
| game0029, game0043 | 1 | 1 | 1 |

Between game0043 and game0046 the squirrel and Foot_Animated records
differ only in the archive keys (savedSelf, owner +0x14, +0x40), position
raw12, health (-1 in each of the 16) and the command block. The four bats
change the same keys, the position block and the command block, and also
+0x138 (1 record) and +0x1c0 (1 record); no bat health changes. Between
game0044 and game0045 the bats change +0x138, a book tag and pointer
+0x1c0 only; among their 14 changed fields the killed records change +0x13c, +0x40, +0x50, +0x54,
+0x58, +0x5c and health. Against game0001, every game0044 creature record
differs in +0x136 (1 in game0001, 0), the name +0x80 (empty, the template
name), bag +0x1c (32767, 0) and the command block; Squirrel and
Foot_Animated also in the book (absent in game0001, present with size 1);
the bats also in the +0x74 item (word +0xe 0 and owner 0 in game0001, 33
and the key of the Player at list position 4, id 5, in game0044). Between game0029 and game0043 only the command
block differs, in all 20 records.

The census supports these lines: game0046 from game0043 (equal fields
apart from keys, one corpse-ageing step and command blocks); game0044 and
game0045 from the game0042 line, game0045 after game0044 in play (the
Againrom-only values above are kept and the live Foot_Animated keep their cells).

**Confidence.** High for the field census over the walked fields. Medium
for the lines of descent: the owner did not name the loaded files, and the
census compares only the files named.

**Evidence.** [EXP-2116](../experiments/EXP-2116-rom2-mice-revival/RESULTS.md).

## Mission-10 group leash and command fields in original saves

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-343 | Five original ROM2 mission-10 saves store mode 18 in all 60 nonhero group records, +0x2d = +0x38 + 3..5 when +0x30 = 1 (33), and cmd +0x16 = 65500 in all 150 unit records; game0006 group 6 reads as in pursuit. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-2118](../experiments/EXP-2118-rom2-aggro/RESULTS.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-343

The population is game0001, game0004, game0005, game0006 and game9999 of
the first original-made folder, each verified against its manifest
(SHA256 in the experiment's save-inputs.tsv); the eleven other saves of
both folders are not mission 10. Each holds 13 groups and 30 member
records. The fields are in the Group programme record (80 bytes,
R2-ENGINE-823) and the Unit command block (184 bytes).

Group record:

- +0x20: 18 in the 12 nonhero groups of every file; the hero group stores 3,
  and 4 in game0006.
- +0x28 equals the truncated mean of the members' cells in all 33 records
  with +0x30 = 1 and in 19 of 32 with +0x30 = 0. The 13 others all have
  +0x30 = 0: the hero group stores 0 (4 files), group 5 stores the mean plus
  one cell in x and in y (5 files), and four groups of game9999 store the
  mean plus one cell (group 4 in x and y, groups 6, 12 and 14 in x). The
  writer of +0x28 at load is not read.
- +0x38 is 10, 11, 12, 15 or 20. +0x30 = 1 with +0x2d - +0x38 = 3 (12
  records), 4 (8) or 5 (13); +0x30 = 0 with +0x2d = +0x38 (27), among them
  every group of game9999 (R2-ENGINE-843).
- +0x45 = 0 for groups 3 (Ogre), 5, 8 and 11 (Troll) in four files and for
  groups 3, 5 and 11 in game0006 (R2-ENGINE-848 for the names).
- +0x34 equals the head second DWORD minus 1 for the groups active since
  the first tick: 0 at 1 (game0004), 16 at 17 (game0005), 140 at 141
  (game0006); game0001 stores 0 at 0, and group 8 of game0006 stores 57.

Command block: +0x16 is 65500 in all 150 records (R2-ENGINE-846). In
game0006 group 6 holds two members with cmd +0x20 equal to one saved
pointer, cmd +8 = 5 and 1; one member and one dead-list record store
+0x54 = 1, +0x58 = 10517, the cell (21, 41) of the hero, and +0x94 equal to
that pointer (R2-ENGINE-845). Their +0x98 are 2178 and 2236 at head second
141; the head first DWORD is 2257. The hero's block also stores +0x54 = 1,
+0x58 = 10518, +0x94 = 347557800, +0x98 = 2233 and +0x9c = 10507.

**Confidence.** High for the measured bytes, hashes and counts. Medium for
the clock relation: that the head second DWORD is the server word +0 is
R2-SESSION-284, and that the head first DWORD is server dword +4 is a
reading of the two +0x98 values. Medium for the pursuit reading of game0006
(the saved pointer is not resolved to the hero).

**Unknown.** None of these five saves holds a new stamp at +0x16 or a creature walking back
after a lost pursuit, and the seconds per head-second step are not
measured.

**Amended.** EN guard saves its command post and prior stamp. A failed out-of-range pursuit can copy Session +0 to command +16. Return planning depends on saved phase and age. [Static case 32](../experiments/EXP-2407-runs-2c/EXP-2407.md#q32) (Medium).

**Evidence.** [EXP-2118](../experiments/EXP-2118-rom2-aggro/RESULTS.md)

**Amended.** R2-ENGINE-5851: the writer of +0x28 in groups with +0x30 = 0 is the compile's mean of fine positions, which gives the one cell more.

## Mission-10 structure keys in original, other-program and resaved files

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-344 | Five original ROM2 mission-10 saves store each Building and Pointer base +4 = type-4 ID + 0x6000 (Pointer 24618); game1000, game1236 and their original resaves game0049, game0048 store 2..17 (Pointer 17). | High | ✔ promoted (branch candidate) | [EXP-2120](../experiments/EXP-2120-rom2-sign-text/RESULTS.md) |

### R2-SESSION-344

Population: game0001, game0004, game0005, game0006 and game9999 of the
first original-made folder; game0004 (the same SHA256), game0048,
game0049, game1000 and game1236 of the sign-resave folder. Each file was
verified against its folder's manifest and decoded to its end by the
structural walk (SHA256 values in the experiment's inputs.tsv). Each holds
16 structures: 15 Building records and the Pointer as record 15.

| Field | Five original files | game1000, game1236 | game0048, game0049 |
|---|---|---|---|
| base +4 | +8 + 0x6000 for all 16 (24577..24618) | 2..17 in record order | 2..17 in record order |
| base +8 | 1,2,3,4,6,10,11,12,25..31,42 | same | same |
| Pointer base +0x0c | 205 (game0001), 43792 | 0 | 0 |
| Pointer base +0x14 | nonzero | 0 | 0 |
| Pointer base +0x18 | 0 | 2 | 0 |
| Pointer +0x0e, +0x40, +0x60, +0x6c | 74, 74, 1, 24 | same | same |

- The base +8 list equals the type-4 IDs of the EN `10.alm` records in order.
- Field-by-field against game0004 (same field path; paths shift where record
  counts differ): game1000 differs in 827 of 3221 fields and holds a value
  found in none of the five original files in 643; game1236 710 of 3327 and
  632; game0048 728 of 3340 and 659; game0049 838 of 3234 and 666. The counts
  are field-path matches; the share caused by path shift is not measured, and
  they say nothing about which fields the game reads.
- Unit records keyed +8 = 32 and 36 occur once in every file of the
  population.
- The current availability record of every file is (1, 10).

**Confidence.** High for the measured values, hashes and counts. The field
meanings of +4 and +8 are R2-ENGINE-857's reading.

**Evidence.** [EXP-2120](../experiments/EXP-2120-rom2-sign-text/RESULTS.md)

## Objective slots in original saves

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-348 | In the 16 original-made ROM2 saves of 2026-10-30 bank slots 752..767 are 0 except 754: 1 in four mission-10 and one mission-20 and mission-30 save each, 3 in game0010 (mission 20); towns and game9999 hold 0. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2125](../experiments/EXP-2125-rom2-quest-machine/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-348

Folders `rom2-gog-original` (9 files) and `rom2-gog-original-2` (7), each file matched to
its MANIFEST SHA256 and parsed by the EXP-2023 envelope reader. Slot 754 = 1 in game0001,
0004, 0005, 0006 (current record 1/10), game0009 (1/20) and game0012 (1/30); 754 = 3 in
game0010 (1/20). Every other file, the town saves (2/1, 2/2) and both game9999 (1/10,
1/30), holds 0 in 752..767. Slot 768 holds 10, 20 or 30 as the table shows.

LOAD restores the bank raw (R2-SESSION-031) and rebuilds the text cache (R2-ENGINE-890).
The client EnterLocation cell has one store and three call sites (R2-ENGINE-896); none lies
in the mission entry or the LOAD route read here, so LOAD keeps 752..767.

**Confidence.** High for the values. Medium that LOAD never clears the slots: the three
call sites' containing routines are unread.

**Unknown.** Their callers. A run settles it: load game0010 and confirm slot 754 = 3 after
the load and in the window (frame 1 on row 2).

**Evidence.** [EXP-2125](../experiments/EXP-2125-rom2-quest-machine/RESULTS.md)

**Amended.** R2-SESSION-890: the three EN call sites are the mission-end arm `L2.01920` and the map frame routine's `L2.01918` and `L2.01919`, outside the LOAD route read; the LOAD callees `L2.01829` and `L2.01830` stay unread, so the grade stands.

**Amended.** [EXP-2408 Q5](../experiments/EXP-2408-runs-2d/EXP-2408.md#q5). EN game0010, Medium assuming successful catalogue rebuild and ordinary victory. LOAD gives 754=3, 772=0, current and sole available mission 20. Departure removes 20 and clears current. Town 2 is added, mission 21 only if 772 has become nonzero. Entering town 2 clears 754 and leaves 772 unchanged.

## Necromancer weapon Spells and books in saves

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-350 | game1200.sav holds 3 living ROM2 necromancer Units (rows 178, 178, 180) with +0x4c 2, staff Spell Drain Life and 28-slot books; the 4 original-made ones (two each in original2 game0012, game9999) store the same with +0x4c 14 or 6. | High / Medium | ✔ promoted (branch candidate) | [EXP-2126](../experiments/EXP-2126-rom2-necro-load/RESULTS.md) |
| R2-SESSION-351 | In four original ROM2 resaves (game0038..game0041) all 64 squirrel and Foot_Animated Units keep the Againrom-written size-1 book and +0x4c 0, and all 16 bats a size-15 book and +0x4c 18; every one stores mana max 0. | High / Medium | ✔ promoted (branch candidate) | [EXP-2126](../experiments/EXP-2126-rom2-necro-load/RESULTS.md), [EXP-2116](../experiments/EXP-2116-rom2-mice-revival/RESULTS.md) |

### R2-SESSION-350

Population: the 17 files of `out/saves/save-inputs.tsv` (full SHA256 each): `game1200` of
2026-11-05 `rom2-necro-quicksave` (Againrom-written), 9 files of 2026-10-30 `rom2-gog-original`
and 7 of `rom2-gog-original-2` (original-written). 8 records (the 3 living `game1200` necromancers, `dead.33` and the 4 original-made ones) store type +0xe = 99, the typeID of
every Units row whose name contains Necro; all are class Unit with +0xc 178, 179 or 180 (Necro_Male1,
Necro_Female1, Necro_Leader1; `out/data-en/rows-en-units.tsv`).

`game1200` (`out/saves/units.tsv`, `unit-spells.tsv`, owner `players.3`, named Necromancers,
+0x2c = 1 in `players.tsv`):

| Record | Row | +0x4c | Mana | Weapon Spell at | Book at, size | Book IDs |
|---|---|---:|---|---:|---|---|
| group.0.members.0 | 178 | 2 | 0/150 | 34073 | 34168, 28 | 1, 26, 27 |
| group.0.members.1 | 178 | 2 | 2/150 | 34993 | 35088, 28 | 1, 26, 27 |
| group.5.members.0 | 180 | 2 | 200/200 | 36413 | 36510, 28 | 1, 10, 26, 27 |

Each weapon is Weapons row 13 (Staff) with +0xe 33, +0x14 the Player key and one Effect; its Spell
stores id 26, range 7, defensive 0, cost 20 (Spells row 26 Drain Life, cost 20). Book +0x18 is 0.
`dead.33` (row 179) stores +0x4c 2, no weapon and a size-1 book.

Original-made: rows 178 at `players.3.group.0.members.6` and `players.3.group.1.members.3` of
`original2/game0012` and `game9999` (Player 3 Necromancers, +0x2c = 1) store +0x4c 14, 6, 6, 6,
mana 150/150, the same Spell and Effect, weapon +0xe 0 and +0x14 0, book +0x18 263 or 3, book IDs
1, 26, 27 with ranges 7, 7, 0 (`game1200`: 8, 8, 0), +0x134/+0x135 6/8 (`game1200`: 8/4) and an
empty name.

Over the populations every original record with a weapon Spell has bit 4 (12 Human in original1,
7 Human and 4 Unit in original2); in `game1200` the 3 necromancers are the only class-Unit records with one
(39 class-Unit records and 20 Human records in `game1200`; original1 holds 140 Unit and 14 Human, original2 190 Unit and 152 Human records) and none has bit 4.

**Confidence.** High for the stored values and counts. Medium for the necromancer identity, which
rests on +0xc and +0xe as Units row and typeID (serverID +0x14c equals the row's v55: 691, 691,
693). The difference list covers the `units.tsv` columns only.

**Evidence.** [EXP-2126](../experiments/EXP-2126-rom2-necro-load/RESULTS.md)

### R2-SESSION-351

Recount of EXP-2116 `out/creatures.tsv` (the population of R2-SESSION-342): per resave, 6 records
of Units row 109 and 10 of row 114 store +0x4c 0, a book with size 1 and no reference, and 4 of row
97 store +0x4c 18 and a size-15 book. The original-made files of that population (original1) store
no book in their 80 row-109 and row-114 records and the same size-15 bat books with +0x4c 18. All
records store +0x9c = 0.

**Confidence.** High for the counts. Medium that the original's LOAD and play keep a stored book in
general: one map, one creature set. Because +0x9c is 0, the +0x9c-gated bit-4 setters of
R2-ENGINE-905 are not tested by this population.

**Evidence.** [EXP-2126](../experiments/EXP-2126-rom2-necro-load/RESULTS.md), [EXP-2116](../experiments/EXP-2116-rom2-mice-revival/RESULTS.md)

## Saved unit names in original saves

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-352 | In the 16 original-made ROM2 saves of 2026-10-30 all 150 non-hero Humans store an empty +0x80 name, among them 6 headman records (3 placements) and 2 word-1 hire records (no other hire ID); the 16 heroes (word 21) store 5 or 9 bytes. | High | ● active (branch candidate) | [EXP-2127](../experiments/EXP-2127-rom2-names-voices/RESULTS.md) |

### R2-SESSION-352

The two folders `rom2-gog-original` (9 files) and `rom2-gog-original-2` (7
files) were read after each file matched its folder's MANIFEST SHA256, through
the committed EXP-2076 save reader: the counted string at +0x80 and the low 16
bits of the packed u32 holding +0x14c, the fields R2-SESSION-101 reads. 166
Humans (`-2` marks
the second folder):

| +0x14c | Humans | +0x80 bytes | Files |
|---|---|---|---|
| 21 | 16 | 5 in 2 (equal to EN `npcnames.txt` line 20), 9 in 14 | one in each file |
| 1 | 2 | 0 | `-2` game0012, game9999 |
| 22 | 3 | 0 | `-2` game0012, game9998, game9999 |
| 2112 | 6 | 0 | `-2` game0009, game0010 (mission 20), game0012, game9999 (mission 30) |
| 2000, 2001, 2100, 2101, 2103, 2108..2111, 2113, 2114, 2117 | 139 | 0 | as listed in `evidence/summary.txt` |

The 6 headman records are 3 map placements (map:record 20:12, 30:5, 30:13)
in 4 files (`game0009`, `game0010`, `game0012`, `game9999`); `game0010` holds
the mission-20 headman again at a moved position. The 2 word-1 records, one in
each of `game0012` and `game9999`, stand at different positions (14,14 and
13,13), so they are probably one hire at two moments, not two units. Word 1 is
the only hire ID saved. "Non-hero" means word other than 21; the 3 word-22
records are a companion with an empty name. The saved +0x80 is the server unit
string by R2-SESSION-101, the premise of R2-ENGINE-910 and R2-ENGINE-912.

**Confidence.** High for these 16 files.

**Evidence.** [EXP-2127](../experiments/EXP-2127-rom2-names-voices/RESULTS.md), questions 1 to 3;
`evidence/summary.txt`, `derived/saves/*.tsv`.

## Saved attack order without a target

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-356 | game0057.sav (dragonout, mission 30) holds 1 of 107 Unit and Human records with order +0x50 3 and command +0xc 0: Human "Igles" in players.0.group.176 (mode 0, +0x45 1); none of 496 in 16 original-made saves holds order 3. | High / Medium | ● active (amended, branch candidate) | [EXP-2130](../experiments/EXP-2130-rom2-dragonout-crash/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-356

`game0057.sav` (SHA256
a22236d1fb401339d9bad05bb2d666393eade8656e8749719e0757b69f567369, matched
to its manifest) decodes to 165738 bytes and the EXP-2026 stream
programmes parse all of it into 1258 objects. Its 107 Unit and Human
records hold order +0x50 16 (65, in no group), 11 (37), 10 (4) and 3 (1);
all 107 store command +0xc = 0. The order-3 record is
`players.0.group.176.members.0`, a Human named "Igles", row +0xc 30, type
+0xe 33, owner +0x14 equal to player 0's saved address; player 0 +0x2c is
0. Order 3 is at decoded offset 22342 (physical 8562..8565). The command
block starts at decoded 22152: +8 = 0, +9 = 0, +0xc = 0, +0x14 = 0 (the
codec produces them from a repeat of physical bytes 8525 and 8526), and
dwords +0x10, +0x18, +0x20, +0x28, +0x30 and +0x68 are 0; state +0x54 is
3. Group 176 has mode [+0x3c]+0x20 = 0 and +0x45 = 1; it is one of 5
mode-0 groups with members, the other four holding one order-10 Peasant
each. The save also holds 182 groups of mode 255 with +0x45 = 1, none with
members.

The 16 saves of `rom2-gog-original` (9) and `rom2-gog-original-2` (7)
hold 496 Unit and Human records and no order 3. The records of row 30 and
type 33 in `-2` `game0012`, `game9999` (mission 30) and `game9998`
(mission 0) hold order 12, state 0, command +0xc 0, in a group of mode 3,
with an empty stored name.

**Confidence.** High for the stored values and counts in these 17 files.
Medium that the record is the unit of the dump (joined by elimination: the
dump holds no heap; elimination over the order-3 route only, the other ten
callers of L2.03461 are unread) and that the original row-30 type-33 records are the
same hero (row and type only).

**Evidence.** [EXP-2130](../experiments/EXP-2130-rom2-dragonout-crash/RESULTS.md),
questions 4 and 5; `out/units.tsv`, `out/groups.tsv`, `out/census.tsv`,
`out/failing-record.tsv`, `out/comparison.tsv`.

**Amended.** [EXP-2408 Q6](../experiments/EXP-2408-runs-2d/EXP-2408.md#q6). EN, High for order 3 and a null target in the captured planner call at L2.05580. Medium for the unit identity (Igles, row 30) by the unique matching candidate. The captured unit address has no heap record and a changed order before dispatch is possible.

## Unit keys in original saves

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-360 | In the 16 original-made ROM2 saves of 2026-10-30, 475 of 496 Unit and Human records store +4 = +8 + 0x6000 (all of players.1..7 and the dead list); the 21 of players.0, the hero's player, store 1, 2 or 3. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-2133](../experiments/EXP-2133-rom2-client-unit-key/RESULTS.md) |

### R2-SESSION-360

Population: the nine saves of the first original folder and the seven of
the second, each matched to its folder's `MANIFEST.sha256` by full SHA256
(hashes in the experiment's `save-inputs.tsv`), read by the EXP-2126 SAV walk
with the EXP-2026 stream programmes. Missions: 0 (game0000, game0002,
game0003, game9998 of the first; game0008, game0011, game9998 of the
second), 10, 20 and 30.

- 496 Unit and Human records: 493 under `players.N` and 3 in the dead list
  (game0006 dead.0 +4 24597 with +8 21; game0010 dead.0 24616 / 40 and dead.1
  24618 / 42).
- 475 records store +4 = +8 + 0x6000, +4 of 0x6000 or more: every record of
  players.1..7 (472) and the 3 dead-list records.
- 21 records belong to players.0, whose +0x38 equals the hero's saved self
  key in all 16 saves, and store +4 below 0x6000: the hero +4 = 1 in all 16
  saves; +4 = 2 (class +0xe 33, +8 0) in game0012, game9998 and game9999 of
  the second folder; +4 = 3 (class +0xe 15, +8 58) in game0012 and game9999
  of the second folder. None of players.0 stores a key of 0x6000 or more.
- WORD +0x18 is 2 in all 496 records; players.0 stores WORD +0x30 = 2 and
  players.1..7 store 0.

So the population holds no unit of the hero's player with a map key; that it
holds no map-built unit of that player is Medium: by R2-ENGINE-950 such a unit
would store +4 = +8 + 0x6000, and that LOAD keeps +4 is Medium there.

**Confidence.** High for the reproduced SAV values and ALM counts. The link between the two numbering systems is Medium.

**Unknown.** Player mapping under alternate campaign ownership and the effect on later spawns.

**Evidence.** [EXP-2133](../experiments/EXP-2133-rom2-client-unit-key/RESULTS.md)

**Amended.** Missions 10, 20 and 30 in both editions have 29, 41 and 124 type-6 entries, and none has owner 1 (High). Identifying the hero's player as owner 1 by campaign numbering is Medium. On that premise no placement passes as that player. Later spawns are outside the count. [EXP-2404 Q13](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q13).

## Route-failure fields in original saves

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-346 | Five original ROM2 mission-10 saves store cmd +0x16 = 65500, +0x9e = 0 and +0xa0 = 0 in all 150 command blocks and +0x9c nonzero only in the 3 with +0x54 = 1; no block holds a stamp or a case-5 walk. | High / Medium | ● active (branch candidate) | [EXP-2122](../experiments/EXP-2122-rom2-no-route/RESULTS.md) |

### R2-SESSION-346

The population and manifest check are R2-SESSION-343's (SHA256 in the
experiment's `save-inputs.tsv`), read again by the EXP-2118 save reader (original1's `README.md` is absent,
`save-population.tsv`; the manifest was read and every save hash is in
`save-inputs.tsv`): 150 unit records, all mission 10. +0x16 = 65500 (150), +0x9e = 0 (150), +0xa0
= 0 (150), +0x54 = 1 and +0x9c nonzero together (3). Cmd +8: 11 (82), 0 (61), 8
(3), 1 (2), 6 (1), 5 (1). The one cmd +8 = 5 block (`game0006`,
`players.2.group.3.members.1`, group 6, mode 18, target set) has +0x16 =
65500: a mode-18 attacker without a stamp, the single saved case the stamp's
condition could apply to; whether its substitute was in range or the goal
reachable is not known.

**Confidence.** High for the values as generated; the table was not
reproduced (the reproduction stopped at the scan limit before the saves), and
+0x16 = 65500 agrees with R2-SESSION-343. Medium for the state reading
(R2-ENGINE-873, R2-ENGINE-876).

**Unknown.** The movement block (+0x1c0: +0x98, +9, +0x76, +0x7c) is not in
the save reader.

**Evidence.** [EXP-2122](../experiments/EXP-2122-rom2-no-route/RESULTS.md)

## Human saved modifier attack bytes

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-358 | ROM2 EN Human LOAD transfers the modifier block at +0xd4 before held items. No second equip in that transfer or key repair. Medium for the first tick because indirect updates remain open. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2132](../experiments/EXP-2132-rom2-weapon-effect-base/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-358

The brief's UD4 denotes the raw 64-byte block at Human +0xd4. Block +0x12/+0x13 is word Human +0xe6, block +0x20 is byte +0xf4, block +0x21 is byte +0xf5. These are modifier fields, distinct from the saved live attack block at +0xa6. R2-ENGINE-947 and R2-ENGINE-946 establish the listed equip and Effect-49 writes; the tag-49 arm itself changes base only. These coordinates are arithmetic on the raw 64-byte transfer at +0xd4 (R2-ENGINE-209 step 4); the SAVE/LOAD body does not address fields inside the block, and the fold reads block +0x12 as the attack block.

RU Unit SAVE/LOAD L2.01161 calls block transfer L2.04278 on +0xd4 at L2.05668, before held +0x74/+0x78. The helper is listed in stage01 and selects 64-byte raw write/read by archive direction. This reuses R2-ENGINE-209's RU archive-transfer authority. EN L2.01090 calls its matching helper L2.01094; its block transfer is listed in stage02. The Weapon's own raw attack blocks are transferred by RU L2.01178 / EN L2.05355, not rebuilt by a direct fill/equip call in those local bodies.

Conditional on the ordinary equip route completing and no later writer, saved modifier base is its pre-existing contribution plus Weapon base plus every delivered generic operand of the Weapon's tag-13, tag-43 and tag-49 children, modulo 256. Delivered tag 49 alone adds nothing to modifier to-hit or spread. SAVE reads the current block at that call site; it does not derive it from Weapon data there.

**Confidence.** High for coordinates, RU raw transfer and local ordering, using complete prior archive authority plus the newly committed local listings. Medium for the complete equipment-to-SAV result and EN archive semantics through masked helpers. Unknown for whole-session last-writer and LOAD continuation: object-reference reconstruction, Item/Effect LOAD, Human postload and later updates are unread. No original save with the questioned child was measured.

**Unknown.** Whether a complete cold LOAD later changes or reapplies these values. Read the reconstruction/postload chain and compare a controlled original-made save before/after cold LOAD, one update, unequip and resave; the exact case is specified in the evidence experiment.

**Evidence.** [EXP-2132](../experiments/EXP-2132-rom2-weapon-effect-base/RESULTS.md), stage01 RU block transfer, stage02 EN block transfer and Unit bodies, stage04 Weapon bodies; R2-ENGINE-208/209/210 retain their existing grades.

**Amended.** R2-ENGINE-5883: for a creature LOAD ends with the bytes as saved; no equip, fold or recode follows (Medium).

**Amended.** [EXP-2408 Q28](../experiments/EXP-2408-runs-2d/EXP-2408.md#q28). EN, Medium for the first update. LOAD and key repair restore the already modified block without another equip. A later recompute can fold those modifiers into live statistics. It does not by itself add a second weapon to the modifier block. The ordinary tick has no demonstrated unconditional re-equip.

## Saved facing and the Restart save

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-362 | In a ROM2 SAV the Unit programme's raw 180 block is the movement block at +0x1c0: byte 0 the facing, byte 1 the heading, read back by LOAD; 355 of 356 Unit/Human records in five original saves hold them equal. | High / Medium | ✔ promoted (branch candidate) | [EXP-2135](../experiments/EXP-2135-rom2-start-facing/RESULTS.md) |
| R2-SESSION-363 | ROM2 START MISSION draws new facings and Restart keeps the stored ones: a Restart save holds 124 non-party facings in 64..192, equal to heading; its 3 party Humans hold 0; two mission-10 saves share 2 of 30. | Medium | ● active (amended, branch candidate) | [EXP-2135](../experiments/EXP-2135-rom2-start-facing/RESULTS.md) |

### R2-SESSION-362

The RU Unit serializer `L2.01161` calls the block serializer `L2.04279` at `L2.05791` with
`ecx = [unit+0x1c0]`. That body moves 0xb4 bytes from block +0 through `L2.00547` or `L2.00548`,
chosen by `R2.0017`. The block is the fifth raw block of the Unit programme (R2-ENGINE-209).
Byte 0 is the byte initialization sets to 0x40 + draw and byte 1 its copy (R2-ENGINE-959). The EN
block serializer `L2.05787` equals RU after masking (R2-ENGINE-962). The post-LOAD fixup
`L2.03194` remaps block +0x7c only.

Census of the original saves of 2026-10-30 with a complete structural walk (records, facing in
64..192, facing equal to heading):

| Save | Mission | Records | 64..192 | Equal |
|---|---:|---:|---:|---:|
| set 2 game9999 | 30 | 127 | 124 | 127 |
| set 2 game0009 | 20 | 42 | 40 | 41 |
| set 2 game0012 | 30 | 127 | 118 | 127 |
| set 1 game9999 | 10 | 30 | 29 | 30 |
| set 1 game0001 | 10 | 30 | 29 | 30 |

Aggregate counts derived from the existing committed census: all 356 records hold block byte
+8 = 5, the constructor's value; +5 is 0x41 in 291, 0x44 in 27 and 0x82 in 38. These values
are retained only as aggregate counts; the per-record columns were removed without rereading saves.

**Confidence.** High for the RU block transfer and the census values. Medium for EN, whose Unit
serializer call site is unread, and for a loaded unit keeping the stored bytes: post-LOAD writers
other than the fixup are unread.

**Unknown.** Post-LOAD writers of +0 and +1.

**Evidence.** EXP-2135 stage05 RU Unit serializer, stage01 block serializer, `out/saves`.

### R2-SESSION-363

RU mission entry R2.0023 calls map caller L2.00112 at L2.05792 only when argument 0 and app +0x638 != 0; a nonzero argument or zero app +0x638 skips it.
The map caller seeds and builds (R2-ENGINE-960); the nonzero-argument branch is at `L2.05793`. The LOAD
tail calls mission entry with argument 1 (R2-ENGINE-411, R2-ENGINE-613), and after the map loads
mission entry posts the 0x442 autosave to `game9999.sav` (R2-ENGINE-411, R2-ENGINE-271), the
"Restart last mission" entry (R2-ENGINE-571).

Set 2 `game9999.sav` (mission 30, labelled the Restart save by its README): the 76 Units and 48
Humans outside player 0 hold facings 64..192 with 88 distinct values, each equal to its heading;
player 0's three Humans (ids 1..3) hold 0 and 0. Set 1 `game9999.sav` (mission 10): 29 records
outside player 0 in 70..191, player 0's Human 0. By id, set 2 `game0012.sav` (the same mission,
later) keeps 109 of 127 facings of set 2 `game9999.sav`; set 1 `game0001.sav` (mission 10) shares
2 of 30 with set 1 `game9999.sav`. R2-ENGINE-411 makes hero reuse a conditional Medium inference. Whether each player-0 Human bypasses this builder, and what writes its observed 0, remain Unknown.

**Confidence.** Medium: no runtime was observed; the provenance of the saves is the README's; the
ticks between the build and the autosave are unread; a mission-10 save pair that differs in 28 of
30 facings agrees with a new seeded draw per start but does not show which starts made them.

**Unknown.** The writer of player 0's facing 0; whether a tick before the autosave turns a unit.
An original run settles both: START MISSION of mission 30, then Restart; at tick 0 of each,
record every Unit and Human id, owner and bytes `[+0x1c0]+0` and `+1`.

**Evidence.** EXP-2135 stage05 RU mission entry, `out/saves`.

**Amended.** R2-ENGINE-5348: the party's facing 0 comes from the new movement block that placement builds.

**Amended.** RU Start Mission takes a local tick before posting the entry save. Idle states predict unchanged headings. Restart loads the prior save and posts no new entry save. Medium for this extension. [EXP-2409 Q39](../experiments/EXP-2409-runs-2e/EXP-2409.md#q39) gives the conditions and remaining limits.

## Saved Unit template row 0

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-374 | One supplied mission-110 save stores Unit +0xc 0 in 22 of 260 Unit records, all in players.1.group.3; 16 original-made saves store it in 0 of 330 Units and 0 of 166 Humans. Which record faulted is Unknown. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2145](../experiments/EXP-2145-rom2-iglezwaits-crash/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-375 | EN and RU ROM2 world.res are byte-identical with equal Units and Humans rows; the windows read of the EN dump hold the table counts 242 and 290, not the rows, so which data the process held is Medium. | High / Medium | ● active (amended, branch candidate) | [EXP-2145](../experiments/EXP-2145-rom2-iglezwaits-crash/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-374

Scope: `iglezwaits.sav`, decoded 383,804 bytes, walked to the end with no frontier, mission 110, plus 16 original-made saves named by SHA256 in the experiment; of the 16, 7 hold no Unit record and the 330 Units lie in 9 files of missions 10, 20 and 30.

22 Unit records store word +0xc 0, packed word +0x14c 0 and an empty +0x80 name. They are `players.1.group.3` members 0..20 and 23. Their +0xe is 92 for 13 records, 96 for 7, 98 for 1 and 26 for 1. Their IDs +4 run 24728..24774.

Members 21, 22 and 24 of that group store rows 156, 156 and 26.

In the 16 original-made saves all 330 Unit and 166 Human records store a row with values; the rows run 26..264.

No record of the 17 files stores a row without values (61 Units rows and 5 Humans rows) or a row outside the table.

**Confidence.** High for the stored values in the 17 files. Medium as a statement about original writers, since the population is 16 saves. Unknown which of the 22 records faulted. The empty +0x80 does not separate the 22 from original Units: all 330 original Units also store it empty.

**Unknown.** Which unit faulted: the owner test at `L2.06000` and the order of the unit registry at `[L2.00325]` depend on runtime memory that the dump does not hold.

**Evidence.** EXP-2145 RESULTS.md questions 4 and 5; evidence/generated/units.tsv, census.json.

**Amended.** [EXP-2408 Q4](../experiments/EXP-2408-runs-2d/EXP-2408.md#q4). EN, Medium for Units row 0 under the ordinary initializer (R2-ENGINE-1013). The fault proves a null inner array for a non-owner update. It does not encode the row number or choose one of the 22 candidates. Counts 242 and 290 cannot resolve the missing heap.

### R2-SESSION-375

Scope: `world.res` of the EN and RU roots; one EN crash dump.

Both `world.res` have SHA256 `863b15ce6a304263d9ed97ca14426db42e07825b91165b39d5adf4054d9dd8a9`, 160,108 bytes. Their `data/data.bin` has SHA256 `aa9952354f1cbc4329528dff49ed4a6d9c875877b3ce22fe2a1c48b12d3b84d6`, 149,971 bytes. Units and Humans rows and values are equal.

The windows read of the dump's memory hold module .data with collection `L2.00146` count 242 and `L2.00148` count 290, not the table contents.

**Confidence.** High for the equal archives and rows. Medium that the process used those tables, since a loose `Data.bin`, `patch.res` and the 110 map files of both roots were not examined and the dump names no opened file.

**Unknown.** What a full-memory dump of the same load would show for the unit header and row. What those files would change.

**Evidence.** EXP-2145 RESULTS.md question 6; evidence/generated/census.json, memory.json.

**Amended.** [EXP-2408 Q4](../experiments/EXP-2408-runs-2d/EXP-2408.md#q4). EN, Medium for Units row 0 under the ordinary initializer (R2-ENGINE-1013). The fault proves a null inner array for a non-owner update. It does not encode the row number or choose one of the 22 candidates. Counts 242 and 290 cannot resolve the missing heap.

## Repeated-victim history across SAV

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-410 | The read RU/EN Unit SAV bodies have no explicit +0x1a8 history transfer or reset; fresh-constructor LOAD is predicted empty, with callee and runtime effects unclosed. | Medium | ● active (amended) | [EXP-2158](../experiments/EXP-2158-rom2-victim-list-life/), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-411 | Recursive .sav pathname enumeration finds no file in the two named ROM2 install roots; no shipped-save byte witness for repeated-victim history is available there. | High / Unknown | ● active | [EXP-2158](../experiments/EXP-2158-rom2-victim-list-life/) |

### R2-SESSION-410

RU Unit transfer `L2.01161` reaches `ret 4` at `L2.06467`; EN `L2.01090` has the matching three-window instruction sequence after address masking. The store and load branches and their join are covered without gaps. The base transfer is RU `L2.01164` / EN `L2.03196`; the portions belonging to that base are also read. Extra instructions after its return are not claimed equal.

The outer order agrees with R2-ENGINE-209: base; references +0x20; counted word lists +0x1c8/+0x1e4; raw-block helper calls at +0xa6, +0xbe, +0x114, +0xd4; pointee blocks +0x1c0/+0x1c4; scalars, Item references, name, more scalars, packed kind/flags, inventory/book gates, four dwords and one byte. The six widths 24,22,24,64,180,184 are inherited from R2-ENGINE-209 (High RU for its read programme; not re-read in the block helpers here). The listings show the dwords at +0x1c0 and +0x1c4 loaded as receivers of helper calls (RU `L2.06468`, `L2.06469`, `L2.06470`, `L2.06471`); the widths 180 and 184 and the raw-block reading are R2-ENGINE-209's (High for its load branch), and the helpers were not re-read here. On that basis the two blocks are separate pointees (Medium) and do not cover Unit+0x1a8. No listed direct operation passes the header at Unit+0x1a8 or its buffer for transfer, and there is no explicit count restore or clear.

No byte position or width for repeated-victim history can therefore be assigned in this programme. This is a bounded omission result, not a proof that no helper can transfer it. Unread callees include the raw-block/list/reference/archive helpers, the base's `L2.00338`, `L2.01168`, `L2.01169`, and the Unit virtual +0x30 call. Receiving no explicit array argument does not exclude global/alias access. EN/RU masking does not verify the objects behind masked addresses.

If a fresh Unit uses the constructors of R2-ENGINE-1173 and none of these callees changes history, SAVE leaves its live history alone and LOAD starts with an empty list; it does not restore the pre-save counts. RU initialization is read; EN initializer semantics remain Medium. Reusing an existing Unit instead of constructing a fresh one would leave its prior list under the same condition. Native LOAD completion and the next award remain Unknown.

**Confidence.** Medium for SAVE omission, LOAD omission, unchanged live history at SAVE and empty fresh LOAD in both roots. The outer bodies are read, but callee/global effects and the complete archive construction chain are unclosed. No SAV byte comparison or runtime LOAD was performed.

**Unknown.** Close the called transfer programmes and class constructors. Runtime check: obtain at least three qualifying same-kind awards with a hero, make a lawful original mission SAV, compare the live list before/after SAVE, cold-LOAD it, compare pointer/count/entries and the next same-kind award. Repeat EN/RU with a different-kind control and a companion. There is no predicted file offset to inspect until another transfer covering this storage is found.

**Amends.** R2-ENGINE-1157's load Unknown is narrowed to this Medium fresh-constructor prediction. R2-ENGINE-209's local transfer order is reused unchanged, without its stronger no-archive-argument absence inference.

**Evidence.** EXP-2158 `evidence/generated/win/{ru,en}-unit-transfer-{head,middle,tail}.lst`, `{ru,en}-base-transfer.lst`; paired transfer mask receipts; R2-ENGINE-1173 for construction.

**Amended.** [EXP-2408 Q13](../experiments/EXP-2408-runs-2d/EXP-2408.md#q13). EN, Medium. For unadjusted award X, a fresh cold LOAD predicts X. A hero continuing in the same instance across missions predicts integer 10X / 12 since the three calls leave count 2. A replacement hero with a new list gets X. The identity at next entry and indirect resets are unproved.

### R2-SESSION-411

The probe calls `Path.rglob('*.sav')` under only `gameversions/rom2-en` and `gameversions/rom2-ru`, on Windows, and emits zero file rows. It opens no save file and uses no owner save. Both roots exist (the executable was read from each); `*.sav` matched by pathname only, case-insensitive on Windows; archives and other extensions not searched. This is an inventory of those two directory trees, not of every possible lawful distribution or archive member. The original saves read by earlier claims (R2-SESSION-099 and the saves cited on `formats/rom2-sav/format.md`) are a separate population that this experiment did not re-examine for list bytes, so "a byte witness is Unknown" means no witness from the two roots, not no saved file anywhere.

**Confidence.** High for the zero pathname result over that population. Unknown for a shipped SAV byte witness and for native save/load behavior; R2-SESSION-410 gives no history byte interval to test.

**Unknown.** A lawful original-generated mission SAV from the controlled state specified by R2-SESSION-410, plus a closed transfer path that identifies candidate bytes, would permit a byte witness. The present inventory supplies neither. No original run is authorized in this experiment.

**Evidence.** EXP-2158 `evidence/generated/save-inventory.tsv`, `evidence/probe.py`, `evidence/frozen-plan.json`; `evidence/reproduction.tsv` records identical regeneration.

## Inn refresh and persistence: bounded static paths

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-366 | ROM2 Fire clears the copied bit and toggles kind1 selection; live actor deletion is not in that body. | High / Medium / Unknown | ✔ promoted | [EXP-2137](../experiments/EXP-2137-rom2-inn-unknowns/) |
| R2-SESSION-367 | A ROM2 client update can clear hire availability; a later SAVE transfers the current bank. | High / Medium | ✔ promoted (amended) | [EXP-2137](../experiments/EXP-2137-rom2-inn-unknowns/), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-368 | ROM2 raw bank restoration does not establish inn people or party on the first cold-LOAD frame. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-2137](../experiments/EXP-2137-rom2-inn-unknowns/), [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-366

Fire clears bit31 of the first matching copied option and calls TalkTo. Kind1 TalkTo toggles bank[511+ID], independently of bit31: a consistent selected value 1 becomes 0, but a preexisting 0 becomes 1. Kind2 has no bank-store arm. The local Fire and kind1 bodies do not delete an actor, change availability/town slots or write a disk save.

The mission-entry loop separately reads selection/availability, and ScenarioSave separately transfers the current bank. A selected hire's creator does not establish its final cell; the measured owner-placement body and R2-ENGINE-529/530/531/532 leave helper success, call order and final placement bounded.

**Confidence.** High for local Fire/toggle data flow in EN/RU. Medium for applying it after LOAD, conditioned on the restored page resolving that option; first-match collisions retain R2-ENGINE-498. Unknown for first-frame membership and the hire's final mission cell.

**Evidence.** EXP-2137 RESULTS.md question 9; out-first/*-hire-fire.txt; out-third/*-scenario-talkto.txt, *-entry-hires.txt, *-party-placement.txt; out-fourth/*-scenario-save-load.txt.

### R2-SESSION-367

The read client update EN L2.02689..L2.05812 / RU L2.02691..L2.05813 checks identity +0x1dc in 1..20 and state byte +0x184>1, then calls the bank setter with 531+ID and zero. The preceding signed +0x104 classification places values below -10 in state>1. R2-SESSION-195/198 retain their health/identity packet-delivery and campaign-mode qualifications.

The selected ScenarioSave transfers the current 4096-byte bank, which includes that slot. Death itself establishes no disk write. On a successful later SAVE after the setter and without an intervening writer, zero is the value transferred. Existing ordinary-departure algebra keeps zero availability zero; with it EnterInn emits no matching hire tail word (R2-ENGINE-748).

**Confidence.** High for guarded store and transfer instructions in both roots. Medium for death delivery, successful stream persistence, departure and next-visit composition. Intervening writers and received-update order remain open.

**Evidence.** EXP-2137 RESULTS.md question 10; out-fourth/*-death-update.txt and *-scenario-save-load.txt.

**Amends.** R2-SESSION-195's update/departure relation gains the explicit successful-later-SAVE boundary; its delivery Unknowns remain.

**Amended.** [EXP-2408 Q29](../experiments/EXP-2408-runs-2d/EXP-2408.md#q29). EN, Medium for the whole transition. At each health from -10 through 0 the update preserves hire availability. A selected eligible hire becomes 2 on ordinary departure and town LOAD keeps it, but the mission actor is detached. An already zero bank entry stays zero.

### R2-SESSION-368

ScenarioSave requests 4096 bytes from bank D2.00003; ScenarioLoad requests 4096 bytes into that same bank. Selection512..531, availability532..551 and town552..571 lie inside it, separately from serialized actors (R2-SESSION-031/158/196). These instructions were read in both roots and the selected range is byte-equal.

No save was newly opened. R2-SESSION-306's already-published rom2-gog-original-2 game0011/game9998 stored-value examples are reused for those files only. They are not a first-frame observation or proof of a particular completed-talk sequence.

**Confidence.** High for the selected raw transfer requests. Unknown for first-town-frame roster, selected seat, buttons, joined members and mutations after successful restoration. Cold LOAD and before-first-click observation would settle that boundary.

**Amends.** R2-SESSION-158's cold-LOAD Unknown remains; the distinction between a requested bank transfer, saved-value evaluation and delivered first frame is explicit.

**Amended.** EN town LOAD restores saved groups and hire flags separately. Stage 30 Kaarg offers 22, 2108 and 2110 plus eligible hires on inn entry. Mission creation uses selected available hires. [Static case 34](../experiments/EXP-2407-runs-2c/EXP-2407.md#q34) (Medium).

**Evidence.** EXP-2137 RESULTS.md question 8; out-fourth/*-scenario-save-load.txt; existing R2-SESSION-306 evidence at its own grade.

## Creature kill-grade block in files

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-416 | ROM2 `.a2c` section B is the client copy of the 2,560-byte kill-grade block at client +0x3f70: EN L2.07233 rewrites only B after each 0xb3 or 0xba receipt unless app +0x5d8 is 2; character creation zeroes it. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2170](../experiments/EXP-2170-rom2-creature-card/RESULTS.md) |
| R2-SESSION-417 | Across ROM2 SAVE and LOAD the kill grades travel only as the SAV Player body's raw 2,560 bytes of +0x44, restored raw; no found SAV transfer touches the client copy +0x3f70 that the card reads. | Medium | ✔ promoted (amended, branch candidate) | [EXP-2170](../experiments/EXP-2170-rom2-creature-card/RESULTS.md) |
| R2-SESSION-486 | EN ROM2 mission start R2.0026 (mode not 3) sends client message 0x04 (sender L2.03115); its server arm calls join L2.02723, which sends the Player's 0xba when it has a hero; a mission LOAD of a SAV runs it. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2200](../experiments/EXP-2200-rom2-creature-card/RESULTS.md) |

### R2-SESSION-416

EN L2.07233 (`en-a2c-L2.07233`), called by both receive arms of R2-ENGINE-1271, tests application
+0x5d8 and, unless it is 2, calls the `.a2c` writer L2.07265 with the file name, two zero
arguments, the client object (application +0xd0) +0x3f70 as the section-B pointer (argument 4) and
zeros for the other four; the writer keeps the sections it is not given (R2-SESSION-022), encodes B
with the run codec L2.03621 and writes tag 0x55555555. The full write L2.07266 passes the same
address in the same position. EN character creation L2.07250 (RU R2.0188, R2-SESSION-022) clears
0xa00 bytes at application (+0xd0) +0x3f70 before the first write. In RU the same three uses are
the 0x3f70 sites L2.07254, L2.07252 and L2.07249 (R2-ENGINE-1271).

**Confidence.** High for the EN calls and argument positions and the EN and RU creation clear.
Medium for the RU write sites: found by the displacement scan, bodies not read. Medium that the
object at application +0xd0 is the receive arms' pump object and the sheet's unit +0xe8 object (the
shared displacement 0x3f70, R2-ENGINE-1269), and that `L2.05132` returns the application.

**Unknown.** Mode 2 of application +0x5d8; whether the client reads section B back into +0x3f70
when a character is loaded (the `.a2c` reader's B destination is not read).

**Amends.** R2-SESSION-022: section B's 2,560 bytes are the client copy of the kill-grade block.
R2-SESSION-020: the block's size match with section B is read as a copy: section B holds the client
copy of Player +0x44 (Medium for the object identity).

**Amended.** R2-ENGINE-1852: the EN client loader never reads B, so a load does not fill the copy
from the file. R2-ENGINE-1854: the full write is one of seven EN client writes, each with its own
section set.

**Evidence.** [EXP-2170](../experiments/EXP-2170-rom2-creature-card/RESULTS.md), question 3.

### R2-SESSION-417

The SAV Player body (R2-SESSION-020) writes the raw 2,560 bytes at Player +0x44; the EN serializer
transfers them without a test in both directions (L2.03617 SAVE, L2.03618 LOAD, R2-ENGINE-675), so
LOAD writes the saved kill bytes back into the server block. The client copy at +0x3f70 has 7
sites per root (R2-ENGINE-1271): the two receive arms, the two sheet reads, the creation clear and
two `.a2c` writes; none is in a SAV serializer. After LOAD the card shows the saved grades only if
the server sends 0xba (or 0xb3) to the viewer: the found 0xba sends are the join handler, the arm
at L2.07220 and `#modify +knowledge` (R2-ENGINE-1270), and none is shown to run after LOAD.

**Confidence.** Medium: the SAV and client-site facts are High; the absence of a SAV copy of
+0x3f70 is bounded by the displacement scan, and the post-LOAD send order is not read.

**Amended.** R2-SESSION-486 narrows the Unknown: every EN mission start `R2.0026` (app +0x5d8
not 3) sends message 0x04, and the join it reaches sends 0xba to a Player with a hero; only
whether SAV LOAD runs that mission start remains unread.

**Evidence.** [EXP-2170](../experiments/EXP-2170-rom2-creature-card/RESULTS.md), question 3.

**Amended.** EN mission LOAD with a hero restores grade 1 for two saved kills of the same server ID, exposing health and mana once the grade block arrives. High / Medium for this extension. [EXP-2409 Q30](../experiments/EXP-2409-runs-2e/EXP-2409.md#q30) gives the conditions and remaining limits. A mission LOAD of a SAV runs the mission start `R2.0026` (R2-SESSION-486); this closes the last open point of the paragraph above that names it.

### R2-SESSION-486

- EN client `L2.03115`(a) fills buffer `L2.08388` with type 0x04, word +5 from (app +0x9cc) +4,
  word +7 = 0 and DWORD +0xa = a, and sends it through `L2.00871`. Its one call site is
  `L2.08389` in `R2.0026`.
- `R2.0026`(a): when app +0x5d8 is 2 and a is 0 it formats `"%d.alm"` with the number from
  `L2.08390`; otherwise it takes the name at app +0x5d0. When a is 0 and app +0x5d4 is nonzero it
  calls the server load `L2.00222` with that name. Unless app +0x5d8 is 3 it stores a at app
  +0x3f0 and calls `L2.03115`(a).
- The four call sites of `R2.0026` (E8 and stored-dword scans only) pass a = 0 (`L2.08391`, `L2.08392`, `L2.08393`) and a = 1
  (`L2.05478`, taken when `L2.01830`, which reads the value "InBattle" of "CurrentState",
  returns nonzero).
- EN server: type 0x04 selects arm `L2.05684` (R2-ENGINE-1711's switch). The arm looks the
  Player up by word +5 (`L2.08394` on `[L2.00292]`) and calls join `L2.02723`(Player, +0xa == 0).
  The join returns early for a Player without a hero (R2-ENGINE-532) and otherwise sends 0xba
  (`L2.07225`, R2-ENGINE-1270).
- Sender population: byte stores of 0x04 or 0xbe at displacement 9 from a 32-bit register, or of
  0x04 or 0xbe at an absolute address in L2.08395..L2.03731, and stores of 0xbe at an
  `ebp`-relative address, in the EN code sections (`evidence/derived/probe/scans/en-type-04-be.txt`):
  3 hits, this sender, the 0xbe sender of R2-ENGINE-1711 and `L2.02899`, which stores 4 at
  unit +0x1c4 +9, not into a message.

Composed with R2-SESSION-020, R2-ENGINE-323, R2-ENGINE-675 and R2-ENGINE-772: the kill-derived
state that a mission or town file keeps is the Player body record, its raw 2,560 bytes of +0x44
and the counters +0xa48 (u32, XORed) and +0xa4c (u16), written and read back without a test.
The client copy +0x3f70 that the card reads is in no SAV transfer (R2-SESSION-417); its file copy
is `.a2c` section B (R2-SESSION-416). Each mission start with application mode not 3 sends 0x04,
and the server answers a Player with a hero with 0xba of its +0x44.

**Confidence.** High for the sender, the mission start body and the join arm (EN bodies read);
the join's 0xba send (`L2.07225`) is read in EXP-2067's listing (R2-ENGINE-532, R2-ENGINE-1270),
not in a listing of this experiment. Medium for the completeness of the four call sites of
`R2.0026` (the scans `en-call-R2.0026` and `en-dword-R2.0026` cover E8 calls and stored dwords;
jumps and register calls are not scanned). Medium for the sender population: 16- or 32-bit
stores, stores through a register with a 32-bit displacement and computed pointers are not
searched. Medium for town files: R2-SESSION-322 reads the Player body there. EN only. A mission
LOAD of a SAV reaches `R2.0026` (the last **Amended.** paragraph).

**Amends.** R2-SESSION-417: its Unknown is narrowed to the LOAD path's tie to the mission start.

**Amended.** R2-ENGINE-2838 re-reads the sender, its one call site, the arm and the join call in EN and adds the order of the creator call before mission entry on the departure path; the argument at the four call sites and the sender population stand as read here.

**Evidence.** [EXP-2200](../experiments/EXP-2200-rom2-creature-card/RESULTS.md), question 3.

**Amended.** R2-ENGINE-3608 narrows the Unknown whether SAV LOAD reaches `R2.0026`: the LOAD entry of R2-ENGINE-1644 calls it with argument 1 when `L2.01830` returns nonzero (unread, Medium for a mission save); the join (flag 0) sends 0xba for a Player with a hero, untested by the flag; the Unknown on a 0xba after LOAD stands.

**Amended.** EN mission LOAD with a hero restores grade 1 for two saved kills of the same server ID, exposing health and mana once the grade block arrives. High / Medium for this extension. [EXP-2409 Q30](../experiments/EXP-2409-runs-2e/EXP-2409.md#q30) gives the conditions and remaining limits. A mission LOAD of a SAV runs `R2.0026`; this closes the Unknown whether SAV LOAD reaches it, named above and by R2-ENGINE-3608.

## ROM2 server configuration: shipped `srv.cfg`, `[Maps]` times, GameSpeed, RepopDelay (EXP-2209)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-506 | ROM2 EN and RU ship one `srv.cfg` (626 bytes, same SHA256): RepopDelay 100, GameSpeed 4, MaxPlayers 16, GameType COOPERATIVE, Save server, and `[Maps]` with one entry `monsters.alm=10`. | High | ✔ promoted (branch candidate) | [EXP-2209](../experiments/EXP-2209-rom2-mp-solo/RESULTS.md) |
| R2-SESSION-507 | ROM2 RU a2server stores a `[Maps]` entry's value times 60.0 (0x7fffffff without `=`) and keeps GameSpeed 0..8, else 4; an EN config parser clamps a `repopdelay` key to 20..500 (Medium that the file is `srv.cfg`). | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2209](../experiments/EXP-2209-rom2-mp-solo/RESULTS.md) |

### R2-SESSION-506

The EN and RU roots hold the same `srv.cfg`: 626 bytes, SHA256
2206cf3bd2065d0d8740793e332e98518e1862667673591e47b8ef51c72f8e10. Its key=value facts, in file
order:

| Section | Key | Value |
|---|---|---|
| Settings | RepopDelay | 100 |
| Settings | Protocol | WSOCK_TCPIP |
| Settings | GameSpeed | 4 |
| Settings | LogFile | srv.log |
| Settings | ChrBase | `chr1\` |
| Settings | IPAddress | 127.0.0.1:8001 |
| Settings | IPAddress2 | 127.0.0.1:8002 |
| Settings | HatAddress | 127.0.0.1 |
| Settings | ServerID | 1 |
| Settings | SayRange | 256 |
| Settings | ShoutDelay | 20 |
| Settings | MaxPlayers | 16 |
| Settings | Save | server |
| Settings | GameType | COOPERATIVE |
| Settings | Description | free text, not recorded |
| Maps | monsters.alm | 10 |

R2-SESSION-008 reads the network values of the RU file; this claim adds the EN root and the other
keys.

**Confidence.** High: both files read whole by the probe's cfg table, which prints section, key
and value and drops comment text.

**Evidence.** [EXP-2209](../experiments/EXP-2209-rom2-mp-solo/RESULTS.md) question 2:
`evidence/generated/data/en-srvcfg.tsv`, `ru-srvcfg.tsv`, `evidence/generated/inputs.tsv`.

### R2-SESSION-507

RU `a2server.exe` cfg parser `R2.0157`:

- `[Maps]` (`L2.08727`): a line without `=` appends its name to list `L2.08728` and 0x7fffffff to
  list `L2.08729`; a line with `=` appends the name and the value converted by `L2.08730`, times
  the double 60.0 at `L2.08731`, converted to an integer (`L2.08732`). The three other code sites
  holding `L2.08729` lie in `L2.08733`, unread.
- `gamespeed` (`L2.08734`): a value below 0 or above 8 becomes 4; the result goes to `L2.08735`.

An EN `allods2.exe` config parser window (starting at `L2.08736`, possibly inside an instruction;
its entry and its file name unread) clamps a key `repopdelay` to 20..500 (below 20 becomes 20,
above 500 becomes 500) and stores it at `L2.02527`, the value R2-ENGINE-510 reads as S in the
group re-creation countdown 120 x S / 100. The same window stores 0 for `dplay_ipx` and 1 for
`dplay_tcpip` of a key `protocol` at `L2.08710` (a `wsock_tcpip` arm lies past the window).

**Confidence.** High for the parser bodies read. Medium that the EN file is `srv.cfg`: the key
names match it, but the parser's entry and its file name are unread. Medium that the `[Maps]`
value is a time and the product a unit conversion: `L2.08730` (assumed `atof`), `L2.08732` and
the consumer `L2.08733` are unread. Medium that the EN clamp holds for RU: the RU `repopdelay`
arm (`L2.08737`) is unread. Unknown what the server does when a map's time ends.

**Unknown.** The map-time consumer. A run settles it: set `monsters.alm=0.05` in a copy of
`srv.cfg`, start the server and note what happens after three minutes.

**Amended.** R2-ENGINE-3052 reads the consumer `L2.08733`: the current `[Maps]` entry (list `L2.08729`, index `[L2.14257]`) is skipped when it is 0x7fffffff; otherwise it is multiplied by 0xea60 (60000), the dword `[[L2.09593] + 0x250]` is subtracted, and a remainder below 0xa1220 and above 0x3e8 is divided by 60000.

**Evidence.** [EXP-2209](../experiments/EXP-2209-rom2-mp-solo/RESULTS.md) question 2:
`evidence/generated/listings/ru-srv-cfg-maps-L2.08738.txt`, `ru-srv-cfg-gamespeed-L2.08739.txt`,
`en-cfg-repop-L2.08736.txt`, `evidence/generated/scans/ru-srv-f64-L2.08731.txt`,
`ru-srv-maptimes-L2.08729.txt`; key sites: `evidence/nav/nav1/scans/ru-srv-strref-cfgkeys.txt`
(navigation scan).

**Amended.** R2-ENGINE-4581 answers the Unknown "what the server does when a map's time ends": the `[Maps]` index advances (back to the first entry after the last), 0xc3 goes to every connection and the map is marked ended; with E = trunc(v x 60.0) compared through E x 60000 with +0x250, in milliseconds if +0x250 is (Medium), v counts hours (Medium).

## ROM2 Outpost in a save: what is written and what a load rebuilds (EXP-2207)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-502 | RU/EN Outpost calls Building Serialize. RU direct fields are identified. Slot 1 remains open. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2207](../experiments/EXP-2207-rom2-outpost/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-503 | A ROM2 load builds an Outpost through its class record (new 0xcc, default constructor, init): empty lists, group number 0, reload 120, no +0xb4 store (Medium); it re-creates no member; regrouping after a load is Unknown. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2207](../experiments/EXP-2207-rom2-outpost/RESULTS.md), [EXP-2408](../experiments/EXP-2408-runs-2d/), [EXP-2411](../experiments/EXP-2411-rom2-runs-4/EXP-2411.md), [EXP-2417](../experiments/EXP-2417-rom2-runs-6/EXP-2417.md) |

### R2-SESSION-502

Outpost Serialize, vtable slot 2 (RU `L2.08608`, committed `EXP-2086` `out/listings/ru-serializers.txt`; EN
`L2.08605`, 11 instructions read here), calls Building Serialize (RU `L2.02582`, EN `L2.01659`) and nothing else. The
EN list writer `L2.05113` (committed `EXP-2120` `out/listings/en-list-serialize.txt`) writes the Buildings list as a
count and one archive object per entry through `L2.04999` (unread). The EN Outpost vtable differs from the EN Building
vtable only at slots 0, 1, 2, 5 and 14, so Building Serialize reaches Outpost code only through slot 0 (the class
record), slot 1 (EN `L2.08604`, RU `L2.08607`, unread), slot 5 or slot 14.

So the Outpost's own fields, the member list +0x6c, the template list +0x8c, the group number +0xac, the reload +0xb0
and the countdown +0xb4, are written only if Building Serialize writes these offsets itself or through slot 1.

**Confidence.** High for the two Serialize bodies. Medium for the fields not written: Building Serialize and slot 1
are not read here, and `L2.04999` is unread.

**Unknown.** Whether a ROM2 save file carries any Outpost field. Static run: read Building Serialize (RU `L2.02582`)
for stores at +0x6c..+0xc8 and the Outpost slot 1 body.

**Amended.** R2-SESSION-563: Outpost slot 1 makes two direct calls in EN and RU, a destructor shape, and no direct archive call; the RU map Inn's slot +8 is Building Serialize itself, so neither class transfers own fields through these slots.

**Evidence.** [EXP-2207](../experiments/EXP-2207-rom2-outpost/RESULTS.md) question 4;
`evidence/generated/gen1/listings/en-outpost-slot2-L2.08605.txt`, `evidence/generated/gen1/scans/en-vtable-L2.05003.txt`.

**Amended.** The RU Building body directly transfers the fields listed in R2-ENGINE-2372. Outpost slot 1 and indirect persistence remain open.

**Amended.** [EXP-2408 Q10](../experiments/EXP-2408-runs-2d/EXP-2408.md#q10). EN, Medium assuming no separate relink. No replacements after 240 passes even if the countdown expires. A surviving group can block respawn and its later death supplies no template to the empty lists. RU agrees on the latch, countdown and constant slot 14. The initial countdown is unspecified.

### R2-SESSION-503

The Outpost class record (RU `L2.08609`, EN `L2.08603`; six-dword scans) holds the name "Outpost", size 0xcc, schema
1, the creator (RU `L2.08611`, EN `L2.08612`) and the base Building record. The creator calls operator new with 0xcc
(RU `L2.03294`, EN `L2.04063`) and the default constructor (RU `L2.08613`, EN `L2.05002`). That constructor calls the
Building default constructor (RU `L2.08614`, EN `L2.08615`), constructs the lists +0x6c and +0x8c (RU `L2.08616`, EN
`L2.03181`), sets the Outpost vtable and calls init (RU `L2.02516`, EN `L2.02535`), which sets +0xac = 0, +0xb8 = -1,
+0x68 = 0, +0xbc = 0, +0xb0 = 0x78 and +0xc0 = +0xc4 = +0xc8 = 0 and does not store +0xb4. The class-init code (RU
`L2.08617`, EN `L2.08618`) passes the record to RU `L2.04517` / EN `L2.08619`; the archive reader (RU `L2.08620`, EN
`L2.08621`) passes it to RU `L2.01148` / EN `L2.03455`. The EN list reader `L2.05113` clears the list (`L2.08622`,
unread), reads a count and calls `L2.05099` per object, which reads one archive object against the Building class
record through `L2.03455` (unread; committed `EXP-2178` `evidence/out-nav4/listings/en-unitfn-L2.08623.txt`).

If the archive reader builds a saved Outpost through its class record and Building Serialize reads no Outpost field
(R2-SESSION-502), a loaded Outpost has empty member and template lists, group number 0 and +0xb0 = 120 without S. The
map caller takes the load route instead of the map build (R2-ENGINE-1816); that the load route runs no type-10 pass is
Medium there. With slot 5 (R2-ENGINE-1817, R2-ENGINE-1818) the empty member list sets +0xc0 = 1. In the bodies read,
such an Outpost has no member to re-create; whether it also appends an empty group 0 to its owner (Medium) and what
+0xb4 holds is not established.

**Confidence.** High for the class record, the creator, the default constructor and the init stores, read in both
roots. Medium for the loaded state: the archive reader `L2.03455`, the list clear `L2.08622`, Building Serialize and
the Outpost's owner (+0x14) after a load are not read here, and the load routines are unread.

**Unknown.** The value of +0xb4 after a load, and whether a loaded game re-forms Outpost groups at all. Run: on a root
map in a mode that allows saving (whether one does is Unknown), wipe a type-10 group, save during the countdown, load,
wait more than e1 + 1 container passes, and compare with the same run without the save and load.

**Amended.** R2-SESSION-1223: both loads tried of a campaign save of a map with Outposts ended the program (Medium), so the state described here is not reached in the campaign (EN). It stays open for a load by the server of a network game.

**Amended.** [EXP-2417](../experiments/EXP-2417-rom2-runs-6/EXP-2417.md) question 1 read 11 loaded Outposts on their first pass (a changed map with dword 0x84 = 2; the word +0x74 written to 0 for the SAVE): group 0, reload 120, empty lists as stated, and +0xb4 = 0 nine times, 1 once, 321584132 once. The saved count is lost (R2-ENGINE-4984, Medium: one LOAD). Of the Unknown, +0xb4 after this one load is read.

**Evidence.** [EXP-2207](../experiments/EXP-2207-rom2-outpost/RESULTS.md) question 4;
`evidence/generated/gen1/listings/ru-outpost-class-L2.08611.txt`, `en-outpost-class-L2.08612.txt`;
`evidence/generated/gen1/scans/ru-classrec-L2.08609.txt`, `en-classrec-L2.08603.txt`, `ru-dword-L2.08609.txt`,
`en-dword-L2.08603.txt`.

**Amended.** R2-ENGINE-4984 reads the pass after a load: an empty group 0 is made if the owner has none, and no member is re-created or regrouped (Medium: a relink elsewhere on the load route is not excluded).

**Amended.** [EXP-2408 Q10](../experiments/EXP-2408-runs-2d/EXP-2408.md#q10). EN, Medium assuming no separate relink. No replacements after 240 passes even if the countdown expires. A surviving group can block respawn and its later death supplies no template to the empty lists. RU agrees on the latch, countdown and constant slot 14. The initial countdown is unspecified.

## ROM2 `.a2c` sections: reader, writer and the meaning of A, C, D, E and F (EXP-2210)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-512 | ROM2 EN `.a2c` reader L2.08376 fills seven out-parameters (A, E, B, D, F, C, C length) with static section buffers in any tag order; bad magic, tag or checksum returns 0; a missing section stays null; no read result or length is checked. | High | ✔ promoted (branch candidate) | [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md) |
| R2-SESSION-513 | ROM2 EN `.a2c` writer L2.07265 pre-reads an existing file, replaces each section its caller passes, needs an A, writes A, B, C, D, E, F skipping null ones, with random 15-bit keys and E pad bytes. | High / Medium | ✔ promoted (branch candidate) | [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md) |
| R2-SESSION-514 | ROM2 EN `.a2c` A after the name: +0x2c bits 6-7 pick the Start unit row (client, template; server Medium), +0x2d unit byte +0x4b, +0x2e +0x23c; +0x2f, +0x30 client fields only; +0x31..+0x33 Unknown; +8 list key. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md) |
| R2-SESSION-515 | ROM2 EN `.a2c` C is nine entries (u16 kind, u16 value, u32 n, n bytes) written from and read into list object +0x8c, R2-ENGINE-768's hotkey entries (Medium); the server ignores C; both files hold 9 entries with n 0. | High / Medium | ✔ promoted (branch candidate) | [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md) |
| R2-SESSION-516 | ROM2 EN `.a2c` D is 12 worn-item records (unit +0x74, +0x78, slots 3..12) that both loaders pass to unit slot +0x44; F is the bag list +0x7c, loaded by the server only; a record is u16 item word, u8 flags, count or effects. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md), [EXP-2414](../experiments/EXP-2414-cited-asks-2d/EXP-2414.md) |
| R2-SESSION-517 | ROM2 EN `.a2c` E: +0..+0xc Player +0xa48, +0xa4c, +0xa58, +0xa54; +0x10 +0x3c; +0x14..+0x17 unit +0x84..+0x8a (writer less bonus); +0x18 spell mask; +0x1c selected spell, lost on server load; +0x20..+0x30 skill experience; writer = inverse. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md), [EXP-2414](../experiments/EXP-2414-cited-asks-2d/EXP-2414.md) |

### R2-SESSION-512

EN `allods2.exe`, reader `L2.08376`(file, A, E, B, D, F, C, C length), three windows read to its return.

1. It stores 0 in all seven out-parameters, reads the magic and returns 0 when it is not `0x04507989`.
2. While the file position is below the file length it reads a 16-byte header and dispatches on the tag. An unknown
   tag returns 0. Any tag order is accepted. The reader tests no stream read result (`call [edx+0x3c]` at `L2.08784`,
   `L2.08785`, `L2.08786`) and compares no section length with its static buffer (A, C and B's decoded length are all
   unbounded).
3. Each section goes into one static buffer, and the out-parameter receives its address: A `L2.08787` (`L2.08788`),
   E `L2.08789` (`L2.08790`), B `L2.08755` (`L2.08791`), D the stream object `L2.08792` (`L2.08793`), F the stream
   object `L2.08794` (`L2.08795`), C `L2.08796` (`L2.08797`) with its length stored at `L2.08798`. D and F bodies
   start at stream +0xa.
4. A, B, C, D and F are descrambled (`L2.08658`) and their checksum (`L2.08659`) is compared with the header; a
   mismatch returns 0. B is then run-decoded (`L2.07232`) and copied to `L2.08755` with no bound on the decoded
   length.
5. E is read field by field: a pad byte is skipped when the field's key bit is set, the header length is not used,
   the field chain of R2-SESSION-517 is applied and the checksum is taken over the decoded 0x34 bytes.
6. At the end of the file it returns 1. A section the file lacks leaves its out-parameter null; a repeated tag
   overwrites the earlier buffer.

Callers (E8 scan of the executable sections): the client loader `L2.08386`, the server loader `L2.08377`, the writer
`L2.08387`. The server loader passes its local `[ebp-0x60]` as the fourth argument (`L2.08378`), the B buffer.

Both installed files (EN and RU roots hold the same two files, equal SHA256) carry the sections in the order A, B, C,
D, E, F, end at the file end, and verify every checksum under the read descramble and E chain.

**Confidence.** High: the whole EN reader body is read and the out-parameter stores are named by address. The data
read confirms the algorithms on two files only.

**Amends.** R2-SESSION-022: EN reader address, out-parameter order and failure paths. R2-ENGINE-1711: the buffer the
server copies into Player +0x44 is section B (High in EN; it was Medium).

**Evidence.** [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md) question 1;
`evidence/generated/listings/en-reader-L2.08376.txt`, `en-reader-b.txt`, `en-reader-c.txt`;
`evidence/nav/nav1/scans/en-calls-L2.08376.txt`; `evidence/generated/data/en-a2c.tsv`, `ru-a2c.tsv`; committed
`out/code/listings/en-charfile-server.txt` (EXP-2052).

### R2-SESSION-513

EN `allods2.exe`, writer `L2.07265`(file, A, E, B, D, F, C, C length), four windows read to its return.

1. It opens the file for reading; when it opens and is not empty, it reads it with the reader `L2.08376`. A failed
   read returns 0 and writes nothing.
2. It reopens the file with mode 0x1001 and then replaces each kept section with the caller's argument when that
   argument is nonnull (C with its length). When no A remains it returns 0 after that reopen.
3. It writes the magic, then A (0x34 bytes), B, C (the given length), D, E and F, each only when its buffer is
   nonnull. B is run-encoded (`L2.03621`), and its checksum covers the encoded bytes. D and F have length
   `u16 [stream+0x11] + 9`, body from stream +0xa.
4. Every key is `L2.00939(0x7fff)`. E's header length is `0x34 +` the key's bit count; a pad byte from
   `L2.00939(0xff)` precedes each field whose key bit is set, in the reader's bit order, so key bit 13 pads two
   fields and the header length is then one less than the bytes written. E's forward chain uses the plain earlier
   fields and is the exact inverse of the reader's chain.
5. It restores the caller's buffers and returns 1.

Both installed files: E header length equals `0x34 +` the key's bit count; in one file the reader consumes 60 bytes
against a header length of 59. The writer's chain applied to the decoded fields restores the stored fields in both.

**Confidence.** High for the body. Medium for the effect of mode 0x1001 (create and write) and for the file left by a
call with no A: the open helper `L2.03883` is unread.

**Amends.** R2-SESSION-022: EN writer address, the failure paths, the E header-length rule and the forward chain.

**Evidence.** [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md) question 5;
`evidence/generated/listings/en-writer-L2.07265.txt`, `en-writer-b.txt`, `en-writer-c.txt`, `en-writer-d-L2.08799.txt`;
`evidence/generated/data/en-a2c.tsv`, `ru-a2c.tsv`.

### R2-SESSION-514

Section A bytes after the name, as the EN bodies read use them. "Client" is the client loader `L2.01814` (`this` is
the list object); "server" is the server loader `L2.01818`; "server writer" is `L2.08323`.

| A offset | Client loader | Server loader | Server writer | Client writers |
|---|---|---|---|---|
| +0 (8 bytes) | `this+8` | not used | owner +0x10 (R2-ENGINE-1841) | `this+8` |
| +8 (u32) | `this+0x64` | not used | 0 | `this+0x64`; creation stores app +0x3d8 there and the list compares it (R2-ENGINE-1840) |
| +0xc (32 bytes) | `this+0x10`; split at the bar character into client object +0xec and +0xf8 | not used | the name | `this+0x10`; `L2.08762` replaces it |
| +0x2c | `this+0x34`; `& 0xc0` selects the unit row | `& 0xc0` selects the unit row | 0x80 when unit word +0xe is 0x22 or 0x24 (`L2.01137`), 0x40 when unit +0x4c has bit 2 (`L2.01136`) | `this+0x34` |
| +0x2d | `this+0x60` and unit byte +0x4b | unit byte +0x4b | unit byte +0x4b | full write: client object +0x28 |
| +0x2e | `this+0x5c` | unit byte +0x23c | unit byte +0x23c | `this+0x5c` |
| +0x2f | `this+0x30` | not used | 4 | `this+0x30`; `L2.06536` clears bit 0 before its write |
| +0x30 | `this+0x88` | not used | owner byte +0xa44 | `this+0x88`; `L2.08762` stores N of a `:N` name suffix (1..16, else 0) |

The client switch on `A+0x2c & 0xc0` reaches the arm that pushes the unit name `Start_MF` for 0, `Start_MM` for 0x40,
`Start_FF` for 0x80 and `Start_FM` for 0xc0 (byte table `L2.08800`, jump table `L2.08801`). The creation template
`L2.04094` selects by `this+0x34` through `L2.08802` and `L2.08803` the same way. The server loader pushes the same
four strings; its switch mapping was not read. The server loader body loads the A pointer four times: the null test,
+0x2c, +0x2d and +0x2e.

**Confidence.** High for every store in the table (EN bodies read). Medium for the server loader's row mapping and for
"not used" in the server column (direct loads of the A local only). Unknown: what the client fields `this+0x30`,
`this+0x64` and `this+0x88` do beyond the list key; the unit names are install strings, not behaviour facts.

**Unknown.** The use of A+0x2f and A+0x30 after a client load. Static run: E8 and displacement census of list object
+0x30 and +0x88 readers in EN `allods2.exe`.

**Amends.** R2-SESSION-022: the A bytes at 0x2c and 0x2f are no longer Unknown as stores. R2-ENGINE-1841: the A
offsets of the server writer's fields.

**Amended.** R2-SESSION-670: a new multiplayer character's A+0x2f is 5 (creation stores `this+0x30` = 1, the Detail
Accept arm ORs 4). R2-ENGINE-2630: after a client load the join submit reads `this+0x30` bit 0 and sends packet 0x48
(statistics) when it is set, else uploads the file; the server loader's row mapping is read and equals the client's.

**Amended.** R2-SESSION-910: the own file's A+0x30 is the number the next join asks for; no server routine reads the byte.

**Evidence.** [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md) question 2;
`evidence/generated/scans/en-switch-loader-L2.08800.txt`, `en-switch-template-L2.08802.txt`;
`evidence/nav/nav1/scans/en-cstr-L2.08804.txt`, `en-cstr-L2.08805.txt`, `en-cstr-L2.08806.txt`, `en-cstr-L2.08807.txt`;
`evidence/nav/nav1/listings/en-template-L2.04094.txt`, `en-flag80-L2.01137.txt`, `en-flag40-L2.01136.txt`;
`evidence/nav/nav2/listings/en-template-b-L2.08758.txt`; `evidence/generated/listings/en-full-write-L2.07266.txt`,
`en-site-L2.08762.txt`, `en-site-L2.06536.txt`; committed `out/code/listings/en-charfile-client.txt`,
`en-charfile-server.txt` (EXP-2052) and `evidence/generated/listings/en-chr-writer-L2.08323.txt` (EXP-2209).

**Amended.** R2-SESSION-777: a bit-0 load census of list object +0x30 finds two readers, the join submit and the Esc write.

### R2-SESSION-515

Entry writer `L2.08808` writes u16 kind, u16 value, u32 n and n bytes; entry reader `L2.08809` reads the same. The
client full write `L2.07266` and the C-only write `L2.04366` write nine entries from `this+0x8c+0xc*i`, i = 0..8; the
client loader `L2.01814` reads nine entries back into the same places when C is present. Nine entries with n = 0 make
72 bytes. The server loader never loads its C or C-length local. With `this` = app +0x450 (the full write's caller
`L2.08810` adds 0x450), `this+0x8c` is app +0x4dc, the nine 12-byte entries of R2-ENGINE-768.

Both installed files: C is 72 bytes and parses as nine entries that fill the section exactly.

**Confidence.** High for the framing, the nine entries and the server's neglect of C. Medium that the list object is
app +0x450 at every client loader call.

**Amends.** R2-SESSION-022: section C is no longer Unknown.

**Evidence.** [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md) question 3;
`evidence/nav/nav1/listings/en-cslot-read-L2.08809.txt`; `evidence/nav/nav2/listings/en-cslot-write-L2.08808.txt`;
`evidence/generated/listings/en-full-write-L2.07266.txt`, `en-site-L2.04366.txt`; `evidence/generated/data/en-a2c.tsv`;
committed `out/code/listings/en-charfile-client.txt`, `en-charfile-server.txt` (EXP-2052).

### R2-SESSION-516

Record framing, item record reader `L2.07628` and serializer `L2.04797`:

1. u16 item word (item +0x40). Zero is an empty item (`L2.01752`).
2. u8 flags. With bit 0x80 the low six bits are the count. Otherwise with bit 0x20 the count is 1 and the low four
   bits are n: a u32 the reader skips (the serializer writes item +0x1c), then n effect units, each a type byte (+0x3c) and a value byte (+0x40); type 0x29 is followed
   by a marker byte and a byte into +0x42, types 0x2c..0x30 by a byte the reader skips and a byte into +0x41, each
   such effect using two units. Otherwise a u16 count follows.
3. The class `(word >> 8) & 0xf` picks the constructor: 1 `L2.05910`, 2 `L2.06362`, 0xe `L2.05636` through table
   `L2.01753[word & 0xff]`, others `L2.01754`; the constructors take `(word >> 5) & 7`, `word >> 12` and
   `word & 0x1f`.

Collections:

- Server writer `L2.08323`: D from unit +0x74, +0x78 and slots +0x208+4i for i = 3..12 (an empty record for each
  null), 12 records; F from the bag list +0x7c.
- Server loader: 12 D records each go to unit virtual slot +0x44; an item whose +0x50 is set makes unit +0x1bc = 1.
  F, when present, goes into the bag through `L2.01055`, bounded by its u16 length.
- Client loader: worn items move to the bag, the bag is deleted and replaced by a new empty bag, and 12 D records
  (cursor at D body +9) each with a nonzero item word go to unit virtual slot +0x44. It never loads its F local.
- Client writes: `L2.08771` writes D alone from 12 slots at +0x4988+4i of the client pump's object `[ebp-0xc34]`
  (empty records for null); `L2.08772` writes F alone from every item of the list at +0x4974 of the same object.

Both installed files: D holds 12 records (9 and 12 empty) and F holds none (9 bytes each).

**Confidence.** High for the framing, the counts and the stores. Medium for the names worn and bag: slot +0x44's body
and `L2.01055` are unread, and the bag name of list +0x7c is R2-ENGINE-1841's.

**Amends.** R2-SESSION-022: D and F are identified and the record framing is read. R2-ENGINE-1841: the first buffer is
D and the second F.

**Amended.** R2-SESSION-671: the serializer writes the count form (0x80 plus a count below 0x40, else a u16 count) for
an item with no effects, of type 3 or 4, or of quantity 0, and the 0x20 form for any other item, with no quantity; it
writes no unit for an effect of tag 1, sets flags bit 0x40 and clears item +8 when item +8 is nonzero; the server writer
writes no +0x4d byte.

**Evidence.** [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md) question 4;
`evidence/nav/nav1/listings/en-item-read-L2.07628.txt`, `en-item-write-L2.04797.txt`;
`evidence/nav/nav2/listings/en-item-read-b-L2.08811.txt`, `en-item-code-L2.08812.txt`;
`evidence/generated/listings/en-writer-d-L2.08799.txt`, `en-pump-arm-L2.08781.txt`; `evidence/generated/data/en-a2c.tsv`;
committed `out/code/listings/en-charfile-client.txt`, `en-charfile-server.txt` (EXP-2052),
`evidence/generated/listings/en-chr-writer-L2.08323.txt` (EXP-2209), `evidence/listings/en-sync-L2.08783.txt` (EXP-2109).

**Amended.** R2-ENGINE-5972 names item +8 behind flag bit 0x40: "just picked up". Things of a sack and quest rewards set it, the serializer sends it once and clears it, the client's reader writes the line on the thing and clears the bit; a character file's reader drops it ([EXP-2414](../experiments/EXP-2414-cited-asks-2d/EXP-2414.md) Q12).

### R2-SESSION-517

Section E fields after the reader's chain (EN reader `L2.08376`), with each EN body's source or destination:

| E offset | Reader chain | Client loader | Server loader | Server writer | Client full write |
|---|---|---|---|---|---|
| +0 | `^= 0x1529251` | `this+0x3c` | Player +0xa48 | +0xa48 | 0 |
| +4 | `+= f0*5 + 0x13141516` | `this+0x40` | Player +0xa4c | +0xa4c | 0 |
| +8 | `+= f1*7 + 0xabcdef` | `this+0x44` | Player +0xa58 | +0xa58 | 0 |
| +0xc | `^= 0x17ff12aa` | `this+0x48` | Player +0xa54 | +0xa54 | 0 |
| +0x10 | `+= f0*3 - 0x21524542` | `this+0x38` | Player +0x3c | owner +0x3c | 1000 |
| +0x14..+0x17 (u8) | b5 `+= low byte of (f4*0x11 + f0*0x13)`; b6 `+= b5*3`; b7 `+= b5 + b6*5`; b8 `+= b5*7 + b7*9` | `this+0x4c..+0x58`, unit words +0x84..+0x8a, client object +0x180..+0x183 | unit words +0x84..+0x8a | unit word less its bonus byte (+0xd4..+0xd7) | client object +0x180..+0x183 |
| +0x18 | `-= 0x10121974` | not used | bits 1..29 create spells when unit word +0x9c > 0 | `L2.04288`: bit s set for each nonnull book slot s >= 1 | client object +0x1c |
| +0x1c | none | not used | byte +0x78 of unit +0x1c4 | byte +0x78 of unit +0x1c4 | client object byte +0x118 |
| +0x20..+0x30 | g0 `^= 0xdadedade`; g(i) `-= g(i-1)*0x771` with the decoded g(i-1) | unit +0x240..+0x250 | unit +0x240..+0x250 | unit +0x240..+0x250 | client object +0x16c..+0x17c |

Pad bits: 0..8 for the first nine fields, 14 for +0x18, 13 for +0x1c, 9..13 for +0x20..+0x30. The client loader
computes the skill levels, unit +0x116, the sum +0x130 and the tiers `this+0x114` and `this+0x118` from +0x240..+0x250,
then calls unit virtual slot +0x58. The server loader, when unit word +0x9c is positive, sets unit +0x4c |= 6 and
replaces the book at +0x140 before creating spells through `L2.01059` and `L2.01060`. Both installed files decode
with a verifying checksum.

**Confidence.** High for the chain, the stores and the forward chain (R2-SESSION-513). Medium for the names: Player
+0x3c is money by R2-ENGINE-299; +0x84..+0x8a are Body, Reaction, Mind and Spirit by R2-ENGINE-483, read in RU;
+0x240..+0x250 is skill experience by R2-ENGINE-489.

**Unknown.** What Player +0xa58 holds. The other three counters have labels in R2-ENGINE-5858.

The record whose dwords +0x20..+0x30 the loaders read (R2-ENGINE-489) is section E, and the load sources of Player
+0xa48, +0xa4c, +0xa54 and +0xa58 (R2-ENGINE-762) are E +0, +4, +0xc and +8.

**Amends.** R2-SESSION-022: E field meanings. R2-ENGINE-489: the records' dwords +0x20..+0x30 are section E. R2-ENGINE-762
and R2-ENGINE-772: the file dwords stored at `L2.04249..L2.04250` are E +0, +0xc, +4, +8.

**Evidence.** [EXP-2210](../experiments/EXP-2210-rom2-a2c-sections/RESULTS.md) question 5;
`evidence/generated/listings/en-reader-b.txt`, `en-reader-c.txt`, `en-writer-b.txt`, `en-writer-c.txt`,
`en-full-write-L2.07266.txt`; `evidence/nav/nav2/listings/en-spellmask-L2.04288.txt`; `evidence/generated/data/en-a2c.tsv`;
committed `out/code/listings/en-charfile-client.txt`, `en-charfile-server.txt` (EXP-2052),
`evidence/generated/listings/en-chr-writer-L2.08323.txt` (EXP-2209).

**Amended.** R2-ENGINE-5858: the page's labels name section E +0, +4 and +0xc: monsters killed, players killed, deaths.

**Amended.** Section E +0x1c is the selected spell. Message 0x46 selector 4 toggles it. Party placement preserves it and the range routine reads it (R2-ENGINE-2042, R2-ENGINE-2995, R2-ENGINE-2692). [EXP-2404 Q5](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q5).

**Amended.** [EXP-2414](../experiments/EXP-2414-cited-asks-2d/EXP-2414.md) Q2 (High, EN = RU): a server load loses section E +0x1c. The loader stores the byte at +0x78 of the old block (`L2.14298`), later deletes that block and puts a new one at +0x1c4 (`L2.26569` to `L2.26570`). The maker `L2.14285` clears all 0xb8 bytes, and neither it nor any routine read after it (the direct calls from `L2.26555`, `L2.01668` and the unit's virtual +0x58 `L2.00318`; nine calls through pointers not followed) has an operand at +0x78 or unit +0x1c4. So the byte is 0 at the return, whatever the file holds, and the server loader's cell of the table holds only until then.

## ROM2 session messages after the record header (EXP-2222)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-530 | ROM2 client receivers dispatch on message byte +9 minus 3 through a byte table and an arm table (RU L2.00461 read here, EN L2.00466 at R2-ENGINE-1910); servers compare byte +4 first; the header selects nothing in the receive path read. | High / Medium | ● active (branch candidate) | [EXP-2222](../experiments/EXP-2222-rom2-session-messages/EXP-2222.md) question 1 |
| R2-SESSION-531 | ROM2 header bytes: +4 comes from sender state +0x298, +5 receives the L2.09382 result word (both zeroed on the raw fallback), +7 is copied slot to wire to record; +2 and +3 are not accessed in the windows read. | High / Medium | ● active (branch candidate) | [EXP-2222](../experiments/EXP-2222-rom2-session-messages/EXP-2222.md) question 2 |
| R2-SESSION-532 | ROM2 RU codec: the payload is XORed by R2.0145 (receive thread, and send when +0x4f0 is 4); selector 1 or 2 picks a model object for a bit-walk decoder L2.09383; the encode entry L2.09382 calls the compressor L2.09384. | Medium | ● active (amended) | [EXP-2222](../experiments/EXP-2222-rom2-session-messages/EXP-2222.md) question 3 |
| R2-SESSION-533 | ROM2 builders EN L2.01047 and RU L2.02566 fill a global message (+9, +7, +0xa, +0xe); RU calls bus send L2.00459, EN calls L2.00871; rel32 E8 and E9 scans find 18 sites per root, at most 12 prologues. | High / Medium | ● active (branch candidate) | [EXP-2222](../experiments/EXP-2222-rom2-session-messages/EXP-2222.md) question 4 |
| R2-SESSION-534 | ROM2 connection to map entry, EN: routines L2.03115 (type 4) and L2.09385 (type 0x39) each call L2.00871; the join L2.02723 sends type 6 before its hero test; callers and order of the exchange are Unknown. | Medium / Unknown | ● active (branch candidate) | [EXP-2222](../experiments/EXP-2222-rom2-session-messages/EXP-2222.md) question 5 |

### R2-SESSION-530

Dispatch after receipt. Paths below are under `experiments/EXP-2222-rom2-session-messages/evidence/`.

1. Client, RU `allods2.exe` receiver `L2.00461` (`nav/n1/listings/ru-client-head-L2.00461.txt`): the getter `L2.09386` on
   object `L2.03039` returns a message (`L2.09387`..`L2.09388`); it loads message byte +9 (`L2.09389`), subtracts 3
   (`L2.09390`), compares with 0xdc and jumps `ja` to the default (`L2.04265`, `L2.09391`), reads a byte table at
   `L2.00462` (`L2.04777`) and jumps through a dword arm table at `L2.00463` (`L2.04778`). This experiment has a head
   window for RU `L2.00461` only. EN `L2.00466` rests on R2-ENGINE-1910 at that claim's grade (byte table `L2.00467`,
   arm table `L2.00468`, bound 0xbe; High in the EN client head it read).
2. Population (derived from the committed opcode tables, `derived/optables.tsv`): RU client 221 table rows, 65 distinct
   arms, 153 rows on the modal arm L2.05857, from `nav/n2/data/ru-client-optable-L2.04778.tsv` (read here). The EN client
   rows (191 rows, 52 arms, 136 rows on the modal arm) and the EN server rows come from the committed data of EXP-2214
   (`derive.py`), not from a read of this experiment. 191 opcodes are common to both client tables; the RU table has 13
   more non-modal rows (`derived/en-ru-pairs.tsv`).
3. Server: RU `allods2.exe` dispatcher `R2.0119` (`nav/n1/listings/ru-disp-head-R2.0119.txt`) compares byte +4 with 1
   (`L2.09392`, `L2.06752`, `jl` at `L2.06753`) before the opcode tables; the table for byte +4 below 1 has 192 rows and
   31 arms in RU (30 non-modal rows, `derived/optables.tsv`). RU `a2server.exe` dispatcher `L2.09393`
   (`nav/n6/listings/ru-srv-disp-head-L2.09393.txt`) tests byte +4 against 1 (`L2.09394`, `L2.09395` `jl`): the
   1-and-above table has 60 rows and 18 arms through a 21-slot jump table, the below-1 table 207 rows and 32 arms. The
   factory head `L2.09396` (`nav/n6/listings/ru-srv-factory-head-L2.09396.txt`) has 126 rows and 6 arms; nothing reads it
   as a report. EN `L2.00171` (192 rows, 32 arms, 31 non-modal) rests on R2-ENGINE-413 at that claim's grade and on the
   EXP-2214 table; no EN server head window was read here.
4. Selection by the header: the receive path `R2.0143` to `R2.0141` to the queue
   (`nav/n3/listings/ru-recvloop-R2.0143.txt`, `ru-receivedata-R2.0141.txt`), the dispatcher heads of item 3 and the
   getter `L2.09386` (`nav/n2/listings/ru-getter-L2.09386.txt`, which calls `L2.09397`,
   `nav/n3/listings/ru-bus-msg-L2.09397.txt`) show no selection by a wire header byte. The dequeue `L2.09398`
   (`nav/n4/listings/ru-dequeue-L2.09398.txt`) and the factory `L2.09399` (`nav/n4/listings/ru-factory-L2.09399.txt`) read a
   byte of the record; which header byte it is was not decided here. R2-SESSION-004 shows the receive path ends in a
   queue without dispatch; the wire header fields read are length, codec selector, size and passthrough
   (R2-SESSION-003), and header bytes +2 and +3 are Unknown (R2-SESSION-531).
5. Forms searched: indirect jump through a byte-indexed table (scans `nav/n1/scans`, `nav/n7/scans`, `nav/n9/scans`),
   compare chains (`nav/n5/scans/ru-srv-cmp-dd-switch.txt`, `ru-srv-cmp-bf-switch.txt`), E8 call and dword references
   (`nav/n1/scans`, `derived/callsites.tsv`).

**Confidence.** High for the RU client shape and the RU table counts (head window and data read here). The EN client
shape and the EN table counts are at the grade of R2-ENGINE-1910 and the EXP-2214 data, not read again here. High for
the compare on byte +4 in the RU `allods2.exe` and RU `a2server.exe` heads; EN `L2.00171` at the grade of
R2-ENGINE-413. Medium for the server dispatchers as a whole: the table populations are counted from the committed
tables, the arm bodies are not read, and the byte +4 meaning is read only as a compare. Medium for "the header selects
nothing": the population is the windows of item 4, not a census.

**Unknown.** What byte +4 of the message object means (a source or direction value, not read), and the arm bodies of the
server tables. Run: start `a2server.exe` (RU root) with one client and break at `L2.09394` to log byte +4 per opcode.

**Amends.** None. Uses R2-ENGINE-1910, R2-ENGINE-413, R2-ENGINE-047, R2-SESSION-003, R2-SESSION-004.

**Evidence.** [EXP-2222](../experiments/EXP-2222-rom2-session-messages/EXP-2222.md) question 1; the listings and tables above.

### R2-SESSION-531

The wire header offsets after the DirectPlay and socket paths (R2-SESSION-003). Paths under
`experiments/EXP-2222-rom2-session-messages/evidence/nav/n3/listings/ru-receivedata-R2.0141.txt` (RU `allods2.exe`,
`ReceiveData` `R2.0141` and the send method that follows it) unless stated.

1. Receive: byte +4 is read at `L2.09400`, the size word +5 at `L2.09401`; when the selector is nonzero the decoder
   `L2.09402` is called (`L2.09403`) and the decoded record gets the passthrough byte copied from the wire byte +7
   (`L2.09404`, `L2.09405`). Nothing in this body reads +2 or +3.
2. Send method (same listing, from `L2.09406`): the wire record is allocated and zeroed (`L2.09407`, `L2.09408`, which
   stores 0 in the object's first two dwords, in header +5/+6 and +7, and stores nothing at header +0..+4 (the header
   starts at object +8, `L2.09409`): `nav/n5/listings/ru-record-init-L2.09408.txt` `L2.09410`, `L2.09411`, `L2.09412`,
   `L2.01035`), then byte +4 is stored from sender state `+0x298` (`L2.09413`, `L2.09414`). The encode entry `L2.09382`
   is called at `L2.09415` and `L2.09416` converts its result from a bit count to bytes (`L2.09417`; R2-SESSION-532).
   When those bytes are not below the raw size (`L2.09418`, `L2.09419`; `0x8f` is stored at `L2.09420` when the codec
   is not used), +4 and +5 are stored 0 (`L2.09421`, `L2.09422`) and the raw bytes are copied (helper `L2.09423` at
   `L2.09424`, not read); otherwise word +5 receives the `L2.09382` result (`L2.09425`, the low 16 bits) and the coded
   bytes are copied (`L2.09426`). Byte +7 is copied from the slot's header (`L2.09427`, `L2.09428`). On the receive
   side R2-SESSION-003 reads +5 as the codec input size; this claim does not settle how the two readings relate.
3. The length word +0 is stored by `SendData` `R2.0147` as record size minus 8 (`L2.09429`, `L2.09430`;
   `nav/n3/listings/ru-senddata-R2.0147.txt`). The check of the stored length against 142 on the receive thread is
   R2-SESSION-003 (High); this claim reads the store only.
4. Negative for +2 and +3: a scan of every committed window listing under `nav/n1`..`nav/n10` for byte or word operands
   `[reg+2]` and `[reg+3]` finds none. This covers 70 windows, not a census of the executable, so +2 and +3 stay Unknown
   (a dword store at +0 or a copy of the whole header would not show in that form).

**Confidence.** High for +0, +4, +5 and +7 in RU `allods2.exe` on the paths read. Medium for the same fields in `a2server.exe`
and EN (the receive side was read there by R2-SESSION-003; the send method was not read). Unknown for +2 and +3.

**Unknown.** Bytes +2 and +3. Run: a client and the server on one machine; hash the 8 header bytes of each recorded
record at `R2.0147` and at `R2.0141` and compare +2 and +3 across records.

**Amends.** None. Uses R2-SESSION-003 (the receive-side reads of +0, +4, +5 and +7 and the 142 check). Narrows
R2-SESSION-003 (+7 and +4 writer read on the send side).

**Evidence.** [EXP-2222](../experiments/EXP-2222-rom2-session-messages/EXP-2222.md) question 2.

### R2-SESSION-532

Codec, RU `allods2.exe`, two layers (the transport transform and the selector codec).

1. Transport transform `R2.0145(ptr, length)` (`nav/n3/listings/ru-xor-R2.0145.txt`): in chunks of at most 0x50
   bytes it XORs the bytes at `ptr` with a table at `L2.00364` (the table is a program table of 80 bytes; not copied
   here). It is its own inverse. The receive thread `R2.0143` calls it with pointer buffer+8 and length size-8
   (`L2.09431`, `L2.09432`, `L2.00365`) before `ReceiveData` (`L2.09433`). `SendData` calls it with the same arguments when
   state `+0x4f0` equals 4 (`L2.09434`, `L2.09435`) and otherwise calls `L2.09436` (not read).
2. Selector codec `L2.09402` (`nav/n4/listings/ru-unpack-L2.09402.txt`): argument selector 1 or 2 (`L2.09437`, `L2.09438`,
   `L2.09439`; any other value returns 0, `L2.09440`) picks the model object at `this+0x90` or `this+0xc94`. With
   `this+0x18ac` equal to 1 the input is copied and the model is updated by `L2.09441` over size/8 bytes
   (`L2.09442`..`L2.09443`); otherwise `L2.09383` decodes (`L2.09444`, `L2.09445`).
3. Decoder `L2.09383` (`nav/n5/listings/ru-decode-L2.09383.txt`): per output byte it walks a node structure one input bit at a
   time (`and edx,1` at `L2.09446`, `shr ecx,1` at `L2.09447`) until a node whose first dword is zero (`L2.09448`,
   `L2.09449`). The encoder `L2.09384` (`nav/n5/listings/ru-compress-L2.09384.txt`) emits bit codes into a 32-bit accumulator
   (`shl` at `L2.09450`, flush at `L2.09451`). The send method calls `L2.09382` (`L2.09415`), the encode entry
   (`nav/n4/listings/ru-pack-L2.09382.txt`): with `this+0x18ac` not 1 it calls the compressor `L2.09384` (`L2.09452`) and
   returns its result, a bit count (Medium: the compressor body was read for shape only). `L2.09416`
   (`nav/n4/listings/ru-pack2-L2.09416.txt`, called at `L2.09417`) converts a bit count to bytes (`sar 3`, plus one when
   the low three bits are nonzero). The raw fallback is taken when those bytes are not below the raw size (`L2.09418`,
   `L2.09419`; R2-SESSION-531), and word +5 receives the `L2.09382` result.
4. Model objects are built by `L2.09453` and `L2.09454` and updated by `L2.09441` (`nav/n6/listings`, `nav/n5/listings`);
   the table the model starts from is loaded by `L2.09455` (`nav/n7/listings/ru-codec-table-loader-L2.09455.txt`) and is
   described by its use only: its size and source are not stated here.

**Confidence.** High for the XOR body, its table address and the selector dispatch at `L2.09437`..`L2.09439`.
Medium for the XOR call arguments (the helpers `R2.0149` and `R2.0150` were not read here: the argument reading
depends on them as pointer and size accessors). Medium for the codec being a prefix-code walk with a per-model state
(the bodies of `L2.09441`, `L2.09453`, `L2.09454` and the compressor `L2.09384` were read for shape only).

**Older reading.** R2-SESSION-005 (High for the call position, the key table and the transform; Unknown for which
argument is the pointer) read the same call at `L2.00365` through the accessors: `R2.0149` returns `this+8` and the call
site adds 8, giving net displacement +16 for the pointer; `R2.0150` returns `*(this+0xa0)+8` and the call site
subtracts 8, giving net displacement 0. This card reads the arithmetic at `L2.09431`, `L2.09432`, `L2.00365` as buffer+8
and size-8 without reading the accessors. The two readings differ in what the accessors return and the committed
listings here do not settle it; the difference stays Unknown.

**Amends.** R2-SESSION-005: R2-SESSION-532 reads the call at `L2.00365` that R2-SESSION-005 read: pointer buffer+8 and length size-8 through the accessors `R2.0149` and `R2.0150` (Medium, accessors unread); the statement that the arithmetic does not match the +8/-8 reading is not supported for that call; the High for the transform, the table and the call position stands.

**Unknown.** The model's starting data and the exact code assignment; `L2.09436`. Run: encode a recorded record
with `R2.0147` in the original and compare its coded bytes with a re-implementation.

**Amended.** R2-SESSION-922: the client's own sender never packs (Medium); it decodes only a packet whose kind byte is not 0; the table loader `L2.09455` reads `Packer1.dat` and `Packer2.dat`, 256 counts each, and has no direct caller.

**Evidence.** [EXP-2222](../experiments/EXP-2222-rom2-session-messages/EXP-2222.md) question 3.

### R2-SESSION-533

Send path, RU `allods2.exe` `L2.02566` and EN `L2.01047` (`nav/n2/listings/ru-builder-L2.02566.txt`,
`en-builder-L2.01047.txt`).

1. Builder (`this`, opcode byte, dword, dword, object): it points at the global message (RU `L2.09278`, EN `L2.08388`),
   stores the opcode byte at +9 (`L2.09456`), the word at +7 from the object's word +4 or 0 (`L2.09457`, `L2.09458`), the
   first dword at +0xa (`L2.09459`) and the second at +0xe (`L2.09460`), then the RU builder calls the bus send `L2.00459` (`L2.09461`). The
   EN builder stores the first dword at `L2.09462` and the second at `L2.09463`, and calls `L2.00871` (`L2.09464`;
   `en-builder-L2.01047.txt`): the same shape in a 100-instruction window (`nav/n2/listings/en-client-send-L2.00871.txt`)
   and the twin named by R2-ENGINE-606 (Medium for the EN body).
2. Bus send RU `L2.00459` (`nav/n3/listings/ru-bus-send-L2.00459.txt`): with message word +7 zero it walks the player list
   (`this+0x18b8`) and calls each message's virtual method +8 with the player (`L2.09465`), otherwise looks the
   addressee up with `L2.09466` and calls the same method (`L2.09467`); type 0x64 is followed by `L2.09468`
   (`L2.09469`, `L2.09470`). The body of the virtual slot was read for one EN vtable only, `L2.09471` (stored by the
   message constructor `L2.09472`, `nav/n8/listings/en-msg-ctor-L2.09472.txt`), in three windows (`nav/n10`): slot +8
   `L2.02901` writes from message +9 through `L2.09473` (`L2.09474`). Medium, EN only; no RU slot body was read, and the
   payload layout per type stays Unknown.
3. Callers: rel32 E8 and E9 scans of the builders (`nav/n2/scans/en-callctx-L2.01047.txt`, `ru-callctx-L2.02566.txt`):
   18 rel32 call sites in each root; at most 12 distinct nearest `55 8b ec` prologues (11 prologues and one site with
   none within 8192 bytes); routines not decoded (`derived/callsites.tsv`). Dword references to the global message: EN
   21 hits at most 19 prologues, RU 28 hits at most 26 prologues, by the same nearest-prologue rule and the same
   limits (`derived/callsites.tsv`). A scan of stores of an immediate to byte +9 of any register
   (`nav/n6/scans/*-store-opcode-byte9.txt`) finds EN 139 and RU 166 sites, 78 and 104 distinct immediates, 33 and 56 of
   them at least 0x64 (`derived/senders.tsv`, per-site `derived/sender-immediates-*.tsv`). That scan counts stores
   to any message object, not only the builders, so it is not a caller count. The client send `L2.00871` is reached
   with such a store just before it (EN `L2.09475`, `L2.09476`, `L2.09477`).

**Confidence.** High for the RU builder body and its call of `L2.00459`. Medium for the EN builder body's call of
`L2.00871` (the same shape in a 100-instruction window, twin named by R2-ENGINE-606; the stores of the EN builder
are read in full). Medium for the bus send's virtual call and the EN slot body. Medium for the callers. Searched: rel32
E8 and E9 to `L2.01047` and `L2.02566` in the executable sections of both roots. Not searched: the builder addresses as
absolute dwords, dword tables, register and virtual calls. The census is a list of sites found, not of all callers.

**Unknown.** The payload layout of each message type (one EN vtable slot body was read in three windows). Run: log the
bytes after the 8-byte header at `R2.0147` for each type.

**Amends.** None. Uses R2-ENGINE-047, R2-ENGINE-1910, R2-ENGINE-413, R2-ENGINE-606.

**Evidence.** [EXP-2222](../experiments/EXP-2222-rom2-session-messages/EXP-2222.md) question 4.

### R2-SESSION-534

Exchange from connection to map entry, EN `allods2.exe`.

1. The EN routine `L2.03115` stores type 4 (`L2.09475`) and calls `L2.00871` (`L2.09478`); the next routine `L2.09385`
   stores type 0x39 (`L2.09476`) and calls `L2.00871` (`L2.09479`); the callers and their order are not read. The
   routine `L2.03115` ends with `ret 4` at `L2.09480` and `L2.09385` starts with `push ebp`, `mov ebp, esp`
   (`nav/n8/listings/en-client-send-type4-L2.03115.txt`).
2. The EN server join routine `L2.02723` (`nav/n8/listings/en-server-join-L2.02723.txt`) stores type 6 at `L2.09477` in
   a message object allocated by `L2.03261` (size `0x40f`, held at `[ebp-0x28]`; not the global message), sends it with
   `L2.00871` (`L2.09481`) and then tests the client's hero (`cmp dword ptr [ecx + 0x38], 0` at `L2.09482`). The join
   sends type 6 before it tests the hero. When the hero is absent the path calls a log routine (`L2.09483` with a string
   at `L2.09484`, 47 bytes), builds a text (string at `L2.09485`, 36 bytes) and calls `L2.00513` (`L2.09486`), then
   jumps to `L2.09487` (`L2.09488`), a target not read. The window is 120 instructions and ends at `L2.09489`
   (`decoded_end`), in the path for a client with a hero; no return of `L2.02723` is shown, so the refusal is read as
   the log and message calls and that jump.
3. Earlier claims: R2-SESSION-486 reads the join as returning early for a Player without a hero (R2-ENGINE-532, which
   reads the join body in EXP-2067: "when owner +0x38 (the hero) is null it logs and returns", High) and R2-ENGINE-615
   says the server sender of type 6 was not read (Medium). This read finds the sender of type 6 at `L2.09477` and its
   send before the hero test; it does not contradict the early return, which it shows only up to the jump at
   `L2.09488`.

**Confidence.** Medium for the two client routines' stores and calls and for the join's type-6 send and its order
before the hero test (read in one 120-instruction window). Medium for the refusal as the log and message calls and the
jump only. Unknown for the order across the whole exchange (the callers of `L2.03115` and `L2.09385`, who sends first
at connect, the first message after accept, which arm answers type 4) and for each handler's state change.

**Unknown.** Run: host `a2server.exe` (RU root) and connect one `allods2.exe` client with a hero; log opcode byte +9 at
`R2.0147` and at `R2.0141` per record in order and compare with the type-to-arm tables of R2-SESSION-530.

**Amends.** Narrows R2-ENGINE-615 (the server sender of type 6 is `L2.09477`) and R2-SESSION-486 (type 6 is sent before the hero test). Uses R2-ENGINE-532, R2-ENGINE-613.

**Evidence.** [EXP-2222](../experiments/EXP-2222-rom2-session-messages/EXP-2222.md) question 5.

## ROM2 town save: catalogue rebuild, selection keys and the REG signature check (EXP-2239)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-575 | ROM2 `ScenarioLoad` (EN and RU `Scenario.dll` D2.00103) rebuilds the available list D2.00105 from saved ids: kind 1 through D2.00014, any other kind through D2.00031 (kind 2 entries); an id with no catalogue match adds nothing. | Medium | ● active (branch candidate) | [EXP-2239](../experiments/EXP-2239-rom2-save-town/EXP-2239.md) questions 12 and 13 |
| R2-SESSION-576 | ROM2 `ScenarioLoad` (EN helpers read, RU body equal) then walks the new list by a saved current index and stores the node at D2.00007; an index equal to the length reads address 8, above it address 0 (EN); no null test. | Medium | ● active (amended, branch candidate) | [EXP-2239](../experiments/EXP-2239-rom2-save-town/EXP-2239.md) question 12, [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-577 | ROM2 EN town save writer L2.00860 and reader L2.02974 use directory Objects, keys Selection and Group%d (d 0..9): the writer stores lists via L2.11384, Group%d only if non-empty; the reader loads via L2.03129, slot +0x14(1) per hit (EN). | Medium | ● active (amended, branch candidate) | [EXP-2239](../experiments/EXP-2239-rom2-save-town/EXP-2239.md) question 3 |
| R2-SESSION-578 | ROM2 REG load EN L2.06955 compares the first dword with 0x31415926 (L2.11385); a mismatch calls L2.05734, which calls KERNEL32 RaiseException; RU L2.07158 compares the same and calls unread L2.11386; catching frame not read. | Medium | ● active (branch candidate) | [EXP-2239](../experiments/EXP-2239-rom2-save-town/EXP-2239.md) question 10 |

### R2-SESSION-575

Paths below are under `experiments/EXP-2239-rom2-save-town/evidence/`.

1. `ScenarioLoad` (export ordinal 13, `D2.00103`, 108 instructions to `ret 4` at `D2.00307`) reads a 0x1000-byte
   block, sixteen 0x14-byte slots in four rows of 0x50 bytes at `D2.00104`, and a count (`ebp-4`) through the
   stream's virtual read at +0x3c. It then clears the available list `D2.00105` (`D2.00034`), calls
   `D2.00005` and loops the count: each entry is built by `D2.00308`, filled from the stream by `D2.00108`,
   and its kind (`D2.00010`) is tested against 1 (`native/03-en-dll/code-D2.00103.txt`).
2. Kind 1 calls `D2.00014` with the id from `D2.00011`; any other kind calls `D2.00031`, which keeps catalogue
   entries of kind 2 (R2-SESSION-033). Each routine iterates the catalogue `D2.00032` with `D2.00296` and
   `D2.00111`, keeps entries whose kind is 1 (`D2.00014`) or 2 (`D2.00031`) and whose id equals the argument,
   and appends the entry to `D2.00105` through `D2.00033` unless `D2.00021` already finds it. A saved id that
   matches no catalogue entry reaches no append and no error path in either routine. Both windows are 37 instructions.
3. EN and RU windows of `D2.00103`, `D2.00014` and `D2.00031` are equal line for line
   (`derived/dll-equality.tsv`; counts in `derived/window-counts.tsv`). The EN `.text` has 8 `D2.00014` and 3
   `D2.00031` references (`derived/refs-census.tsv`). The helpers `D2.00021`, `D2.00033` and `D2.00296` are
   read in EN windows; their RU bodies are not read in this experiment.

**Confidence.** Medium: one window per routine; the kind values and the id source routine `D2.00011` are read as
calls only.

**Unknown.** What kinds 1 and 2 are named in the catalogue and which places have kind 2. Run: resave a town save
whose available list holds a kind 2 id and compare the saved ids.

**Amends.** Restates R2-SESSION-033 (kind routing, dedupe) at the window level and narrows its Unknown on unmatched keys: an id that matches no catalogue entry reaches no append and no error path in either routine. Uses R2-ENGINE-048, R2-ENGINE-147. States nothing above them.

**Evidence.** [EXP-2239](../experiments/EXP-2239-rom2-save-town/EXP-2239.md) question 13 (membership) and question 12 (saved ids naming no catalogue entry).

### R2-SESSION-576

1. After the loop of R2-SESSION-575 `ScenarioLoad` reads one more dword (`ebp-0x10`, the saved current index)
   and takes the list head with `D2.00296` (`[this+4]`, `D2.00309`). It advances with `D2.00111` while a
   counter differs from the index (`D2.00310`): `D2.00111` loads the node at the held position, stores the node's
   first dword as the new position and returns node + 8, with no null test. It stores `*D2.00110(position)` at
   `D2.00007`; `D2.00110` returns position + 8 with no null test (`native/04-en-dll/code-D2.00111.txt`,
   `code-D2.00110.txt`, 16 and 11 instructions; EN windows; the RU `ScenarioLoad` body is equal, the RU helper
   bodies are not read in this experiment).
2. An index equal to the list length leaves a null position, so `D2.00110` returns 8 and the store at
   `D2.00311` reads address 8. An index above the length faults in `D2.00111`. A negative index never equals the
   counter and walks to the null end. Inference (R2-SESSION-033 with R2-SESSION-034): the list was rebuilt by
   R2-SESSION-575, so ids that match no catalogue entry shorten it and can move a valid saved index out of range.

**Confidence.** Medium: read from the two helper windows and the caller; no run.

**Unknown.** Whether the exe catches the fault. Run: load a town save edited so the index equals the list length.

**Amends.** Narrows R2-SESSION-034's Unknown on excessive indices and the null cursor: an index equal to the list length reads address 8 at `D2.00311`, an index above it reads address 0 in `D2.00111` (EN windows). The absence of a range or null test is R2-SESSION-034 (High).

**Evidence.** [EXP-2239](../experiments/EXP-2239-rom2-save-town/EXP-2239.md) question 12.

**Amended.** [EXP-2408 Q25](../experiments/EXP-2408-runs-2d/EXP-2408.md#q25). EN, Medium for termination. On a normally unmapped low page the equal index gives an access violation reading address 8. There is no normal resume or chooser result at the read. The archive exception handler cannot recover this as error 5, 6 or 7. A process-wide handler remains unverified.

### R2-SESSION-577

1. The EN save writer `L2.00860` pushes `Selection` and `Objects` (`L2.11387`, `L2.11388`, `L2.11389`) and
   calls `L2.11384` on a list; then for each of ten groups with a non-empty list (`L2.03894`, 0x14 bytes per
   group) formats `Group%d` (`L2.11390`) and stores `Objects` the same way (`L2.11391`).
2. The EN reader `L2.02974` reads `Selection` and `Objects` with `L2.03129` (`L2.11392`), asks the object table
   (`L2.02998` on owner +0xd0 + 0x9d0) for each id and, when it finds a non-null object, calls its virtual slot +0x14
   with argument 1 (`L2.11393`..`L2.11394`); then it reads ten `Group%d` lists into a list object built by
   `L2.02709` (`L2.11395`..`L2.11396`). What the group restore does with them is read only to `L2.11397`.
3. RU is not read for this claim.

**Confidence.** Medium for the key names, counts and call shapes in one window each (EN).

**Unknown.** Which unit classes the found object belongs to (R2-ENGINE-670) and the group restore beyond `L2.03137` (R2-ENGINE-614). Run: save a town with a selection and a group, then load and observe the selection.

**Amends.** Narrows R2-SESSION-285 (writer keys, High) with the list store `L2.11384`, the skip of empty groups and the ten-group count; restates R2-ENGINE-614 and R2-ENGINE-1402 (reader arms) at Medium. Uses R2-ENGINE-670.

**Evidence.** [EXP-2239](../experiments/EXP-2239-rom2-save-town/EXP-2239.md) question 3 (`native/02-en/code-L2.00860.txt`, `code-L2.02974.txt`).

**Amended.** R2-ENGINE-3087 reads the EN reader from `L2.11392` to its return: an ID the lookup does not find is skipped in both loops, a found group member gets `L2.03137(d)` with no null test, and both ID lists are destroyed before the return. The Unknown on the group restore beyond `L2.03137` narrows to the body of `L2.03137`, which is unread.

**Amended.** R2-ENGINE-6149: the numbers a town file holds are those of the party units that stay on the client after a won mission.

### R2-SESSION-578

1. EN `L2.06955` reads four bytes into a buffer through the stream's virtual +0x3c and compares the first dword with
   `0x31415926` (`L2.11385`). On mismatch it pushes the string at `L2.11398`, builds an object with `L2.11399` and
   calls `L2.05734` with the type record `L2.11400` (`L2.11401`). RU `L2.07158` holds the same compare at
   `L2.11402`; on a mismatch the RU window pushes `L2.11403`, calls `L2.11404`, pushes the record `L2.11405` and
   calls `L2.11386`, which is not read.
2. `L2.05734` copies eight dwords from `L2.11406` to the stack and calls the import slot `L2.11407`, which is
   KERNEL32 `RaiseException` (`native/03-en-exe/code-L2.05734.txt`; `native/06-en-exe/importnames.tsv`).
3. The town branch `L2.02974` (funcinfo `L2.11408`, maxState 4) has 0 try blocks and the outer loader `L2.00289`
   (funcinfo `L2.11409`, maxState 5) has 1 (`native/04-en-exe/ehinfo.tsv`); whether that try block covers the call
   chain to `L2.06955` is not read.

**Confidence.** Medium for the EN signature compare and the raise; Unknown for the catching frame and for the RU mismatch arm.

**Unknown.** Run: load a town save with its first dword changed and note whether the game reports an error or exits.

**Amends.** Narrows R2-ENGINE-956's unread `L2.05734`: its body copies eight dwords from `L2.11406` and calls the `RaiseException` import (EN).

**Evidence.** [EXP-2239](../experiments/EXP-2239-rom2-save-town/EXP-2239.md) question 10.

## ROM2 town save: place rectangle and automatic-casting send sites (EXP-2240)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-595 | ROM2 `Scenario.dll` place record: D2.00017 stores arguments 1, 2 at +0, +4 and calls USER32 SetRect on +8 with (a3, a4, a3+a5, a4+a6); the found writers of the 16 bytes are this path and archive read D2.00108. | Medium | ● active (amended, branch candidate) | [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 9, [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-596 | EN L2.03117 and RU L2.01562 have three direct calls each. A delivered mission send takes priority over the saved automatic-casting byte on the path read (Medium). | Medium / Unknown | ● active (amended, branch candidate) | [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 3, [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-597 | ROM2 EN Hall rows: of adders L2.11410 (id, 1) and L2.11411 (id, 0) only L2.11410 is called, once at L2.11412 with id 1; appends L2.11413 and L2.11414 not censused for callers; array archive L2.11415 refills the rows. | Medium | ● active (branch candidate) | [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 4 |
| R2-SESSION-598 | ROM2 EN client cells: kind 1 holds a spell panel slot; kind 2 holds word +6, byte +0xa and bytes at pointer +0xc of an object from the list at panel +0x84, stored by L2.08769 (class and panel unread); a LOAD or section C refills them. | Medium | ● active (amended, branch candidate) | [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 5 |
| R2-SESSION-599 | ROM2 EN Player +0x10 and +0x14 are 0 from the constructor; join L2.00197 stores its first two arguments there, message dwords +0xa and +0xe at the one call L2.04452. | Medium | ● active (branch candidate, amended) | [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 6 |
| R2-SESSION-600 | EN R2.0026 with +0x5d8 other than 3 sends the application mask after type 4. Town paths L2.02974, L2.00860 and L2.00266 have no direct send. Return therefore keeps the current mask absent indirect writes (Medium). | Medium | ● active (amended, branch candidate) | [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 3, [EXP-2407](../experiments/EXP-2407-runs-2c/) |

### R2-SESSION-595

EN and RU `Scenario.dll`; listings under `experiments/EXP-2239-rom2-save-town/evidence/native/` (windows read there) and
reference and import-name reads under `experiments/EXP-2240-rom2-save-town-rest/evidence/native/05-*-dll/`.

1. `D2.00017` calls `D2.00087` on record +8, which returns its argument and stores nothing, then passes its six
   arguments to `D2.00086`.
2. `D2.00086` stores argument 1 at +0 and argument 2 at +4. It calls `D2.00312` on record +8 with argument 3,
   argument 4, argument 3 + argument 5, argument 4 + argument 6. `D2.00312` pushes them in that order behind the
   record +8 pointer to the import slot `D2.00313`, USER32 `SetRect` in both roots. Arguments 5 and 6 are added to
   left and top: left + argument 5, top + argument 6; the 52 constant tuples of R2-ENGINE-418 pass 0, 0 there. By the API's order +8 is left,
   +0xc top, +0x10 right and +0x14 bottom. The additions are 32-bit, with no clamp.
3. EN: 52 direct rel32 references to `D2.00017`, one to `D2.00086` (`D2.00314`), one to `D2.00312`
   (`D2.00315`) and two to `D2.00087`. Two dwords name the SetRect slot: `D2.00316`, inside `D2.00312`, and `D2.00317`, unread.
   RU: the bodies of `D2.00017`, `D2.00086`, `D2.00106` and `D2.00108` equal the EN ones, the `SetRect` slot has the same
   two dword rows, and the references to `D2.00017`, `D2.00086`, `D2.00087` and `D2.00312` and the body of
   `D2.00312` are unread. The accessor `D2.00107` is called from the two bodies named, `D2.00318` in writer
   `D2.00106` and `D2.00319` in reader `D2.00108`; no census of `D2.00107` exists in either root.
4. `D2.00106` sends record +4, +0 and the 16 bytes at +8 through archive slot +0x40. `D2.00108` requests 0x10 bytes
   into the accessor's pointer through slot +0x3c. No arithmetic on the 16 bytes lies in either body.
5. R2-SESSION-575 reads that `ScenarioLoad` adds catalogue nodes by ID. So the available list after LOAD points at the
   catalogue records of item 2. That the rectangle read by item 4 is then unused is inferred, not read.

**Confidence.** Medium. A store through a register other than these accessors and a pointer handed out by an export
were not censused; the 52 argument tuples are R2-ENGINE-418's subject and were not read again.

**Builds on.** R2-ENGINE-159, R2-ENGINE-418, R2-ENGINE-523, R2-SESSION-032, R2-SESSION-113, R2-SESSION-123,
R2-SESSION-127, R2-SESSION-575, R2-SESSION-033. R2-ENGINE-418 and R2-SESSION-123 read the type and ID stores and R2-SESSION-032 the writer
fields; items 2 and 4 repeat them. Full cards read: those the experiment page lists; for the others the sentences that name the address.

**Evidence.** [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 9.

**Amended.** [EXP-2408 Q14](../experiments/EXP-2408-runs-2d/EXP-2408.md#q14). EN, High on the ordinary successful catalogue path. A change to the saved place rectangle alone is discarded. The next save writes the selected catalogue object's rectangle. This test concerns the counted list, separate from the sixteen grid cells.

### R2-SESSION-596

Listings `experiments/EXP-2239-rom2-save-town/evidence/native/05-en-exe/code-L2.03117.txt` and `code-L2.01566.txt`; reference
rows `04-en-exe/refs-L2.03117.txt` and `04-ru-exe/refs-L2.01562.txt` there; frame rows
`experiments/EXP-2240-rom2-save-town-rest/evidence/native/05-en/frames.tsv` and `05-ru/frames.tsv`.

1. EN `L2.03117` fills a message with byte +9 = 0x46, word +7 = 0, dword +0xa = 3 and its argument at +0xe, then calls
   `L2.00871`. R2-ENGINE-2027 reads the RU twin `L2.01562` (`+0xa` = 3).
2. The EN receive arm at `L2.11416` calls `L2.01568`; on a nonzero result whose +0x34 is nonzero it stores a byte at
   [+0x34] +0x20 (`L2.08856`). The window starts inside its dispatcher; the subtype test is not in it.
   R2-ENGINE-361 and R2-ENGINE-1894 read the same arm, RU twin `L2.06073`, in the message handler `L2.00171`.
3. Direct call sites: EN `L2.11417`, `L2.11418`, `L2.11419`; RU `L2.11420`, `L2.09340`, `L2.01600`. The nearest
   preceding frame prologues are EN `L2.01501`, `L2.09266`, `R2.0026` and RU `L2.01502`, `L2.09274`, `R2.0023`. The RU
   site `L2.01600` is the excerpt of R2-SESSION-153.

**Confidence.** Medium for the sites (a linear rel32 scan; jumps and pointers give none) and the store. The frame
prologue is a byte search, not a function boundary.

**Unknown.** New-game ordering and the other 35 bytes outside the selected paths.

**Builds on.** R2-SESSION-150, R2-SESSION-152, R2-SESSION-153, R2-SESSION-163, R2-SESSION-164, R2-ENGINE-361, R2-ENGINE-613, R2-ENGINE-1894, R2-ENGINE-2020,
R2-ENGINE-2027, R2-ENGINE-2021, R2-ENGINE-2022, R2-ENGINE-1711, R2-ENGINE-1865 (not re-read). R2-ENGINE-2021 and R2-ENGINE-2022 read the EN Game Options sender `L2.09266`, a different sender from the mission-entry one. Full cards read: those the experiment page lists; for the others the sentences that name the address.

**Amended.** EN and RU town LOAD retains the saved mask on the paths read. Return keeps the current mask. Mission setup sends the application byte, which wins on delivery (EN R2-ENGINE-5280). [Static case 18](../experiments/EXP-2407-runs-2c/EXP-2407.md#q18) (Medium).

**Evidence.** [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 3.

### R2-SESSION-597

EN `allods2.exe`; listings `experiments/EXP-2240-rom2-save-town-rest/evidence/native/07-en` and `08-en`, reference rows `05-en` and `08-en`; committed listings
`EXP-2037 en-init-instance-L2.01428.txt` and `EXP-2148 en-ctor-L2.06085.lst`.

1. A row has 0x3c bytes or more: constructor `L2.11421` stores +0 = -1, +4 = 1, +8 = 0, +0x34 = 1, +0x38 = 0. `L2.11422`
   stores its first argument at +0 and its second at +4. Getters `L2.11423` and `L2.11424` return +0 and +4.
2. `L2.11410(id)` walks the rows at Hall +0x24; a row with +0 equal to id (`cmp`, `jne` at `L2.11425`) and a nonzero +4
   (`test`, `je` at `L2.11426`) makes it return 0. Otherwise it builds a row (id, 1), appends it through `L2.11413` and
   returns 1. `L2.11411(id)` is the same with +4 equal to 0 and a row (id, 0).
3. `L2.11410` has one rel32 reference, `L2.11412`, in the application initializer, which clears the Hall totals
   (`L2.04497`) and calls it with id 1. `L2.11411` has no rel32 reference and no dword reference.
4. Size setter `L2.11427` has four references: the Hall reader (`L2.11428`), the clear `L2.11429` (size 0, one call,
   `L2.11430`), the array archive `L2.11415` and the append `L2.11414`. No read body removes one row.
5. The fields select the display: `L2.11431` formats +0 into the string at `L2.10082` and loads a text when +4 is
   nonzero (`je` at `L2.11432`); when +4 is 0 it formats `L2.11433` and builds a 0x24-byte object stored at +8. The two
   strings were not read. Row +0x38 advances by 0x15 in `L2.11434` while it is below the text's count less 0x15.

From these two adders a run without a LOAD holds one row (1, 1); a save file's rows replace it. The appends through `L2.11413`
and `L2.11414` and the six accessor callers `L2.11435`..`L2.11436` (read as windows) were not censused for a row add. No read body ties a row to a campaign event.

**Confidence.** Medium: linear rel32 and dword scans; the append `L2.11413` itself and the clears were not censused for
callers, and stores through a copied array pointer were not searched. RU not read.

**Unknown.** Whether any route adds a second row. Run: EN, save in a town before and after a campaign win and after a
second new game; compare the pair count and the two dwords of each row.

**Builds on.** R2-ENGINE-775, R2-ENGINE-1067, R2-ENGINE-1089, R2-ENGINE-442, R2-SESSION-035, R2-SESSION-283, R2-SESSION-384.

**Amended.** R2-ENGINE-2567 censuses the appends `L2.11413` and `L2.11414` for callers and names the rows as document rows; R2-SESSION-663 states the new-campaign and after-load source.

**Evidence.** [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 4.

### R2-SESSION-598

EN `allods2.exe`; listings `experiments/EXP-2240-rom2-save-town-rest/evidence/native/07-en/code-L2.04364.txt`, `code-L2.08769.txt`, `code-L2.11437.txt`,
`code-L2.11438.txt` and `08-en/code-L2.11439.txt`; reference rows `05-en` and `08-en`.

1. R2-ENGINE-768 reads the cells as hotkey entries with kind 1 (`L2.04360(slot)`) and kind 2 (`L2.04361(object)`), and the
   kind-1 handler `L2.04364`. The kind-2 caller it left unread is the 0x417 arm of `L2.08769`: with flag argument 3
   nonzero (`je` at `L2.11440`) and a hit on an object of the list at panel +0x84, it stores the object through `L2.04361` at cell
   argument 2, clears word +0 of every other cell 0..8 that matches the same object (`L2.11439`) and calls `L2.04366` on app +0x450.
2. With the flag zero it scans the list for the first object that `L2.11439` matches to that cell, asks slot +0xa0 of the
   panel for (index, 1) and, when the result is nonnull, calls slot +0x7c of app +0xe0 with a number derived from it
   (`L2.03925`, less 1). That call was not read.
3. `L2.11439(object)` returns 1 when the object is nonnull, cell word +0 = 2, word +2 equals object word +6, dword +4
   equals object byte +0xa, and each of the +4 payload bytes at pointer +8 equals the object's bytes from pointer +0xc.
   So word +2 is the object's +6 word and the payload is its +0xc bytes. It is not an object key. No read body names the
   object an item, and the layout does not match the RU Item constructor stores read in the same experiment (+0xc is a word there, 0 at construction).
4. Rel32 references: `L2.04360` two, `L2.04361` one, `L2.11439` three, `L2.04362` three, clear `L2.04365` three (one is
   `L2.11441`, unread). A cold LOAD fills the cells with the reader `L2.00388` (R2-SESSION-036, R2-ENGINE-1403); the `.a2c`
   reader fills the same nine places from section C (R2-SESSION-515). By composition both restore kind, word and payload.

**Amends.** R2-ENGINE-768: the kind-2 caller `L2.04363` is read: a 0x417 arm of the routine `L2.08769` stores an object
through `L2.04361`; 768's reading of kind 2 as a unit group no longer rests on the record shape, and the receiver of
the object is not identified (the listing does not show that this arm is the 0x417 handler that `[app+0xe8]` receives).

**Confidence.** Medium: one language build; the hotkey arm `L2.11442` was taken from R2-ENGINE-768; the panel type behind
`L2.08769` was not identified; the raw rows at app +0x4dc are linear-decode rows.

**Unknown.** What slot +0x7c does with the recalled object. Run: EN, assign an item and a spell to two keys in a town,
save, restart the program, load and press both; compare the nine cells of a second save.

**Builds on.** R2-ENGINE-768, R2-ENGINE-1403, R2-ENGINE-1854, R2-SESSION-036, R2-SESSION-515.

**Amended.** R2-SESSION-662 narrows the item identity of the kind-2 object (Medium) and R2-ENGINE-2566 reads the setters: a cell cleared by word +0 keeps its length and payload.

**Evidence.** [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 5.

**Amended.** R2-SESSION-779: `L2.11441` is the cell constructor `L2.05276`, used by the list object constructor `L2.00529` for the nine cells; the cells are not written by a New Game, mission start or town entry routine in the 0x4dc displacement census (Medium).

### R2-SESSION-599

EN `allods2.exe`; `experiments/EXP-2240-rom2-save-town-rest/evidence/native/07-en/code-R2.0079.txt`, `08-en/disp-10.txt`, `disp-14.txt`, `derived/pair-stores.tsv`;
committed listings `EXP-2103 en-joinfn.txt` and `en-dispatch-L2.11443.txt`.

1. Constructor `R2.0079` stores 0 at +0x10 (`L2.11444`) and +0x14 (`L2.11445`).
2. Join `L2.00197`: after the heap Player routine `L2.00195` returns, it stores argument 1 at +0x10 (`L2.11446`), argument 2
   at +0x14 (`L2.11447`) and byte argument 5 at +0xa45, then jumps to `L2.11448`.
3. Its call `L2.04452` in dispatcher `L2.00171` is in the arm from `L2.11449`: argument 1 is message dword +0xa,
   argument 2 dword +0xe, argument 3 a string built from +0x16, argument 5 dword +0x12.
4. A linear decode holds 956 stores at displacement 0x10 and 651 at 0x14; 70 pairs lie within 24 bytes on one base
   register. The only pairs at L2.11450..L2.11451 are `L2.11446` and `L2.11444`, apart from an ebp pair at `L2.11452`.
   The others were not read; a store through a pointer to +0x10 or a block copy is outside the scan.
5. The Player serializer transfers the eight bytes (R2-ENGINE-675), so a LOAD restores the file's values.

A fresh record therefore holds the two message dwords of the join that made the Player, or 0, 0 on a path without
it. R2-ENGINE-306 reads the pair `0xf6d04773`, 4 as a privilege value on the RU dedicated server's Player +0x10; EN has no such
immediate (`08-en/refs-f6d04773.txt` is empty).

**Confidence.** Medium: the message's sender, its type byte and the client value were not read; RU was not read, and
R2-ENGINE-773 measures its join as different.

**Unknown.** The values the campaign start sends. Run: EN, two new games, save each at the first town, compare Player
+0x10..+0x17 in the two files.

**Builds on.** R2-ENGINE-137, R2-ENGINE-306, R2-ENGINE-675, R2-ENGINE-772, R2-ENGINE-773, R2-ENGINE-1842, R2-ENGINE-2071, R2-ENGINE-2072, R2-ENGINE-2157, R2-ENGINE-2070, R2-ENGINE-2073, R2-SESSION-131 (not re-read).

**Evidence.** [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 6.

**Amended.** R2-ENGINE-5850: the campaign start sends the 64-bit performance counter read by the character creation `L2.07250`.

### R2-SESSION-600

EN `allods2.exe`, a composition; the one listing read here is `EXP-2040 en-mission-entry-R2.0026.txt`
(`L2.11453..L2.05998`), with the site rows of R2-SESSION-596.

1. Byte-width stores to a +0x20 operand: the receive arm `L2.08856` is the one that stores a register value
   (R2-ENGINE-1894's census); 14 of its 17 sites write group records and 2 lie in constructors, one of them
   `L2.04510` (`L2.08855`), which the Player constructor calls (`L2.11454`). RU's value there is 0xff (R2-SESSION-152).
   LOAD transfers the byte in the 36-byte block (R2-SESSION-164).
2. Mission entry: no branch lies between `L2.11453` and the sender call `L2.11419`, which passes `[L2.01503]`, so when the type-0x04 send
   `L2.08389` runs the automatic-casting send runs. R2-SESSION-486 gives the argument of `R2.0026`, not of the send (the send passes `[L2.01503]`): 0 from the callers `L2.08391`, `L2.08392`,
   `L2.08393`, 1 from `L2.05478`, which lies beside the save driver `L2.00860`, and no 0x04 when application +0x5d8 is 3; whether a SAV LOAD runs `R2.0026` is open there. After it, when +0x5d4 is set, one tick
   `L2.03120` runs. R2-ENGINE-613 reads the same order.
3. The other two send sites are the key cycle `L2.11417` and the Game Options handler `L2.11418`. No direct site lies in
   the town branch `L2.02974`, the save driver `L2.00860` or the town display `L2.00266`.

By composition: when `R2.0026` runs with application +0x5d8 not 3, the application value is sent once the server takes
the message. The EN constructor value of the byte is not read (R2-SESSION-152's 0xff is RU). The callees of the three town
routines, `R2.0026` reached from `L2.05478`, the new game and the return to town are unread (the callers `L2.08391`,
`L2.08392` and `L2.08393` call the mission start), so the town value is Unknown. The other 35 bytes are outside this card.

**Amends.** R2-SESSION-153: the setup call is read as straight-line in EN. R2-SESSION-163: no direct send site lies in
the three town routines named.

**Confidence.** Medium for the direct sites in the three routines: a linear rel32 scan; indirect sends, callees of the town routines and dword stores over
the byte were not searched; the receive arm's subtype test is not read. A town action that opens Game Options sends. Unknown for the town value.

**Unknown.** Indirect writers and RU delivery timing.

**Builds on.** R2-ENGINE-361, R2-ENGINE-601, R2-ENGINE-613, R2-ENGINE-1403, R2-ENGINE-1894, R2-ENGINE-2027, R2-SESSION-150, R2-SESSION-152,
R2-SESSION-153, R2-SESSION-163, R2-SESSION-164, R2-SESSION-486, R2-SESSION-596.

**Amended.** R2-ENGINE-2838 re-reads the sender, its one call site, the arm and the join call in EN and adds the order of the creator call before mission entry on the departure path; the argument at the four call sites and the sender population stand as read in R2-SESSION-486.

**Amended.** EN and RU town LOAD retains the saved mask on the paths read. Return keeps the current mask. Mission setup sends the application byte, which wins on delivery (EN R2-ENGINE-5280). [Static case 18](../experiments/EXP-2407-runs-2c/EXP-2407.md#q18) (Medium).

**Evidence.** [EXP-2240](../experiments/EXP-2240-rom2-save-town-rest/EXP-2240.md) question 3.
**Amended.** R2-ENGINE-5280: the town route of a LOAD has no direct send, so the saved byte stays there (Medium).

**Amended.** `R2-ENGINE-5506` reads Player 0's byte in 25 original saves, none known as RU: 0xff in 5 town saves before the first mission, 0x19 in 6 later town saves and 14 mission saves.

**Amended.** A mission LOAD of a SAV runs `R2.0026` (R2-SESSION-486, [EXP-2409 Q30](../experiments/EXP-2409-runs-2e/EXP-2409.md#q30)); this closes the point that item 2 leaves open.

## ROM2 second-game save: Outpost Serialize and LOAD words (EXP-2242)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-635 | RU and EN Outpost SAV and LOAD transfer the Building words only (base, embedded 0x16 bytes at +0x4a, +0x40..+0x68 words); no word at +0x6c..+0xc8 is transferred; the LOAD route builds through the class record. | High / Medium | ● active (amended) | [EXP-2242](../experiments/EXP-2242-rom2-store-outpost/EXP-2242.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |

### R2-SESSION-635

RU and EN `allods2.exe`; row `building serialize L2.02582/L2.01659` (127 rows each, equal after masking) in `experiments/EXP-2242-rom2-store-outpost/evidence/derived/ru-en-pairs.tsv`; `evidence/native/08`, `09`.

1. Both roots. Outpost Serialize (vtable slot 2) calls Building Serialize only (R2-SESSION-502). Building Serialize (RU `L2.02582`, EN `L2.01659`) calls the base Serialize (RU `L2.01164`, EN `L2.03196`), then the embedded transfer (RU `L2.04277`) on +0x4a for 0x16 bytes, then transfers the byte +0x40, the words +0x42, +0x44 and +0x46, the byte +0x48, the bytes +0x60 and +0x61 and the dwords +0x64 and +0x68.
2. LOAD direction. After the reads the routine sets +0x3c = 0 when +0x40 is 0 and otherwise calls `L2.11735`. The base load arm reads +4, +8, +0xc (word), +0xe (word), +0x18 (word, then zeroed), +0x1c, the saved self address and the saved owner at +0x14, and a 12-byte sub-object at +0x10 (R2-ENGINE-1398, R2-SESSION-314, R2-SESSION-325).
3. Not transferred. No store, read or transfer of +0x6c..+0xc8 (the lists +0x6c and +0x8c, +0xac, +0xb0, +0xb4, +0xb8, +0xbc, +0xc0, +0xc4, +0xc8) appears in Building Serialize or in the Outpost slot 2. The LOAD route builds the object through the class record (R2-SESSION-503), so those words hold the constructor, init and pass values of R2-ENGINE-2484 (item 5 there: +0xb0 and +0xb4 depend on a matching type-10 entry; +0xbc is RU only) until the tick or a load-side hook sets them.
4. Population. The base Serialize body and the embedded transfer were taken from R2-ENGINE-1398 and R2-SESSION-325 and the committed listings, not re-read in full. Slot 1 is read in R2-SESSION-563 (no archive call) and slot 5 in R2-ENGINE-510 (it writes +0xc0 and +0xb4 only); slot 14 is unread.

**Confidence.** High for the Building Serialize words in both roots (equal after masking). Medium for the whole-object statement: the base arm is taken from older claims and slot 14 is unread.

**Unknown.** Whether slot 14 restores +0xac, +0xb0 or +0xb4. Run: RU original, save and load a mission with an Outpost, read the 0xcc object after the load.

**Builds on.** R2-ENGINE-510, R2-ENGINE-618, R2-ENGINE-1221, R2-ENGINE-1222, R2-ENGINE-1398, R2-ENGINE-1817, R2-ENGINE-1818, R2-ENGINE-2372, R2-ENGINE-2484, R2-ASSET-120, R2-ENGINE-1670, R2-SESSION-314, R2-SESSION-325, R2-SESSION-502, R2-SESSION-503, R2-SESSION-563.

**Evidence.** [EXP-2242](../experiments/EXP-2242-rom2-store-outpost/EXP-2242.md) question 3; `evidence/native/08`, `09`; the Building Serialize listings are the committed EXP-2237 `native/19/code-L2.02582.txt` and EXP-2078 `evidence/derived/code/en-building-serialize-L2.01659.txt`.

**Amended.** [EXP-2408 Q10](../experiments/EXP-2408-runs-2d/EXP-2408.md#q10). EN, Medium assuming no separate relink. No replacements after 240 passes even if the countdown expires. A surviving group can block respawn and its later death supplies no template to the empty lists. RU agrees on the latch, countdown and constant slot 14. The initial countdown is unspecified.

## ROM2 mission-save LOAD sections and precedence (EXP-2245)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-660 | ROM2 EN mission-save LOAD order: envelope and document (`L2.00289`, `L2.00243`); reopen at blobEnd+256 for REG InBattle; after the client map, REG store, Hall pairs, Scenario record, nine cells, then the REG keys. | High / Medium | ● active | [EXP-2245](../experiments/EXP-2245-rom2-town-save/EXP-2245.md) |
| R2-SESSION-661 | ROM2 EN mission-save LOAD: no direct call on the load path fills an object list from the scenario map (map object, terrain and compiler bodies unread); file cell records go over the terrain; REG Character/Name overwrites the `Self` copy. | Medium | ● active | [EXP-2245](../experiments/EXP-2245-rom2-town-save/EXP-2245.md) |

### R2-SESSION-660

Composition of published claims with one committed call table (`evidence/derived/q3-mission-entry-calls.tsv`, generated by `evidence/derive_q3.py` from the EXP-2078 listing of EN `R2.0026`). EN addresses; RU twins are masked-equal in the entry (R2-ENGINE-1644, R2-ENGINE-613) and are not re-read.

1. Entry `L2.00826` copies `Self` to app +0x460, sets mode 2, creates the server `L2.01003(2)` (`L2.01005`), runs LOAD `L2.00289` (`L2.01093`, step 2), then calls the session load `L2.01829` (`L2.11986`), then `L2.01830` (EN listing of EXP-2195); a nonzero `CurrentState/InBattle` calls the mission entry `R2.0026(1)` (R2-ENGINE-1644, R2-ENGINE-601, R2-ENGINE-723).
2. Server load `L2.00289`: magic `0x26677342`, version at least `0x0BAD0002`, blobEnd discarded, blob read and decoded through `L2.02973`, document routine `L2.00243` in load direction at `L2.05129` (R2-ENGINE-723, R2-SESSION-283).
3. The document in file order (R2-ENGINE-1220, R2-ENGINE-616, R2-ENGINE-2564): head, Players (`L2.03888`), dead list, worldPresent byte; when nonzero the registry add of unit records (`L2.00202`), Buildings (`L2.03170`), SpellEffects (`L2.03171`), the scenario map object (`L2.02484`), terrain (`L2.03173`, then cell records `L2.03176`), when `[L2.01066]` is null (`L2.11987` compare, `L2.11988` jump over; R2-ENGINE-1220 step 7) the session constructor `L2.03177` and `L2.01736` (what `[L2.01066]` holds at a menu LOAD is Unknown), the Sacks (`L2.06949`), the caster list (`L2.06950`), the script compile (`L2.00201`) and the map free (`L2.03168`); then post-load slots, the two sentinel words and the 400-byte trailer (`L2.03892`).
4. `L2.01830` reopens at blobEnd + 256 and loads the REG store only to read `CurrentState/InBattle` (R2-ENGINE-601).
5. The mission entry sends packets, waits for the type 6 client map, then (`L2.11989..L2.11990`) constructs a file object, opens, seeks twice around one read, reads the REG store (`L2.06955`, `L2.11991`), the Hall pair rows and the two final dwords (`L2.00383`, `L2.04494`), calls the Scenario record reader through `[L2.00393]` (`L2.00397`), reads nine cells in a loop to index 9 at app `+0x4dc + 12i` (`L2.00388`, `L2.11992`) and closes (`L2.11990`); then it reads `CurrentState/InBattle` again (`L2.11993..L2.11994`) and the REG keys through `R2.0113`, `L2.03130` and `L2.03129` (`L2.11994` onward) in the order of R2-ENGINE-614 (name, GameOptions, View, SpellBook, Selection, Group0..9, Inventory, Projectiles, Fog).

The document is read through the server archive. The REG store is read twice (steps 4 and 5; R2-SESSION-578 for the signature test). Pairs, Scenario record and cells are read once, in the order REG, pairs, Scenario, cells.

**Confidence.** High for the call order inside the read bodies (committed listings of `L2.00243`, `L2.00289` and the mission entry, plus pass 8 and 9 listings). Medium for the identity of the Scenario record reader (stored at run time, R2-ENGINE-1403), for the Players and dead-list readers by name (R2-ENGINE-616) and for the town branch being a different tail reader.

**Unknown.** The Scenario record reader's body and what it changes; behaviour on a short file (R2-SESSION-384).

**Builds on.** R2-ENGINE-601, R2-ENGINE-613, R2-ENGINE-614, R2-ENGINE-616, R2-ENGINE-723, R2-ENGINE-1220, R2-ENGINE-1403, R2-ENGINE-1644, R2-ENGINE-2564, R2-SESSION-283, R2-SESSION-284, R2-SESSION-578, R2-SESSION-384.

**Evidence.** [EXP-2245](../experiments/EXP-2245-rom2-town-save/EXP-2245.md) question 3; `evidence/derived/q3-mission-entry-calls.tsv`; `evidence/native/08-en`, `09-en`.

### R2-SESSION-661

The precedence between a file section and a second source, over the objects the read bodies name:

- Objects. The map build `L2.00186` (type 4, 9 and 10 stages) has one direct call site, in the map caller's zero arm (R2-ENGINE-152, R2-ENGINE-2564); the menu LOAD entry calls `L2.00289` itself and does not pass through the map caller (R2-ENGINE-411). The scenario map object (`L2.02484`, constructed from the scenario name, R2-SESSION-018) is passed to the terrain (`L2.03173`) and the script compile (`L2.00201`) and is freed (`L2.03168`, R2-ENGINE-616); those bodies and `L2.02484` are unread. The Units, Buildings, SpellEffects, Sacks and caster list calls take the file's records. No direct call on this path fills an object list from the scenario map (a census of direct calls; the unread bodies may do so).
- Terrain cells. The cell object is built from the scenario map and the document's cell records are read into it afterwards (R2-ENGINE-1220 steps 5 and 6; R2-ENGINE-759: SetAt with no key test, P1 and P2 from the key list, P0 never saved), so a cell the file lists takes the file's P1 and P2 and a cell it does not list keeps the scenario's.
- Name. The load entry stores `Self` into app +0x460 (R2-ENGINE-723); the mission entry then reads REG `Character/Name` with default "No name" into app +0x460 and zeroes +0x47f (`L2.11995..L2.11996`, `q3-mission-entry-calls.tsv`). The REG value overwrites the `Self` copy; a REG with no Name passes the default "No name" (the string getter `L2.03130` is unread, so the fallback rests on the default argument).
- Selection and groups. The REG Selection and Group arrays set the selection slot only for IDs found in the client unit list (R2-ENGINE-614), after the document built the units; the document carries no client selection in the bodies read.

**Confidence.** Medium: the object statement is a direct-call census (indirect calls, the Scenario record reader and `L2.11951` are unread); the name rule reads one store pair in a committed listing (High for that pair); which cells the saved key list covers was not run on a save.

**Unknown.** What the Scenario record reader overwrites and whether it names objects the document also names. Run: EN original, load one mission save twice with the Scenario-bank bytes changed in a copy of the file and compare the town data.

**Builds on.** R2-ENGINE-152, R2-ENGINE-411, R2-ENGINE-614, R2-ENGINE-616, R2-ENGINE-723, R2-ENGINE-759, R2-ENGINE-1220, R2-ENGINE-2564, R2-SESSION-018, R2-SESSION-660.

**Evidence.** [EXP-2245](../experiments/EXP-2245-rom2-town-save/EXP-2245.md) question 3; `evidence/derived/q3-mission-entry-calls.tsv`.

## ROM2 final shortcut records (EXP-2245)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-662 | The nine final ROM2 EN records are hotkey entries for F4..F12: kind 0 empty, kind 1 a spell-book slot index, kind 2 a copy of a +0x84 list object's word +6, count and payload (item identity Medium); LOAD refills them unchecked. | High / Medium | ● active (amended) | [EXP-2245](../experiments/EXP-2245-rom2-town-save/EXP-2245.md) |

### R2-SESSION-662

Composition of R2-ENGINE-768, R2-SESSION-036, R2-SESSION-515, R2-SESSION-598 and R2-ENGINE-2566, with EN pass 11 and 12 reads. EN addresses.

- Position. The nine records are the last section of the physical tail after the Scenario record (R2-SESSION-283, R2-SESSION-660). In memory they are nine 12-byte cells at app +0x4dc + 12i; key `0x73 + g` (VK_F4..VK_F12) selects cell g (R2-ENGINE-768).
- Record. Word +0 is the kind, word +2 the value, dword +4 the payload length n, then n bytes (R2-SESSION-036, R2-SESSION-515). Nine records with n = 0 are 72 bytes.
- Kind 1 (spell). Written by `L2.04360(s)`; `s` is a spell-book panel slot index: the cursor slot `L2.02147` of the hovered cell or the panel's `+0x60` (the 0x417 arm of `L2.04364`, R2-ENGINE-768). The record holds the slot, not a spell ID or a spell row. Recall sends message 0x417 (g, flag) to the panel at `[app+0xec]`, whose slot table gives the row (R2-ENGINE-768, R2-ENGINE-766).
- Kind 2 (object of the +0x84 list; item identity Medium: the word +6 is read by the kind getter in the recall path, the layout differs from the RU Item constructor stores of R2-SESSION-598 point 3, and the panel class is unread). Written by `L2.04361(object)` from the 0x417 arm of `L2.08769`, whose vtable slot is the dword at `L2.11997` (`11-en/refs-L2.08769.txt`); `L2.04364` is the dword at `L2.11998` (`refs-L2.04364.txt`). The object is an entry of the list at panel +0x84; the getter `L2.03925` returns `(w >> 8) & 0xf` of the word +6 of any object (`11-en/code-L2.03925.txt`, R2-ENGINE-2061), and its use on the +0x84 entry is the number derived from the entry in the recall path (R2-SESSION-598, the call unread). `L2.04361` copies word +6, the count byte +0xa and the bytes at pointer +0xc. The record holds a value copy of the entry, not a pointer or an item ID. The match `L2.11439` compares word +2, the count and every payload byte (R2-SESSION-598). That the +0x84 entries are item entries rests on two facts (Medium): `L2.08769` lies in the address range of the base panel methods `L2.07502` and `L2.01883`, whose list at +0x84 R2-ENGINE-1353 gives to the deal table, and the entry word +6 is read by the item kind getter. The panel class of `L2.08769` was not named.
- Restore. LOAD frees each old buffer, reads the two words, the length and the bytes into a fresh buffer (`L2.00388`, R2-SESSION-036; the loop to 9 at `L2.11992`, R2-SESSION-660). It makes no call to `L2.04366`, runs no check of kind, slot or payload, and sends no message. The record acts only at the next press of the key: kind 1 sends the slot to the book panel; kind 2 asks the panel to find the first list entry equal to the record and, on a hit, calls slot +0x7c of the object at app +0xe0 (R2-SESSION-598, the call unread).
- Stale payload. See R2-ENGINE-2566: a record can carry kind 0 or 1 with a nonzero payload.

**Confidence.** High for the layout, the setters, the loop and the absence of a check in the LOAD reader. Medium for the spell binding by slot (the slot-to-row table is R2-ENGINE-766's) and for the item identity of the kind-2 object (one language build; the panel class is not named; the recall target at app +0xe0 slot +0x7c is unread).

**Unknown.** The panel class of `L2.08769`; the target of slot +0x7c; the content of a save's cells. Run: EN original, in a town assign one spell and one item to two keys, save, restart the program, load and press both keys.

**Amends.** R2-SESSION-598: its statement that no read body names the kind-2 object an item is narrowed to Medium: the method lies among the base panel methods of the +0x84 list and the word +6 is read by the kind getter in the recall path; the layout still differs from the RU Item constructor stores (R2-SESSION-598 point 3), so the item identity is not settled.

**Builds on.** R2-ENGINE-766, R2-ENGINE-768, R2-ENGINE-1353, R2-ENGINE-2061, R2-ENGINE-2566, R2-SESSION-036, R2-SESSION-283, R2-SESSION-515, R2-SESSION-598, R2-SESSION-660.

**Evidence.** [EXP-2245](../experiments/EXP-2245-rom2-town-save/EXP-2245.md) question 5; `evidence/native/11-en`, `12-en`.

**Amended.** R2-ENGINE-3088: the panel of `L2.08769` is the object at app `+0xe8` (vtable `L2.14512`, built at `L2.14631`, stored at `L2.14513`), the receiver of the key's kind-2 message; its recall arm is read. The class name, the item identity and the target of slot `+0x7c` stay Medium or Unknown as above.

**Amended.** R2-SESSION-779: the cells are not written by a New Game, mission start or town entry routine in the 0x4dc displacement census (Medium).

## ROM2 Hall pair rows in a save (EXP-2245)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-663 | ROM2 EN pair rows in a save are the Hall document rows: u32 count, then (id, flag) per row, then Hall +4 and +8; a new campaign writes the one startup row (1, 1) and New Game keeps rows; a load replaces them with the file's. | Medium | ● active (amended) | [EXP-2245](../experiments/EXP-2245-rom2-town-save/EXP-2245.md) |

### R2-SESSION-663

Composition of R2-ENGINE-2567, R2-SESSION-035, R2-SESSION-384, R2-SESSION-597 and the physical-tail claims R2-SESSION-076 and R2-SESSION-238. EN addresses; RU not read.

- Entry fields. A saved row is two u32: +0, the document number, and +4, the flag (nonzero: shown as `main\text\Docs\%d.txt`; zero: as `graphics\interface\Docs\%d.bmp`; R2-ENGINE-2567). The 60-byte runtime row has 52 more bytes that the pair helpers do not transfer (R2-SESSION-035); the constructor stores +0 = -1, +4 = 1, +0x34 = 1 (R2-SESSION-597).
- Position. The pair section follows the REG store and precedes the Scenario record (R2-SESSION-283, R2-SESSION-660): u32 count, the rows, u32 Hall +4, u32 Hall +8 (R2-SESSION-384). Hall +0 is not written.
- New campaign. The application initializer calls the adder with id 1 once at startup (`L2.11412`), so the Hall holds one row (1, 1) before any load. The New Game arm calls the totals clear `L2.04497` (Hall +4 and +8 = 0) and `L2.06111(1)` (Hall +0 = 1) and no row routine (R2-ENGINE-2567). A save written in that state carries count 1 and the row (1, 1). All nine frozen EN saves hold count 1 (R2-SESSION-238) and the four measured tails hold (1, 1) (R2-SESSION-076).
- After a load. The reader sets the array size to the file's count (size 0 frees the rows; growth within capacity constructs the rows between; the other branches of the size setter are unread, R2-ENGINE-2567) and then overwrites +0 and +4 of every row, then Hall +4 and Hall +8 (R2-ENGINE-775, R2-SESSION-035). The startup row is replaced by the file's rows (Medium: the shrink and equal-size branches are unread); a file count of 0 frees the rows. A New Game after a load keeps the loaded rows, since no row routine runs there (Medium: direct references only).
- Count. Count is the array size: 1 after startup; the file's count after a load; no other add route is found (R2-ENGINE-2567).

**Confidence.** Medium. The writer and reader bodies are High (R2-SESSION-384, R2-SESSION-035); the claims about New Game keeping rows and about the absence of another add route rest on direct-reference censuses, with the callees of the New Game arm other than `L2.04497` and `L2.06111` and the array archive's caller unread, and the size setter's shrink, equal-size and above-capacity branches unread. The one startup row holds in a fresh process only.

**Unknown.** How a campaign step adds a second document, and whether New Game after a load keeps the loaded rows. Run: EN original, load a save with a second row, start New Game, save, and compare the pair count.

**Builds on.** R2-ENGINE-775, R2-ENGINE-2567, R2-SESSION-035, R2-SESSION-076, R2-SESSION-238, R2-SESSION-283, R2-SESSION-384, R2-SESSION-597, R2-SESSION-660.

**Evidence.** [EXP-2245](../experiments/EXP-2245-rom2-town-save/EXP-2245.md) question 6; passes 13 to 15.

**Amended.** R2-ENGINE-4200: the size setter's other branches are read, so a LOAD leaves exactly the file's rows (High for the setter); the RU `a2server.exe` adder callers are scanned.

## ROM2 random state in a mission save (EXP-2245)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-664 | A ROM2 EN mission save holds no random state: no document field or tail record is read from the CRT state, LOAD reseeds it from `timeGetTime` at server creation, and no restore of the draw sequence is found in the paths read. | Medium | ● active (amended) | [EXP-2245](../experiments/EXP-2245-rom2-town-save/EXP-2245.md) |

### R2-SESSION-664

Composition of R2-ENGINE-2568 with the writer claims. EN addresses; the RU part is the constructor and creator callers only (equal in shape, 133-instruction constructors); the RU load entry chain is unread.

- Record and field. The generator searched is the CRT state of `allods2.exe`; `Scenario.dll` and `a2server.exe` were not searched for a second generator. Its only holder found is the dword at `[getptd()+0x14]`, 32 bits wide (R2-ENGINE-2568). The document writer takes its head from server +4, +0, +0x90, +0x174..+0x1a0, +0xd4 and +0xd8 and the trailer from `[server+0x170]` (R2-SESSION-284); the tail is REG, pair rows, Scenario record and the nine cells (R2-SESSION-283). No writer in those reads takes a value from srand or the core; the only direct accessors of +0x14 are srand and the core (R2-ENGINE-2568). So no saved field is the state. Whether a head dword holds a value drawn from the generator is not excluded: the sources of the eleven head dwords are Unknown (R2-SESSION-284).
- Restore or reseed. The load entry `L2.00826` sets mode 2 and calls the creator `L2.01003(2)` (`L2.01005`), which allocates 0x1d0 bytes, runs the server constructor `L2.01359` and then init (R2-ENGINE-296, R2-ENGINE-2568); the constructor calls the seed routine, which calls srand with `timeGetTime()`. The load route `L2.00289` follows at `L2.01093` (EN listing of EXP-2195). So the state at the document read is a fresh time seed. The map-load method's seed `L2.04713` is not on the load route: the load entry calls `L2.00289` itself, and the only other caller of `L2.00289` is `L2.01828` inside the map caller (`04-en/refs-L2.00289.txt`).
- Mission entry. The mission entry calls the map caller only for argument 0 (R2-ENGINE-613) and so does not seed on the load path.

So after a load through the paths read, the draw sequence depends on the time of server construction, not on the saved game. Two loads of one file diverge in every draw that runs after the document is read, unless a path outside the read bodies stores the seed (the srand caller EN `L2.11981`, RU `L2.11984`, is unread).

**Confidence.** Medium. High for the call chain, the constructor and the accessor census in both roots; Medium for "no saved field is derived from a draw" (head sources unread) and for the path completeness (indirect calls, `L2.11981`, the block's initial state and the unread callees of the load entry).

**Unknown.** Later writes to the eleven head dwords and any dependence on draws. Run: EN original, save once, load the same file twice and issue the same first order, comparing an effect that draws a random number (a Summon cast, R2-ENGINE-790) in both loads.

**Builds on.** R2-ENGINE-296, R2-ENGINE-411, R2-ENGINE-613, R2-ENGINE-790, R2-ENGINE-960, R2-ENGINE-2564, R2-ENGINE-2568, R2-SESSION-283, R2-SESSION-284, R2-SESSION-329.

**Amended.** R2-ENGINE-2830 reads the srand caller EN `L2.11981` (RU `L2.11984`): a this-call routine whose srand argument is the return value of a helper `L2.12872(0)` (RU `L2.12886`), which R2-ENGINE-1246 reads as `time(0)`; the callers of the routine are not scanned.

**Evidence.** [EXP-2245](../experiments/EXP-2245-rom2-town-save/EXP-2245.md) question 7; passes 16 to 20.

**Amended.** R2-ENGINE-4987: LOAD builds the AI machine at `L2.06948`, which calls srand(time(0)); the stream after LOAD starts from UNIX seconds, not from the timeGetTime seed.

**Amended.** The EN server constructor zeros all eleven saved header dwords and the 400-byte trailer. Later draw-dependent writes remain Unknown. [EXP-2404 Q16](../experiments/EXP-2404-gaps-2c/EXP-2404.md#q16).

## ROM2 mission save with casters and the Hall document rows (EXP-2247)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-665 | ROM2 EN mission-save LOAD restores casters without starting casts; the next tick that passes the turn test starts one cast per caster with a pick survivor, from saved Q +0x14, +0x3c, block bytes, `[Session+0xf8]`, the pick. | Medium | ● active (amended) | [EXP-2247](../experiments/EXP-2247-rom2-hall-casters/EXP-2247.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-666 | ROM2 by direct E8 or E9 references and dwords in the EN and RU `allods2.exe` images, no routine adds a second Hall document row after (1, 1); a save with one carries both. Array growth and `a2server.exe` callers unscanned. | Medium | ● active (amended) | [EXP-2247](../experiments/EXP-2247-rom2-hall-casters/EXP-2247.md) |

### R2-SESSION-665

Composition of R2-ENGINE-2615, R2-ENGINE-2616, R2-ENGINE-2617, R2-ENGINE-2564, R2-ENGINE-2565, R2-ENGINE-1561 and R2-ENGINE-1740. EN addresses; the RU consumer is the twin of R2-ENGINE-1007.

- Load. The reader empties the caster list `[Session+0x7c]+0x10` (R2-ENGINE-2616), reads a count and creates each caster through the class record `L2.12040`: the routine at record +0xc, when nonzero, runs first (value unread; that it is the caster constructor is an inference), then the serializer reads the radius byte +0x3c, the 6-byte block (spell, power, x, y and two further bytes) and the owner key +0x14 (R2-ENGINE-659, R2-ENGINE-1006, R2-ENGINE-2394). No direct call from the load route reaches the caster stage (R2-ENGINE-2564).
- Effects. No call that builds an effect object is found in the caster create path read (`L2.11951`, `L2.03455`, `L2.12042`) or in the caster constructor read in R2-ENGINE-1006; the record's factory is not read. The default constructors that run for saved effect records store constants and register nothing within the windows read (R2-ENGINE-2617).
- Start. The only direct caller of the consumer is the turn routine (R2-ENGINE-2615). The tick test is `(Session+4) & 15 == 6` (R2-ENGINE-1562), so a cast starts on the first such tick after the load. The consumer reads the saved Q +0x14, +0x3c and block bytes, the session table `[Session+0xf8]` (fill unread) and the pick (`L2.05969`, R2-ENGINE-2506; `L2.05952`, R2-ENGINE-1008), and compares no timer or count in its own window (R2-ENGINE-2615); "one cast per caster per turn" is no stronger than R2-ENGINE-1562 (RU) and the EN twin by mask; each pick survivor gets one cast Unit built by `L2.03574` or `L2.03575` into `L2.07199` (R2-ENGINE-1561, R2-ENGINE-1740). The Unit is the spell effect's source: the spell effect objects are made when that Unit's cast applies, not by a constructor at load.
- Not restored. The cast Unit of a cast in flight is not part of the caster list; whether a save holds it is not read here.

**Confidence.** Medium. The consumer, the create path and the constructors are read (High for bodies); the order of the chain rests on the committed tick and turn listings and the archived clock in the first dword, and on the inference that the record's factory is the caster constructor.

**Unknown.** Cast in flight, table construction and the number of setup ticks before player input.

**Builds on.** R2-ENGINE-659, R2-ENGINE-760, R2-ENGINE-761, R2-ENGINE-778, R2-ENGINE-936, R2-ENGINE-1006, R2-ENGINE-1007, R2-ENGINE-1008, R2-ENGINE-1493, R2-ENGINE-1561, R2-ENGINE-1562, R2-ENGINE-1740, R2-ENGINE-2394, R2-ENGINE-2506, R2-ENGINE-2564, R2-ENGINE-2565, R2-ENGINE-2615, R2-ENGINE-2616, R2-ENGINE-2617, R2-SESSION-265, R2-SESSION-561.

**Amended.** EN LOAD restores Session +4. One eligible building caster with a surviving target starts once per 16 running ticks. First opportunity is 1 + ((6 minus saved phase) modulo 16). [Static case 20](../experiments/EXP-2407-runs-2c/EXP-2407.md#q20) (Medium).

**Evidence.** [EXP-2247](../experiments/EXP-2247-rom2-hall-casters/EXP-2247.md) question 1; passes 1 to 6 and 11.

### R2-SESSION-666

Composition of R2-ENGINE-2567, R2-ENGINE-2618, R2-ENGINE-2619, R2-ENGINE-2620, R2-SESSION-384, R2-SESSION-597 and R2-SESSION-663.

- Adders. The adders that add a document row are EN `L2.11410` (id, 1) and `L2.11411` (id, 0) and the RU adder `L2.12045` (R2-ENGINE-2567, R2-ENGINE-2618); `L2.12047` is the shifted twin of EN `L2.11411` by address, body unread. `L2.11410` and `L2.12045` have one direct caller each, in the application initializer, which adds the startup row (1, 1); the picture adders have none (R2-ENGINE-2567, R2-ENGINE-2618). `a2server.exe` has an adder of the RU shape; its callers are not scanned (R2-ENGINE-2620).
- Other writers. The row constructor and the setter have callers in the two adders and the resize; the writer and the reader call the count, index and pair helpers; the row index and count routines are called only from the Hall class and the view code, and the two view row methods store at most +0x38 and call neither a row setter nor the append directly (R2-ENGINE-2619). The array archive has no direct caller and two dword references to the array vtable base; a virtual call is not excluded. The reader sets rows from the file's pairs (R2-SESSION-663), so a second row could come only from a saved file with count above 1; the nine EN saves read hold count 1 (R2-SESSION-663).
- Script actions. The action arms of `allods2.exe` are excluded only as far as the direct-reference census of the adders goes (no direct call from an action arm). The action description text was read on the install; it is not committed evidence and carries no grade. `Scenario.dll` holds three string matches and 18 export names, none a document name (bodies unread; `string-census.tsv`; exports in the committed EXP-2245 evidence).
- New entry and save. An added row holds (id, flag): flag 1 for the text adder and 0 for the picture adder, over the constructor defaults of R2-SESSION-597. The writer writes the count and every row's (id, flag), then Hall +4 and +8 (R2-SESSION-384), so a save after a second row carries both.

**Confidence.** Medium: the adders and writers are read; the negative covers direct E8 or E9 references and dwords in the EN and RU `allods2.exe` images, not computed calls, the array archive's virtual dispatch, `a2server.exe`, or the callers of the array growth and insert methods that contain the call sites of the range constructor `L2.11967`; R2-SESSION-663 says the reader grows the array through the size setter, which constructs default rows (-1, 1), so those callers could add default rows.

**Unknown.** Which campaign step, if any, adds a second document, and whether the original ever writes a count above 1; the callers of the array growth and insert methods are not scanned and could add default rows.

**Amends.** None. R2-ENGINE-2567 and R2-SESSION-663 keep their Unknowns; this card narrows "no other add route is found" and "the array archive's caller unread" only for direct references in the EN and RU `allods2.exe` images. Run: EN original, take a campaign step that grants a document, save, and read the pair count of the tail.

**Builds on.** R2-ENGINE-2567, R2-ENGINE-2618, R2-ENGINE-2619, R2-ENGINE-2620, R2-SESSION-384, R2-SESSION-597, R2-SESSION-663.

**Evidence.** [EXP-2247](../experiments/EXP-2247-rom2-hall-casters/EXP-2247.md) question 2; passes 6 to 12.

**Amended.** R2-ENGINE-4200: the callers of the setter are the four named; the callers of L2.11414 and L2.11413 are R2-ENGINE-2567's.

## ROM2 save over an existing file (EXP-2259)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-690 | ROM2 EN SAVE over an existing game*.sav truncates it in place: CREATE_ALWAYS, write, close, reopen OPEN_EXISTING, append, close; no temporary name, rename, delete or flush in the listings read of the route (Medium: other callees unread). | High / Medium / Unknown | ● active (amended) | [EXP-2259](../experiments/EXP-2259-rom2-owner14/EXP-2259.md) Q-ROM2-saveoverwrite |

### R2-SESSION-690

EN `allods2.exe`. Windows of EXP-2259 passes 13 and 14 (`evidence/native/13-saveoverwrite-en/code-L2.13382.txt`,
`code-L2.03886.txt`; `14-saveoverwrite-en/code-L2.03885.txt`), the import-site census of pass 12
(`12-saveoverwrite-en/iatrefs-KERNEL32.dll.tsv`) and the reference scan of pass 14 (`refs-*.txt`). Older listings
read again, no new window: EXP-2148 `evidence/generated/win/en-f-L2.03883.lst` (the open, whole), EXP-2093
`generated/listings/en-driver-L2.00860.txt` and `en-save-L2.00861.txt` (every call instruction), EXP-2055
`out/code/listings/en-savepage-cmd.txt` (the Ok and Delete arms).

1. Route and order (R2-SESSION-283, R2-ENGINE-271, R2-ENGINE-440). The save page's Ok posts 0x445 (`push 0x445`
   at `L2.13560`) with no confirmation (R2-ENGINE-440); the driver `L2.00860` with app `+0x5d8` equal to 2
   calls the server save `L2.00861`, which opens the named file with flags 0x1011, writes the `Bsg&` header with a
   zero dword at offset 4, the encoded document and, with server `+0x74` set, a label, then seeks to offset 4, writes
   the end position there and closes. The driver then reopens the file with flags 2, seeks to its end and writes the
   256-byte label, the REG store, the pairs, ScenarioSave and the nine cells, and closes.
2. Open `L2.03883` (EXP-2148 listing). Access from flags & 3: 0 read (0x80000000), 1 write (0x40000000), 2 read and
   write (0xc0000000). Share from flags & 0x70: 0 or 0x10 give 0, 0x20 gives 1, 0x30 gives 2, 0x40 gives 3. Disposition:
   with 0x1000 set, `and edi, 0x2000`, `neg`, `sbb`, `and edi, 2`, two `inc` give 2 (CREATE_ALWAYS) when 0x2000 is
   clear and 4 (OPEN_ALWAYS) when it is set; with 0x1000 clear it is 3 (OPEN_EXISTING) (`test edi, 0x1000` and
   `je L2.14076` at `L2.14077`/`L2.14078`). The call at `L2.05171` goes through slot `L2.14079`, CreateFileA
   (pass 12). So flags 0x1011 open for writing, unshared, with CREATE_ALWAYS, and flags 2 open for reading and
   writing, unshared, with OPEN_EXISTING.
3. Write `L2.03885` calls the import at slot `L2.14080` once and, on failure or a short count, the error raisers
   `L2.14081` or `L2.14082`; seek `L2.03884` calls slot `L2.14083` once (pass 14). Neither calls a flush. Close
   `L2.13386` calls CloseHandle (slot `L2.14084`) when the handle is not -1; the destructor `L2.14085` calls the close
   when the handle is valid and `+8` is nonzero (pass 13).
4. What the routes do not call. The FlushFileBuffers site `L2.14086` lies in `L2.14087`, the SetEndOfFile site
   `L2.14088` in `L2.14089`, the MoveFileA site `L2.14090` in `L2.14091` and the DeleteFileA site `L2.14092` in
   `L2.12265` (pass 13). `L2.14087` and `L2.14089` have no direct caller, only `.rdata` table entries; `L2.14091` is
   called at `L2.14093` and `L2.14094`, `L2.12265` at `L2.14095`, `L2.14096`, `L2.14097`, `L2.14098` and `L2.14099`
   (pass 14). The direct import sites of DeleteFileA and MoveFileA outside these wrappers (pass 12, which prints the
   operand address, two bytes after the call instruction) are at
   `L2.14100`, `L2.14101` (the save page's Delete arm, after reply 0x447), `L2.14102`, `L2.14103`, `L2.14104`,
   `L2.14105`, `L2.14106`, `L2.14107`, `L2.14108` and `L2.14109`. MoveFileExA, CopyFileA and GetTempFileNameA:
   the first two are not imported; GetTempFileNameA sites are `L2.14110` and `L2.14111`. None of these sites or
   callers lies in the driver (`L2.00860`..`L2.14112`) or the server save (`L2.00861`..`L2.14113`), whose listings
   hold no register-indirect call. The 0x445 arm lies in a routine the registry spans as `L2.00787`..`L2.14114`
   (span not read); no site or caller above lies there either.
5. What a stop leaves. The old content is cut to zero length when the first open returns, before any write. A stop
   during the first writes leaves a file that begins with the written part of the header (offset 4 still 0) and a
   partial document; after the first close, header and document with the end position and no 256-byte label; after
   the reopen and before the last close, the label and part of the appended records. No copy of the old save is made
   anywhere on the route.

**Amends.** R2-SESSION-283: the file-class calls it names by call shape are read (items 2 and 3).

**Confidence.** High for the open's flag arithmetic, the import slots, the write, seek and close bodies, the
wrapper boundaries and the reference scans (EN, read). High for the order of the route (R2-SESSION-283). Medium for
"nothing else on the route deletes, renames or flushes": the callees of the two routes other than the file class
(the archive and memory-file routines `L2.14115`..`L2.03887`, the encoder `L2.03881`, the serializer `L2.00243`, the
REG writer `L2.03882`, ScenarioSave through `[L2.00392]`, `L2.03812`..`L2.08225` and the others in the listings) are
not read, and the 0x445 routine's span is the registry's. Medium for item 5: it follows from the order and the
Windows meaning of CREATE_ALWAYS and OPEN_EXISTING; no stopped save was observed, and buffering in the system file
cache is not considered. Medium that mode word 2 is the single-player save (R2-ENGINE-271). Unknown for the other
mode values (the type-7 record route), for RU, and for what the Load page lists for a cut file. The server save
`L2.00861` has two direct callers, `L2.14116` in the driver and `L2.14117` in the dispatcher `L2.00171` (pass 15,
`15-lootplace-en/refs-L2.00861.txt`); the dispatcher arm is not read, so what that route writes after the server
save is not shown.

**Unknown.** Run: EN original, save over an existing `game0001.sav` under a file-activity monitor; compare the open
disposition (overwrite), the absence of rename and delete operations and the operation order with items 1 to 4; stop
the process after the first write, after the first close and after the reopen, and compare the file size, the first
four bytes, the offset-4 dword against zero, the presence of the label, and the Load page's row.

**Builds on.** R2-ENGINE-271, R2-ENGINE-438, R2-ENGINE-440, R2-ENGINE-870, R2-SESSION-017, R2-SESSION-283.

**Amended.** R2-SESSION-1091 reads the failures: a write that fails for lack of space leaves the cut file with a part of the new data, a file that cannot be opened keeps its old content, and both end in a file exception.

**Evidence.** [EXP-2259](../experiments/EXP-2259-rom2-owner14/EXP-2259.md) Q-ROM2-saveoverwrite; passes 12, 13 and 14;
`older-claims.tsv`.

## ROM2 save and character-file questions: markers, size, lock file, upload bit, owner key, hotkey cells (EXP-2303)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-774 | ROM2 document LOAD reads both 0xBADFACE1 marker dwords into one local and compares neither, then reads the 400-byte trailer: EN allods2.exe L2.00243, RU allods2.exe R2.0120, RU a2server.exe L2.17942 | High | ● active | [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md) |
| R2-SESSION-775 | ROM2 server character file size: the RU a2server.exe own-file loader, with no caller found, returns 0 above 0xffff bytes; the EN in-process server reads GetLength bytes into the record with no compare; the EN loader copies a dword length | High / Medium | ● active (amended) | [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md) |
| R2-SESSION-776 | EN allods2.exe: ROM2 join refuses while chr\<name>\lockflag exists, then writes it; disconnect pass L2.06937 deletes it for each player it removes; map-load clear L2.17900 deletes it if its first line equals the string at L2.10121 (unread) | High / Medium | ● active (amended) | [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-777 | ROM2 EN A+0x2f bit 0 (list object +0x30) has two readers by a bit-0 load census: the join submit (set: stat packet 0x48, clear: upload the file) and the Esc write; the EN server loader L2.01818 does not read it (R2-SESSION-514, Medium) | High / Medium | ● active | [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md) |
| R2-SESSION-778 | ROM2 EN character list key app +0x3d8 is, by the handler store L2.08663 (base not shown to be the app, Medium), the dword +0xa of message 0xe, built by L2.17895 from global L2.17896 (zero-fill, no direct store); two other stores write 0 | High / Medium | ● active (amended) | [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md), [EXP-2407](../experiments/EXP-2407-runs-2c/) |
| R2-SESSION-779 | ROM2 EN hotkey cells app +0x4dc: list object constructor L2.00529 builds them; in the 0x4dc displacement census no New Game, mission or town routine writes them; persistence until a LOAD is Medium (4 dword stores, L2.00529 callers unread) | Medium | ● active (amended) | [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md) |

### R2-SESSION-774

`evidence/native/05/run-L2.17943.txt` (EN `allods2.exe`), `03/run-L2.17944.txt` (RU `allods2.exe`), `06/run-L2.17945.txt`
and `08/run-L2.17946.txt` (RU `a2server.exe`); the reference scans `02/refs-badface1.txt` and `04/refs-badface1.txt`.

One serializer routine holds both directions in each image. The write arm pushes `0xBADFACE1` twice (EN `L2.17947`,
`L2.17943`; RU `allods2.exe` `L2.17948`, `L2.17949`; RU `a2server.exe` dwords at `L2.17950`, `L2.17951`) and jumps to the
trailer call. The load arm ends with:

- EN `L2.04282..L2.15232`: `L2.03229(&[ebp-0x10])` twice, then at `L2.06953` the trailer `L2.03892` on `[server+0x170]`;
- RU `allods2.exe` `L2.17952..L2.17953`: `L2.02583(&[ebp-0x10])` twice, then at `L2.17954` the trailer `R2.0168`;
- RU `a2server.exe` `L2.17955..L2.17956`: two inline archive reads of a dword into `[ebp-0x10]`, each after a bound test
  of the archive cursor (`cmp eax, [ecx+0x28]`, `jbe`) that refills the buffer, then at `L2.17957` the trailer `L2.17958`.

No instruction between the two reads, or between the second read and the return, reads `[ebp-0x10]` or compares a
value with `0xBADFACE1`. In EN `allods2.exe` and RU `a2server.exe` the reference scans find the dword `0xBADFACE1` only
at the two writer pushes; RU `allods2.exe` was not scanned (its committed EXP-2144 listing holds the two pushes). The
second marker word is always read, whatever the first holds, and neither is reported.

**Confidence.** High for the four listings and the two scans.

**Amends.** R2-SESSION-018: its statement for one image is read by disassembly in the three images, with the image of
each address named.

**Builds on.** R2-SESSION-018, R2-SESSION-284, R2-ENGINE-3244.

**Evidence.** [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md) Q10; passes 02 to 08.

### R2-SESSION-775

RU `a2server.exe` `evidence/native/08/code-L2.08681.txt`; EN `allods2.exe` committed EXP-2200 listings
`evidence/derived/probe/listings/en-upload-arm-L2.08372.txt` and `en-charfile-L2.01818.txt`; `evidence/native/01/code-L2.00235.txt`,
`02/code-L2.03122.txt`, `05/code-L2.16336.txt`.

- RU `a2server.exe` own-file loader `L2.08681` (R2-ENGINE-2631): after the open (`L2.17959`; failure returns 0), it
  takes the length (`L2.17960`) and compares it with `0xffff` (`cmp eax, 0xffff` at `L2.17901`); above it (`jbe L2.17961`
  not taken) it closes the file and returns 0. Otherwise it reads that many bytes into `L2.17962`, stores the length at
  `L2.17963`, closes and calls the loader `L2.12154` on `L2.12164`. A file of 65,535 bytes or fewer is loaded; a longer
  one fails the load as a missing file does.
- EN `allods2.exe` arm `L2.08372` (in-process server, own-file mode, R2-ENGINE-2630): after the open (`L2.03883`) it
  stores GetLength (`L2.06090`) at record +0xa as a dword (`L2.17964`) and reads GetLength bytes to record +0xe
  (`L2.03875` at `L2.17965`); no compare lies between the open and the loader call `L2.05372`. The loader `L2.01818`
  allocates the dword record +0xa bytes (`L2.11956`), copies them from record +0xe and wraps them in a memory file; it
  compares no length. The record is the one the receive loop `L2.00235` takes from `L2.03122` on `L2.00994`, which
  returns what `L2.16336` yields through `L2.16377`, `L2.16378` and the decoder `L2.15719`; its buffer size is not read.
- An upload reaches the same loader with the client's file, which the client sends only under 0x8000 bytes
  (R2-ENGINE-1711).

**Confidence.** High for the `a2server.exe` compare and the EN arm and loader bodies. Medium for the EN effect of a long
own file: it is read into a record whose buffer size is unread. Medium that `L2.17960` returns the file length
(identified by use).

**Unknown.** The EN record buffer size. Run: EN original as host with the server's own files, place a 70,000-byte
`.a2c` under the player's name, join and see whether the server loads it or fails.

**Amends.** R2-ENGINE-2631: its "at most 0xffff bytes" is read as cmp eax, 0xffff / jbe at L2.17901; above it the
loader returns 0.

**Builds on.** R2-ENGINE-1711, R2-ENGINE-1841, R2-ENGINE-1868, R2-ENGINE-2630, R2-ENGINE-2631, R2-ENGINE-3812,
R2-SESSION-512.

**Evidence.** [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md) Q11; passes 01, 02, 05 and 08; EXP-2200
listings.

**Amended.** R2-ENGINE-5612 measures the EN record: 65,538 bytes from the payload to the next object. It also finds an EN and RU loader that compares with 0xffff but has no reference. R2-ENGINE-5620: the `a2server.exe` loader with that limit has no reference either, so the limit is a fact of the body, not of a known use.

### R2-SESSION-776

EN `allods2.exe`: committed EXP-2200 `en-upload-arm-L2.08372.txt`; `evidence/native/02/locate-*lockflag*.txt`,
`refs-L2.17966.txt`, `refs-L2.17967.txt`, `refs-L2.17968.txt`; `05/code-L2.17900.txt`; `07/run-L2.06937.txt`, `code-L2.12265.txt`,
`imports.txt`, `refs-L2.10121.txt`; `11/sections.txt`. RU `a2server.exe`: `04/locate-lockflag.txt`, `06/refs-L2.17969.txt`,
`08/code-L2.08681.txt`, `code-L2.17970.txt`, `10/imports.txt`.

A lock file is read and written by the EN in-process join; no lock field is read in the loaders read. RU `allods2.exe`
holds three lockflag strings (pass 03 locate, `03/locate-lockflag.txt`); their references are not scanned. EN `allods2.exe` holds three strings with `lockflag`: `L2.17966`
(a backslash and `lockflag`), `L2.17967` and `L2.17968` (each `%schr\%s\lockflag`), one reference each.

- Join, own-file mode (Session +0x1a8 = 0, +0x74 nonzero; arm `L2.08372`, R2-ENGINE-2630). When Player +0xa70 (the name)
  is not empty it formats `<base>chr\<name>\lockflag` (`L2.17971`). If that file opens (`L2.03883`, mode 0, at
  `L2.17972`; `jne L2.17973`) the load is skipped, the result stays 0, and the null-result branch logs the
  "created outside this server" text and calls `L2.01047`(0xb, 0xb, 0, Player), `L2.07019` and `L2.09655`. Otherwise,
  after the character file's open (`L2.17974`) and, when it opened, the loader, it opens the lock path with flags 0x1001
  (`L2.10124` at `L2.17975`), writes the string object `L2.10121` (`L2.09858`) and closes it. The lock is written when
  the character file failed to open too (`je L2.17976` at `L2.17977` reaches the lock write).
- Disconnect pass `L2.06937` (phase 12 of the session tick, R2-ENGINE-3083): for each player it removes, when Player
  +0xa70 is not empty (`L2.01986`, `jne L2.17978` at `L2.17979`), it formats `L2.17968` and calls `L2.12265`, which
  calls DeleteFileA (`[L2.08749]`); a failed delete raises, and the routine's handler catches it. No Session test lies
  between `L2.17980` and the delete.
- Clear `L2.17900` (one caller `L2.17981` in the map-load method `L2.00222`, registry): for each entry of a file find
  on a path from `L2.08667` and `L2.17982` (the pattern string is not read; the registry reads it as `chr\*.*`) it reads
  the first line of `<folder>\lockflag` and deletes that file with DeleteFileA (`L2.17983`) when the
  line equals `L2.10121` (`L2.04056` at `L2.17984`, `je L2.17985` past the delete).
- `L2.10121` is in the zero-filled part of `.data`; its eight references include the lock write (`L2.17986`) and the
  clear's compare (`L2.17987`); which string it holds is not read.
- RU `a2server.exe`: its one `lockflag` string, `L2.17969` (a backslash and `lockflag`), has one reference, `L2.17988`
  in `L2.17970`, a clear of the same shape whose compare is with `[L2.17989]` and whose delete is DeleteFileA
  (`[L2.17990]`). Its own-file loader `L2.08681` opens no lock path. No `%schr\%s\lockflag` string is in the image.

So in an EN in-process own-file game a second join of a named character whose first session left a lock is refused while
the lock file exists: the disconnect pass L2.06937 deletes it for each player it removes; the map-load clear L2.17900
deletes it when its first line equals the string at L2.10121 (content unread). The RU dedicated server tests no lock in
the loader read.

**Confidence.** High for the bodies and references read. Medium for: the identities of the MFC file calls (open,
GetLength, read, write, close) by their use; the caller of `L2.17900` (registry); the string `L2.10121`; and for
`a2server.exe` the absence of a lock test elsewhere on its join path (only the loader and the string references are
read). Medium that this pass runs at a network disconnect (R2-SESSION-671: inferred).

**Unknown.** Cleanup after a changed key or failed directory operation.

**Amends.** R2-ENGINE-2630: the lock file's creation, removal and the case of a failed character-file open are read.
R2-SESSION-671: the call of L2.12265 on the formatted path is DeleteFileA of chr\<name>\lockflag.

**Builds on.** R2-ENGINE-1711 (refusal path), R2-ENGINE-2630, R2-ENGINE-2631, R2-ENGINE-2790 (matcher L2.04056 read:
true when the names are equal), R2-ENGINE-3083.

**Amended.** EN own-file join after a crash can succeed after matching map-start cleanup. A readable surviving lock still blocks it. [Static case 25](../experiments/EXP-2407-runs-2c/EXP-2407.md#q25) (Medium).

**Evidence.** [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md) Q8; passes 02, 04 to 08, 10 and 11.

### R2-SESSION-777

EN `allods2.exe` `evidence/native/02/bit0loads-30.txt` and `-count.tsv` (the `bit0loads` sweep: a byte, word or dword
load from, or a `test`/`and` of, `[base + 0x30]` whose bit 0 is then tested or masked; 587,436 instructions decoded),
`01/bit0reads-30.txt` and `bit0reads-2f.txt` (byte operands only; no hit); committed EXP-2035 listing
`evidence/measured/en-detail-commit-L2.00168.txt`.

The sweep has 12 hits. Ten are `[esp + 0x30]` stack loads in `L2.17991..L2.17992`. Two load list object +0x30, which
holds A+0x2f (R2-SESSION-514): `L2.17993` in the join submit (`and ecx, 1`, `jne L2.17994`: set sends the statistics
packet 0x48, clear uploads the file, R2-ENGINE-2630) and `L2.17995` in the Esc write (`and ecx, 1` and a compare that
turns it into a flag; R2-SESSION-514 reads its clear of bit 0). The EN server loader `L2.01818` reads A only at
+0x2c..+0x2e (R2-SESSION-514, Medium) and the server writer stores A+0x2f = 4 (bit 0 clear). The RU `allods2.exe` loader
`L2.01819` is a masked pair of the EN loader (R2-ENGINE-2631); RU `a2server.exe` `L2.12154` is unread for A+0x2f.

So bit 0 selects what the join sends: set, a new character's statistics; the statistics packet carries no file items;
what the server builds from it is Medium (R2-ENGINE-2630). Clear: the file. The EN server loader does not read the bit
(Medium).

**Confidence.** High for the two readers and the census counts. Medium for completeness: a read through another base
(the A buffer `L2.08787` is referenced only at `L2.17996..L2.17997`, `01/refs-L2.08787.txt`, which have no committed
listing; `L2.17998` nowhere), a copy through memory, a shift or `bt` is outside the sweep.

**Amends.** R2-SESSION-514: the use of A+0x2f after a client load is read (two readers in the census).

**Builds on.** R2-ENGINE-2630, R2-SESSION-514, R2-SESSION-670.

**Evidence.** [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md) Q13; passes 01 and 02.

### R2-SESSION-778

EN `allods2.exe` `evidence/native/01/bytejump-L2.03247.txt`; committed EXP-2281 listing
`evidence/native/05-en/code-L2.00466.txt` and EXP-2254 `evidence/native/pass05/05-menu-en/ctx-3d8.txt`;
`02/stores-9.txt`; `09/code-L2.17895.txt`, `refs-L2.17895.txt`, `refs-L2.17896.txt`; `11/sections.txt`.

- Client handler `L2.00466`: the type byte +9 minus 3 (`sub eax, 3` at `L2.17999`) indexes the byte table `L2.00467`
  when at most 0xbe; selector 0xb (type 0xe) goes to `L2.18000`, which stores record dword +0xa at `[ecx+0x3d8]`
  (`L2.08663`; R2-ENGINE-2794: the base is the handler's object, Medium that it is the application).
- The store sweep of displacement 9 holds one byte store of 0xe, `L2.18001` in `L2.17895`: it puts type 0xe and the
  dword `[L2.17896]` at +0xa into the record `L2.07223` and sends it through slot +8, then type 0x64 with
  `[[L2.00805]+4]`, to the same destination. `L2.17895` has one direct call site, `L2.18002` (in the dispatcher
  `L2.00171`; its case is not read).
- `L2.17896` lies in the zero-filled part of `.data`, and its only direct reference is that read (`L2.18003`).
- Two other stores write 0 to +0x3d8: `L2.08664` and `L2.08665` (EXP-2254 `ctx-3d8.txt`).

With R2-ENGINE-1840 (the list keeps `*.a2c` whose A+8, after the two sentinels 0x529c0291 and 0xbaadf00d are replaced
by app +0x3d8, equals app +0x3d8): the owner key the client list matches is the value the server sends in message 0xe.
No direct store gives `L2.17896` a value, so the value sent is 0 unless a store through a base register sets it
(Medium); the EN server writer stores A+8 = 0 (R2-SESSION-514).

**Confidence.** High for the dispatch, the store, the builder and the reference scan. Medium for the value 0 (a write
through a base register or a bulk copy is not excluded), for which event sends 0xe, and for the base object of the
store `L2.08663` (not shown to be the application).

**Unknown.** Indirect initialization outside the direct reference census.

**Amends.** R2-ENGINE-1840 and R2-ENGINE-2794: the source of app +0x3d8 is server message 0xe, carrying `L2.17896`;
the base object is Medium; the stores L2.08664 and L2.08665 write 0.

**Builds on.** R2-ENGINE-1840, R2-ENGINE-2794, R2-SESSION-514.

**Amended.** EN hosted server normally supplies zero and New Character copies it (R2-ENGINE-5231), assuming no computed write to the server global. [Static case 24](../experiments/EXP-2407-runs-2c/EXP-2407.md#q24) (Medium).

**Evidence.** [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md) Q12; passes 01, 02, 09 and 11.

**Amended.** R2-ENGINE-5231 closes the Medium on the store's base: it is the application, from the getter `L2.05132`. Displacement 0x3b8 has no non-stack operand in EN and RU `allods2.exe` and RU `a2server.exe`.

### R2-SESSION-779

EN `allods2.exe` `evidence/native/01/stores-4dc.txt`, `addresses-4dc.txt`, `code-L2.18004.txt` (its lines from
`L2.05276`); `02/refs-L2.05276.txt`; `05/code-L2.00529.txt`; committed EXP-2245 `12-en/code-L2.04365.txt`, EXP-2239
`02-en/code-L2.02974.txt`, EXP-2148 `win/en-site-L2.06120.lst`.

- Construction. `L2.05276` calls the clear `L2.04365` (words +0, +2 and dwords +4, +8 = 0) and returns `this`; its one
  reference is the push at `L2.18005` in the list object constructor `L2.00529`; the cells are built by the constructor
  `L2.00529`; its callers are not scanned. The constructor builds nine 12-byte elements at
  `this+0x8c` with it (`L2.18006`, destructor `L2.18007`) and stores the table `L2.18008`. With R2-SESSION-515 (list
  object = app +0x450) these are the cells at app +0x4dc.
- Census of displacement 0x4dc (`lea` and `add` forms, and stores whose operand covers +0x4dc): 14 `lea` sites, no `add`
  site, 5 stores. The `lea` sites are the town tail reader `L2.18009` (loop of 9, `L2.00388`), the mission tail reader
  `L2.18010` (R2-SESSION-660), the writer `L2.18011` (loop of 9, `L2.00387`), the panel routines `L2.11437`,
  `L2.18012`, `L2.18013`, `L2.18014` and the hotkey routines `L2.11438`, `L2.18015..L2.18016` (R2-SESSION-598,
  R2-ENGINE-768). The stores are the word +0 clear `L2.18017` (R2-ENGINE-2566) and four dword stores at `L2.18018`,
  `L2.18019`, `L2.18020`, `L2.18021` whose base object is not read.
- The other form is the list object's own +0x8c: the client `.a2c` loader reads section C into the cells
  (R2-SESSION-515).

So the cells are not written by a New Game, mission start or town entry routine in the 0x4dc displacement census. That a
binding stays across missions and towns in one process until a LOAD (town or mission tail), a character load with
section C, or a key assignment changes it is Medium. Kind, value and payload are restored by LOAD as R2-SESSION-662
states.

**Confidence.** Medium. High for the constructor, the clear and the census lists. Medium for completeness: other inner
bases than app +0x450 + 0x8c, bulk copies, the four dword stores and the callers of `L2.00529` are not classified.

**Unknown.** The cells after New Game in a process that had bindings. Run: EN original, bind a spell to F5, start New
Game, press F5.

**Amends.** R2-SESSION-598: the third caller of the clear, `L2.11441`, is read (the cell constructor). R2-SESSION-662: the
cells are not written by a New Game, mission start or town entry routine in the 0x4dc displacement census (Medium).

**Builds on.** R2-ENGINE-768, R2-ENGINE-2566, R2-SESSION-515, R2-SESSION-598, R2-SESSION-660, R2-SESSION-662.

**Amended.** R2-ENGINE-5641: the constructor `L2.00529` has one caller, once per process; the four dword stores write the network session object; a campaign New Game neither clears nor loads the cells, so old bindings stay (Medium).

**Evidence.** [EXP-2303](../experiments/EXP-2303-rom2-saves-h1/EXP-2303.md) Q4; passes 01, 02 and 05.

## ROM2 multiplayer character file, join and items (EXP-2248)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-670 | ROM2 EN multiplayer New Character: full write `L2.07266` on Accept; A+0x2f = 5, E+0x10 = 1000, D the preview hero's 12 worn items. | High / Medium | ● active (amended, partially retracted) | [EXP-2248](../experiments/EXP-2248-rom2-mp-character/), [EXP-2408](../experiments/EXP-2408-runs-2d/), [EXP-2414](../experiments/EXP-2414-cited-asks-2d/EXP-2414.md) |
| R2-SESSION-671 | ROM2 EN server `.a2c` item: flags 0x80 + count or u16 count unless it has effects, else 0x20 + n, price, units; empty slot 3 bytes. | High / Medium | ● active (amended) | [EXP-2248](../experiments/EXP-2248-rom2-mp-character/), [EXP-2408](../experiments/EXP-2408-runs-2d/), [EXP-2414](../experiments/EXP-2414-cited-asks-2d/EXP-2414.md) |
| R2-SESSION-672 | ROM2 EN New Character D: copy `R2.0075` writes 12 worn records of the preview hero to `L2.08462`, which the full write passes. | High / Medium | ● active (amended, partially retracted) | [EXP-2248](../experiments/EXP-2248-rom2-mp-character/), [EXP-2408](../experiments/EXP-2408-runs-2d/), [EXP-2414](../experiments/EXP-2414-cited-asks-2d/EXP-2414.md) |

### R2-SESSION-670

EN `allods2.exe`. Committed listings of earlier experiments: creation `en-create-L2.07250.txt` (EXP-2209); template
`en-template-L2.04094.txt` and `en-template-b-L2.08758.txt`, full write `en-full-write-L2.07266.txt`, D writer
`en-writer-d-L2.08799.txt`, serializer `en-item-write-L2.04797.txt` (EXP-2210); app command `en-app-command-L2.00787.txt`,
attribute change `en-client-attribute-change-L2.01128.txt`, hero build `en-client-hero-build-L2.12248.txt` (EXP-2035);
copy `en-copy-R2.0075.txt` (EXP-2094); client loader `en-charfile-client.txt` (EXP-2052). This experiment:
`evidence/native/01-en` (C entry serializer `L2.08808`, arm 0x457), `02-en`.

Route. `this` is the list object app +0x450; the client object is the one at client +0x3f6c.

1. Creation `L2.07250`(0, 0, 0) on the list's last entry (R2-ENGINE-1840): `this+0x64` = app +0x3d8, the id pair to
   `this+8`, `this+0x30` = 1 (`L2.12249`), client copy +0x3f70 zeroed; creation stores +0x114 = 1 and +0x118 = 1 in
   `this` (the list object, the bounds L and U of R2-ENGINE-2633 for a new character, Medium that it is the join's app
   +0x450 object) (`L2.12250`, `L2.12251`, through `[ebp-0x2c]`, the `ecx` saved at `L2.12252`), `this+0x5c` = 0, then
   the template `L2.04094`.
2. Pre-create OK (app command arm from `L2.12253`): text 1 to `this+0x10`; a `:` in text 2 stores the number after it
   at `this+0x88` when it is 1..16, else 0, and cuts text 2 there; a non-empty text 2 is appended to the name after
   the string `L2.12254`, a bar character (pass 3); `this+0x34` = code << 6 (0x40 mage, 0x80 female, R2-ENGINE-283); client object +0xec and
   +0xf8 = text 1 and text 2; `L2.12248` zeroes `this+0x4c` and `this+0x5c` and runs the template.
3. Detail statistic and skill changes: `L2.01128`(four values, skill) stores `this+0x4c..+0x58`; a nonzero skill goes
   to `this+0x5c` and sets client object +0x1b8 bit 8; then the template.
4. Template: the Start unit row by `this+0x34 & 0xc0` (R2-SESSION-514); `this+0x4c..+0x58` to unit +0x84..+0x8a when
   `this+0x4c` is nonzero; `this+0x5c` = unit +0x23c when it is 0; `L2.01135`(`this+0x5c`, 20); copy `R2.0075` into
   the client object; client object +0x180..+0x183 from +0x144, +0x147, +0x145, +0x146; `this+0x60` = client object
   +0x28.
5. Copy `R2.0075`, in the branch taken when unit virtual +0x30 returns nonzero: client object +0x16c..+0x17c = unit
   +0x240..+0x250; words +0xd, +0xf and +0x11 of the buffer `L2.08462` = 0; then `L2.04797`(buffer, 0) for unit +0x74,
   unit +0x78 and slots +0x208+4i for i = 3..12, with a base-constructed local item (`L2.01752`) for a null slot. Each
   record goes to buffer +0x13 plus word +0x11, and word +0x11 grows by the record's length.
6. Detail Accept (app command): `this+0x30` |= 4 (`L2.12255`); when app +0x5d8 is not 2 the full write
   `L2.07266`(`this`) runs (`L2.08757`), then 0x489 is posted when app +0x3dc is nonzero, else 0x451. When app +0x5d8
   is 2, `L2.00168` runs instead and no file is written.

The new file (sections and framing: R2-SESSION-022, R2-ENGINE-1853):

| Field | Value |
|---|---|
| A +0 | the creation id pair (`this+8`) |
| A +8 | app +0x3d8 (`this+0x64`) |
| A +0xc | text 1, or text 1, a bar character and text 2 before its `:` (`this+0x10`) |
| A +0x2c | 0, 0x40, 0x80 or 0xc0 (`this+0x34`) |
| A +0x2d | client object +0x28 (`this+0x60`) |
| A +0x2e | the chosen skill, else the Start unit's +0x23c (`this+0x5c`) |
| A +0x2f | 5 (`this+0x30`) |
| A +0x30 | N of a `:N` suffix when 1..16, else 0 (`this+0x88`) |
| E +0..+0xc | 0 |
| E +0x10 | 1000 |
| E +0x14..+0x17 | the preview unit's four statistics after the template (client object +0x180..+0x183) |
| E +0x18 | client object +0x1c |
| E +0x1c | client object byte +0x118 (Unknown: no store of it is read; creation's +0x118 store is in `this`) |
| E +0x20..+0x30 | the preview unit's +0x240..+0x250 (client object +0x16c..+0x17c) |
| B | client copy +0x3f70, zeroed by creation |
| D | `L2.08462` from +0xa, length word +0x11 plus 9 (`L2.12256..L2.12257`): three header bytes the copy does not write, words +0xd = 0 and +0xf = 0, word +0x11 = the records' length, then the preview unit's 12 worn-item records |
| C | nine entries from `this+0x8c` through `L2.08808`: u16 kind, u16 value, u32 n, n bytes (the routine returns n + 8) |
| F | none |

C. Creation, pre-create and template store nothing at `this+0x8c`. The client loader `L2.01814` loads a file's C
entries there (`L2.12258..L2.12259` through `L2.08809`, `this` from `L2.12260`), so a new file carries the entries of
the last character file loaded on the list, or the list object's initial entries.

**Confidence.** High for every store in the route and the table (EN bodies read). Medium: the copy's branch on unit
virtual +0x30 (the virtual body for a Start unit is unread; the skill-experience sources of E sit in the same branch);
no other writer of `L2.08462` is shown to run between the last template call and Accept (the other writers are server
message builders and a type dispatcher, pass 2); the C entries. Unknown: the values of client object +0x1c, +0x28
and +0x118 (the creation, template and copy bodies read store none of them; the full write reads E+0x1c from client
object +0x118 at `L2.12261`). EN only.

**Unknown.** Client object +0x1c, +0x28 and +0x118 for a new character; the C entries of a new file; RU. Run: EN original,
multiplayer list, create a female mage with one skill, changed statistics and the name suffix `:3`, Accept, then
decode the new `.a2c` and compare A+0x2c..+0x30, E, D and C with the previously selected file.

**Amends.** R2-ENGINE-1853: the multiplayer route to the full write is read (High) and D is no longer Unknown.
R2-SESSION-514: A+0x2f of a new character is 5. R2-ENGINE-1840: a new character's first file comes from the full
write on the Detail Accept.

**Builds on.** R2-ENGINE-283, R2-ENGINE-287, R2-ENGINE-403, R2-ENGINE-1840, R2-ENGINE-1852, R2-ENGINE-1853,
R2-SESSION-022, R2-SESSION-416, R2-SESSION-514, R2-SESSION-515, R2-SESSION-516, R2-SESSION-517.

**Evidence.** [EXP-2248](../experiments/EXP-2248-rom2-mp-character/EXP-2248.md) question 1; passes 1 to 3.

**Amended.** R2-ENGINE-3730 reads the three client-object fields of a fresh process (+0x1c = 0, +0x28 = 1, byte +0x118 = 0; Medium: stores during a joined game not searched) and E's skill experience (T(20) at the chosen skill, T(10) at skill 5; Medium).

**Amended.** R2-ENGINE-5226: A +0x2d is the chosen face, stored in client object +0x28 by `L2.03694`; the value 1 taken from R2-ENGINE-3730 is overturned.

**Amended.** [EXP-2408 Q7](../experiments/EXP-2408-runs-2d/EXP-2408.md#q7). EN, Medium for successful template item resolution. Fresh C has nine empty keys. A previous file read supplies its keys until edited. D is rebuilt for each preview. Fighter slots 1/7/8/9/10/12 predict Iron Long Sword, Hard Leather Mail, Iron Plate Cuirass, Iron Plate Bracers, Iron Scale Gauntlets and Iron Plate Boots. Mage 1/7/8 predict Wood Staff with Fire Arrow 1, Uncommon Robe and Uncommon Cloak. Other slots carry word 0 and flag 0x81.

**Amended.** [EXP-2414](../experiments/EXP-2414-cited-asks-2d/EXP-2414.md) Q1 (High, EN; RU bodies equal but for object sizes): the weapon in D is that of the chosen skill, and a mage's staff holds that skill's spell with power **20**, not Fire Arrow 1. The skill step `L2.16131` runs before the copy `L2.03388`; R2-SESSION-672 gives the names.

### R2-SESSION-671

EN `allods2.exe`. Committed listings of earlier experiments: server writer `en-chr-writer-L2.08323.txt` and
`en-chr-writer-tail-L2.08682.txt` (EXP-2209); serializer `en-item-write-L2.04797.txt` and the installed-file table
`en-a2c.tsv` (EXP-2210). This experiment: `evidence/native/02-en` (serializer tail `L2.12262`, `L2.04819`, `L2.08812`),
`10-en` (`L2.04820`, `L2.06937`, the server dispatch tables), `15-en` (the rest of `L2.06937`).

Sections. The server writer `L2.08323` writes D from unit +0x74, +0x78 and slots +0x208+4i for i = 3..12, in that
order, with a base-constructed item (`L2.01752`: word 0, quantity 1) for each null, and F from every item of the bag
list +0x7c with a count word. Each of the seven serializer calls passes 0 as the second argument, so no record carries
the +0x4d byte.

Record per item, serializer `L2.04797`:

| Item | Flags | After the flags | Bytes |
|---|---|---|---|
| empty slot (word 0) | 0x81 | nothing | 3 |
| no effects (effect list +0x20 count +0xc is 0), or type +0x44 is 3 or 4, or quantity +0x42 is 0; quantity below 0x40 | 0x80 \| quantity | nothing | 3 |
| the same, quantity 0x40 or more | 0 | u16 quantity | 5 |
| any other item (with effects) | 0x20 \| n | u32 item +0x1c (price, R2-ENGINE-403), then n units | 7 + 2n |

- The item word is item +0x40 (`L2.08812`).
- Units: each effect of the list except tag 1 gives its tag byte +0x3c and value byte +0x40. Tag 0x29 adds the unit
  0x32 and byte +0x42 and sets flags bit 0x10; tags 0x2c..0x30 add the tag byte again and byte +0x41. n counts units
  and is stored as `(flags & 0xf0) | n`, so more than 15 units would alter the high bits.
- The effect form stores no quantity; the reader gives such an item quantity 1 (R2-SESSION-516), so a stack of an item
  with effects and of a type other than 3 or 4 loads as one.
- When item +8 is nonzero the serializer sets flags bit 0x40 and stores 0 in item +8.

Both installed files agree with the empty-slot row: a D of 12 empty records is 45 bytes (9 + 12 * 3).

Leave. `L2.06937` walks every player (`L2.12263`, `L2.12264`). It lowers +0xa68 when positive. A player whose +0xa50
is above 0 and below Session dword +0 is removed (passes 10 and 15): when its byte +0x41 is nonzero, Session +0x74 is
nonzero and the hero +0x38 is nonnull it calls the writer (`L2.08678`) with no 15000 ms test, then removes each unit of
the player's list from the map and the registry `L2.00325` (HP word +0x94 = -600, +0x13c = 5); for a non-empty name at
+0xa70 it formats a path from `L2.08667` and that name and passes it to `L2.12265`; it then calls `L2.01047`(0x97,
player word +4, 0, 0) on `L2.00994`, logs a line with the name +0x18 and takes the player off the list (`L2.12266`).
The Church stores Session dword +0 in +0xa50 (R2-ENGINE-2632). That this removal is how a hero leaves a map, and that
+0xa50 is a deadline against a clock at Session +0, are inferred (caller and Session +0 unread). The other writer call sites
lie in the item-move arm (type 0x22, `L2.08670`) and in the arm of type 0x23 (`L2.08671`) by the order of the dispatch
targets, and in the arms 0x48, 0x33 and 0x34, death, the experience award and item use (R2-ENGINE-1841, R2-ENGINE-1911,
R2-ENGINE-2170).

**Confidence.** High for the record forms and the second argument (bodies read). Medium that `L2.06937` serves a
hero leaving and for the arm of `L2.08671` (layout). No write to disk by the server writer has been observed
(R2-ENGINE-1868). EN only.

**Unknown.** The file as written in play. Run: EN server with its own character files (Session +0x74 nonzero), join
with a hero wearing two items and carrying a stack of potions and an item with effects, leave, and decode the file.

**Amends.** R2-SESSION-516 (the flag form each item takes; tag 1 is not written; item +8 is cleared; no +0x4d byte in
the server file). R2-ENGINE-1841 (the call site `L2.08678` is in the player removal `L2.06937` and is not time-gated;
`L2.08670` and `L2.08671` lie in the arms of types 0x22 and 0x23).

**Builds on.** R2-ENGINE-403, R2-ENGINE-800, R2-ENGINE-1215, R2-ENGINE-1911, R2-ENGINE-2170.

**Evidence.** [EXP-2248](../experiments/EXP-2248-rom2-mp-character/EXP-2248.md) question 3; passes 2, 10 and 15.

**Amended.** R2-ENGINE-3729 reads the arms of `L2.08670` (item move, 0x22; the event name is Medium) and `L2.08671` (hand gold drop, 0x23) and their 15000 ms gates (High).

**Amended.** R2-SESSION-776: the call of L2.12265 on the formatted path is DeleteFileA of chr\<name>\lockflag.

**Amended.** [EXP-2408 Q15](../experiments/EXP-2408-runs-2d/EXP-2408.md#q15). EN, High for the record distinction. Ordinary potion counts survive, including 64. Effect records restore quantity one and skip the stored price. Tag 1 is omitted. Medium for the final loadout because worn items are equipped again. An unchanged round trip for all fields is ruled out.

**Amended.** R2-ENGINE-5972 names item +8: "just picked up", set for things of a sack and for quest rewards. In a file the bit is read and dropped (`L2.07628`) ([EXP-2414](../experiments/EXP-2414-cited-asks-2d/EXP-2414.md) Q12).

### R2-SESSION-672

EN `allods2.exe`. Committed listings of earlier experiments: full write `en-full-write-L2.07266.txt`, template
`en-template-L2.04094.txt` and `en-template-b-L2.08758.txt` (EXP-2210); copy `en-copy-R2.0075.txt` (EXP-2094). This
experiment: `evidence/native/01-en` (references of `L2.08462`), `02-en` (every instruction with the immediate
`L2.08462`, nine sites), `11-en` (`L2.12267`), `12-en` (`L2.12268`).

Source. The full write `L2.07266` reads app +0x5d8 (it returns when the value is 2) and app +0xd0, the client: B is
client +0x3f70 and the client object is `L2.04502`(client). For D it reads no application field: it pushes the address
`L2.08462` (`L2.12269`). The template takes the client object the same way (`L2.12270`, app +0xd0) and calls the copy
`R2.0075`(unit) on it (`L2.03388`), where the unit is the preview hero `L2.00214`(Start row name, 1, 0).

Bytes of D, from buffer +0xa (the D writer copies word +0x11 plus 9 bytes):

| Buffer offset | Section offset | Value | Set by |
|---|---|---|---|
| +0xa..+0xc | 0..2 | not written by the copy or by the constructors `L2.12268` (+4..+9) and `L2.12267` (+9 = 0x76, words +0xd, +0xf, +0x11 = 0) that the static initializer `L2.12271` runs on the buffer; a 0x76 bag message built earlier in the process leaves word +0xa = a unit's word +4 and, in two builders, byte +0xc = 1 or 2 | the image's initial value or the last 0x76 build |
| +0xd, +0xf | 3..6 | 0 | the copy |
| +0x11 | 7..8 | the records' length | the copy, growing with each record |
| +0x13.. | 9.. | 12 records: unit +0x74, +0x78, slots +0x208+4i for i = 3..12 | the copy through `L2.04797`(buffer, 0), in the branch where unit virtual +0x30 returns nonzero |

Record values follow R2-SESSION-671: an empty slot is word 0, flags 0x81; an item with no effects is its word and 0x81;
an item with effects takes the 0x20 form. The preview hero's items are those the Humans template load `R2.0088` equips
from the row (Medium: R2-ENGINE-2281): for the fighter rows Iron Long Sword, Iron Plate Cuirass, Iron Plate Boots, Iron
Plate Bracers, Iron Scale Gauntlets and Hard Leather Mail; for the mage rows Wood Staff with castSpell Fire_Arrow:1,
Uncommon Robe and Uncommon Cloak (R2-ASSET-076; Medium: R2-ENGINE-2281). Which slot each item takes, and whether an item that finds its slot
taken is written, are not read: D holds worn slots only and the new file has no F.

The other code with the immediate `L2.08462` is four 0x76 bag-message builders, the static initializer and
destructor, and the dispatcher `L2.12272` (pass 2); none is shown to run between the template and the Accept.

**Confidence.** High for the source of D, the header words and the record order (bodies read). Medium for the three
header bytes (the image's initial value at `L2.08462` is not read) and for the copy's branch on unit virtual +0x30.
Unknown: the slot of each row item, hence which of the 12 records hold an item.

**Unknown.** The D records of a new file. Run: EN original, multiplayer list, create one fighter and one mage, Accept,
and decode D of each new `.a2c`.

**Amends.** R2-ENGINE-1853 (D's source is read: the static buffer, filled by the template's copy, with no application
field).

**Builds on.** R2-ENGINE-1747, R2-ENGINE-2281 (Medium), R2-ASSET-076, R2-SESSION-516, R2-SESSION-670, R2-SESSION-671.

**Evidence.** [EXP-2248](../experiments/EXP-2248-rom2-mp-character/EXP-2248.md) question 4; passes 1, 2, 11 and 12.

**Amended.** R2-ENGINE-3730: the header bytes at `L2.16121..L2.16135` lie in the zero-fill part of `.data`, so they are 0 until a 0x76 bag message is built.

**Amended.** [EXP-2408 Q7](../experiments/EXP-2408-runs-2d/EXP-2408.md#q7). EN, Medium for successful template item resolution. Fresh C has nine empty keys. A previous file read supplies its keys until edited. D is rebuilt for each preview. Fighter slots 1/7/8/9/10/12 predict Iron Long Sword, Hard Leather Mail, Iron Plate Cuirass, Iron Plate Bracers, Iron Scale Gauntlets and Iron Plate Boots. Mage 1/7/8 predict Wood Staff with Fire Arrow 1, Uncommon Robe and Uncommon Cloak. Other slots carry word 0 and flag 0x81.

**Amended.** [EXP-2414](../experiments/EXP-2414-cited-asks-2d/EXP-2414.md) Q1 (High, EN; RU bodies equal but for object sizes): the hand of D. The template `L2.04094` calls the skill step `L2.01135`(skill, 20) at `L2.16131` and the copy into D only after it, at `L2.03388`. The step deletes the thing in the hand and puts the weapon of the chosen skill there. A mage gets a staff whose spell is Fire Arrow, Ice Missile, Lightning, Diamond Dust or Drain Life for skill 1 to 5, with power **20**; the man's is `Uncommon Wood Staff`, the woman's `Wood Staff`. A fighter gets the weapon of R2-ENGINE-290. The template runs at every change on the page, so D follows the last chosen skill. The record's effect units hold the spell and then 20 (`L2.04797`). The Start row's own staff with power 1 never reaches D.

## ROM2 LOAD of campaign state and the server's character file without worn items (EXP-2322)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-890 | ROM2 EN game0010 restores bank 754 = 3 and 772 = 0 with mission 20 alone. Ordinary departure adds town 2 and adds mission 21 if 772 has become nonzero (Medium for intervening play). | Medium | ● active (amended) | [EXP-2322](../experiments/EXP-2322-rom2-epic134-r4/EXP-2322.md), [EXP-2408](../experiments/EXP-2408-runs-2d/) |
| R2-SESSION-891 | ROM2 server character load without section D (worn items by name, Medium): EN L2.01818 and RU a2server L2.12154 return 0 when the reader's result, A, E or D is 0; the RU a2server reader L2.19422 leaves an absent section's out-parameter 0 | High / Medium | ● active | [EXP-2322](../experiments/EXP-2322-rom2-epic134-r4/EXP-2322.md) |

### R2-SESSION-890

Composition of published bodies and scans; EN addresses for the client, `scenario.dll` addresses equal in EN and RU.

1. **ScenarioLoad** `D2.00103` reads the 4096-byte bank raw (R2-SESSION-031, R2-SESSION-154), clears the available
   list and re-adds each saved record by kind and ID through `D2.00014` (kind 1) or `D2.00031` (other kinds), only
   when a catalogue entry matches and the pointer is not yet listed (R2-SESSION-033, R2-SESSION-575); then current =
   the node at the saved index (`D2.00265`, R2-ENGINE-750). Its only calls of the availability writers are these two,
   with saved IDs (R2-ENGINE-420).
2. **EnterLocation** (it stores current and clears bank slots 752..767, R2-ENGINE-750, R2-ENGINE-896) is reached from
   the client through the cell `L2.01972`. A raw dword scan of every section of EN `allods2.exe` finds four hits
   (EXP-2125 `evidence/measured/scans/en-globals.tsv`; R2-ENGINE-896): the binding store `L2.19423` and the calls
   `L2.01920` in the mission-end arm 0x41d, after LeaveLocation (EXP-2053 `out/code/listings/en-arm-41d.txt`), and
   `L2.01918`, `L2.01919` in the map view's frame routine at travel end (EXP-2053 `out/code/listings/en-map-select.txt`;
   R2-ENGINE-432; the routine `L2.00881` named by the registry). The LOAD entry and mission entry bodies contain neither
   (R2-SESSION-660, R2-ENGINE-1644). No direct reference to the cell exists in EN beyond these four scanned hits; a
   call through a copied value would escape the scan, the LOAD callees are unread and the RU hits are not classified.

So, as far as read (Medium), a LOAD of a save made in mission 10 or 20 offers the available records the save holds, no
more: departure records
are added only when a mission is left (R2-ENGINE-146: leaving 10 adds mission 20; leaving 20 adds town 2 and, when bank
slot 772 is nonzero, mission 21). The saved choice comes back: bank slots 752..767 (slot 754 holds 1 or 3 in the
original mission-10 and -20 saves, R2-SESSION-348) and slot 772 are the saved bytes, and current is the saved record
when it is in the rebuilt list. EnterLocation then clears 752..767 at that mission's end, after the departure has read
the bank.

**Confidence.** High for each cited body and for the scan's four hits. Medium for the whole: the LOAD-route callees
`L2.01829` and `L2.01830` are unread (R2-ENGINE-723, R2-ENGINE-1644), a call through a copy of the cell's value would
escape the dword scan, the rebuilt membership depends on unread allocation paths (R2-SESSION-575), and current is the
saved record only when the rebuilt order equals the saved one (R2-SESSION-033). RU: the four RU hits (R2-ENGINE-896) are
not classified here (Medium).

**Unknown.** Run: EN original, load game0010 (mission 20, slot 754 = 3); read bank slots 754 and 772, the available
list and current after the load and again after the mission ends.

**Amends.** R2-SESSION-348: its unread call sites are classified (mission-end arm and map frame routine); its Medium on
the LOAD callees stands.

**Builds on.** R2-ENGINE-146, R2-ENGINE-420, R2-ENGINE-432, R2-ENGINE-723, R2-ENGINE-750, R2-ENGINE-896, R2-ENGINE-1644,
R2-SESSION-031, R2-SESSION-033, R2-SESSION-154, R2-SESSION-348, R2-SESSION-575, R2-SESSION-660.

**Evidence.** [EXP-2322](../experiments/EXP-2322-rom2-epic134-r4/EXP-2322.md) Q80; EXP-2125
`evidence/measured/scans/en-globals.tsv`; EXP-2053 `out/code/listings/en-arm-41d.txt`, `en-map-select.txt`.

**Amended.** [EXP-2408 Q5](../experiments/EXP-2408-runs-2d/EXP-2408.md#q5). EN game0010, Medium assuming successful catalogue rebuild and ordinary victory. LOAD gives 754=3, 772=0, current and sole available mission 20. Departure removes 20 and clears current. Town 2 is added, mission 21 only if 772 has become nonzero. Entering town 2 clears 754 and leaves 772 unchanged.

### R2-SESSION-891

1. **RU `a2server.exe` reader `L2.19422`** (pass 01, `evidence/native/01/run-L2.19422.txt`, to `ret` at `L2.19424`):
   it stores 0 through all seven out-parameters (`L2.19425`..`L2.19426`); reads the magic, `cmp dword ptr [ebp - 8],
   0x4507989` / `je L2.19427`, else returns 0; loops while the position (stream slot `+0x14`) is below the length (slot
   `+0x38`), `cmp esi, eax` / `jae L2.19428` (return 1); reads a 16-byte header and dispatches on the tag `0x40a40a40`,
   `0x3a5a3a5a`, `0x55555555`, `0x41392521`, `0xaaaaaaaa` or `0xde0de0de`; any other tag returns 0 (`L2.19429`). The D
   arm `L2.19430` reads the body into `L2.19431`, descrambles it (`L2.19432`), compares the checksum (`L2.19433`) with
   the header, `cmp eax, dword ptr [ebp - 0x10]` / `jne L2.19434` (return 0), and stores `L2.19435` through the fifth
   out-parameter (`[ebp + 0x18]`, `L2.19436`). That out-parameter is loaded once after the zeroing, in that arm. A file
   without tag `0xde0de0de` therefore returns 1 with D = 0. EN `L2.08376` does the same (R2-SESSION-512).
2. **Loaders.** EN `L2.01818` (EXP-2052 `out/code/listings/en-charfile-server.txt`) and RU `a2server.exe` `L2.12154`
   (EXP-2248 `evidence/native/07-ru-srv/code-L2.12154.txt`) pass A, E, B, D, F, C and C's length in the same frame slots
   and then test `cmp dword ptr [ebp - 0x70], 0` / `je` (reader result), `[ebp - 0x14]` / `je` (A), `[ebp - 0x20]` / `je`
   (E) and `cmp dword ptr [ebp - 0x50], 0` / `jne L2.19437` (RU `jne L2.19438`) (D). Any zero stores 0 as the result
   and leaves (EN `L2.19439`, `jmp L2.19440`; RU `L2.19441`, `jmp L2.19442`) before the first field read (A `+0x2c`).
   B, C and F are not tested there; F is loaded only when present (R2-SESSION-516).
3. **Caller.** The RU own-file loader `L2.08681` returns the loader's result (EXP-2303 `evidence/native/08/code-L2.08681.txt`,
   `L2.08376`..`L2.19443`), as it returns 0 for a file it cannot open or one above 0xffff bytes (R2-SESSION-775). The
   EN in-process arm 0xbe `L2.08372` (R2-ENGINE-2630) reacts to a 0: for its own file it logs the text for a character
   made outside the server and calls `L2.01047`(0xb, 0xb, 0, Player), `L2.07019` and `L2.09655`; for an uploaded file it
   logs the invalid-character text and calls the producer `L2.00160`(Player, 25, 25, 25, 25, 1, 1).

So for a character file without section D the loader returns 0, as for a missing or corrupt file (High). Whether a
hero is then built is Medium for the EN in-process server, which takes the paths R2-ENGINE-2630 reads, and Unknown for
`a2server.exe`. RU `allods2.exe`'s loader equals EN (R2-ENGINE-2631, 712 of 712 masked).

**Confidence.** High for the RU `a2server.exe` reader body, the EN reader (R2-SESSION-512) and the loader tests in both
committed listings, so High that the loader returns 0. Unknown what follows a 0 in `a2server.exe`: `L2.08681` has no
direct call and no dword reference (R2-ENGINE-2631). The EN reaction is R2-ENGINE-2630's (the producer's body and `L2.01047` are unread there). That D is
the worn-item section is R2-SESSION-516's reading (High for framing, Medium for the name).

**Unknown.** What the joining player sees on `a2server.exe`. Run: RU `a2server.exe` with a character file whose D
section is removed and the other checksums kept; join and record whether the join is refused or a default hero is made.

**Builds on.** R2-ENGINE-2630, R2-ENGINE-2631, R2-SESSION-022, R2-SESSION-512, R2-SESSION-516, R2-SESSION-775.

**Evidence.** [EXP-2322](../experiments/EXP-2322-rom2-epic134-r4/EXP-2322.md) Q100; pass 01; EXP-2052
`out/code/listings/en-charfile-server.txt`; EXP-2248 `evidence/native/07-ru-srv/code-L2.12154.txt`; EXP-2303
`evidence/native/08/code-L2.08681.txt`.

## ROM2 EN archive arrays

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1123 | ROM2 EN archive arrays: two handlers transfer a count followed by one block, with four bytes or one byte per entry according to the handler. | High | ● active (branch candidate) | [EXP-2401](../experiments/EXP-2401-families-2a/) |

### R2-SESSION-1123

Both array entries pass through L2.02232. With archive +0x14 bit 0 clear, L2.01537 returns 1 and L2.04220 writes count +8. Otherwise L2.04177 reads the count for the resize. The transfer uses data +4 and count +8 with L2.01538 for output or L2.01539 for input. A count below 65535 fits one word. At or above it, the writer puts 0xffff then the dword.

| EN entry | Role | EN reference site |
|---|---|---|
| L2.26337 | Read resize L2.24034(count,−1), transfer count × 4 bytes via L2.26338 | dword L2.26339 |
| L2.09129 | Read resize L2.24225(count,−1), transfer count bytes via L2.24224 | dword L2.26340 |
| L2.26341 | Dword output for extended count, call L2.26342 when cursor + 4 exceeds end, store and advance +0x24 by four | call L2.26343 |

**Confidence.** Both movers test direction. Only L2.26338 scales the count by four before calling the buffered transfer.

**Unknown.** Which document operations dispatch through the two stored addresses, and short-read handling.

## A carrier leaving teamplay

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1277 | RU teamplay removal sends a still-carried rune home. In a ready match a kind-4 disconnect (menu exit too: Medium) leaves the player pending instead, units and carrier word kept, until a forced removal. | High / Medium | ✔ promoted (amended, partially retracted) | [EXP-0825](../experiments/EXP-0825-left-rows/EXP-0825.md), [EXP-2421](../experiments/EXP-2421-world-questions/EXP-2421.md) |

### R2-SESSION-1277

The disconnect callback stamps an unmarked human player with the session clock. In type 2 with kind 4, session +0x208 zero and the readiness check true, it replaces the stamp with 0x7fffffff. Ordinary removal needs a positive stamp strictly below the clock. The timer setter reached at L2.26686 requires type 0.

For an admitted player the pass visits the owner list from head to tail. It unlinks a matching world node, clears owner, sets health to -600 and body byte to 5 and queues the unit. It clears the group list and checks the hero corpse list before testing the enemy rune carrier. With the player still named it clears the carrier and timer, places the rune at its own team's start and sends the update before player deletion. The death drop of R2-ENGINE-6260 requires an owner. Actual death before removal can drop it first.

**Confidence.** High for the callback, ordered stores and home branch. Medium that menu exit and link loss converge there. The RU client type-2 exit path with application +0x63c zero closes the socket on kind 4. Transport delivery was not observed.

**Unknown.** When a pending player in teamplay is reached by the operator kick (`L2.26687`), the all-player removal `L2.19363` (callers `L2.26688`, `L2.26689`, `L2.26690`), the +0xa90 deadline tested in `L2.26691` (its setter not read) or `L2.26692` (no direct caller found), and deaths in between.

**Amends.** R2-ENGINE-5863.

**Amended.** R2-SESSION-1283 reads the removal ways and the join: a dropped player of a ready match cannot rejoin; the operator kick and the all-player removal run the pass at once, a hub query about his character sets the mark 300 clock steps ahead, the +0xa90 timer belongs to game type 0. This settles the Unknown above for the kick, the all-player removal and the +0xa90 setter's game type. `L2.26692` has no direct call and no stored address. Deaths before removal follow R2-ENGINE-6260.

## Arena readiness on admission

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1278 | RU arena readiness starts at zero in the client view. Record 0x5c sets it to one even with reason zero on admission. Clearing scores leaves it set. | High / Medium | ✔ promoted | [EXP-0825](../experiments/EXP-0825-left-rows/EXP-0825.md) |

### R2-SESSION-1278

The RU view constructor clears +0x49b8. The 0x5c arm stores 1 both on the direct reason-zero path and after the result window on a nonzero reason. The server sends zero reason on admission even with no scores, and when adding a name. Reasons 1 and 2 end rounds on score and time. The 0x5a arm clears names and scores. The panel test in R2-ENGINE-6439 then still selects the score for a listed player. A joined player whose name is in the list therefore sees his score in the W panel, not the ready text, from the admission record on (Medium).

The other direct writer copies the first dword of the 0xc2 payload. That builder would put 1 there in type 3. All 13 direct call sites found have type 1 or 2 paths. The player ready command stores its bit only for type 2.

**Confidence.** High for these branches and values. Medium for coverage of all writers. The linear decode found three direct client stores. Computed and bulk stores and indirect senders remain outside the census.

**Unknown.** Whether a ready line can be seen before the admission record arrives. Run: RU client on the RU server, game type 3, join an empty arena, open the panel by W and watch view +0x49b8 through `L2.26693` and the first round end.

**Amends.** R2-ENGINE-6439.

## A player gone from a teamplay match

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1283 | ROM2 RU a2server, ready teamplay, Winsock: after a lost line (menu exit: Medium) a player cannot rejoin; his units and rune stay. A hub query about his character (300 clock steps) or the operator removes him; time and match end do not. | High / Medium / Unknown | ● active (branch candidate) | [EXP-2421](../experiments/EXP-2421-world-questions/EXP-2421.md) |

### R2-SESSION-1283

RU `a2server.exe`, game type 2.

- **At the link end** `L2.26813` acts only on a human player with +0xa50 = 0. `L2.26738` stores the Session clock in +0xa50 and clears bytes +0x43 and +0x42. With link kind 4, Session +0x208 = 0 and `L2.21688` true, the stored value becomes `0x7fffffff` (`L2.26814`). Teams not ready, or another link kind: the clock stays, and the removal pass of a later tick removes him.
- **Nothing else** happens to him there on a loaded map: no unit, follower or rune write, no record to others.
- **Buildings.** Byte +0x43 = 0 makes the next building pass put his unit out of a shop (R2-ENGINE-7738) or an Inn (`L2.26815`) back on the map. `L2.08921` returns a fallen hero only with +0x43 nonzero.
- **Removal** (`L2.26691`), in order: the character record (`L2.08813`; Session +0x74 nonzero, hero present); his offers (`L2.26816`); every unit of list +0x24 off the map, owner 0, health -600, stage 5; his groups; the hero from the corpse list; a carried rune home with a score record and notice 0x101 - team (`L2.21344`); record 0x97 and ` has left the game`; the Player object. In type 2 a team then without a human ends the match (`L2.19337`, 3 or 4).
- **Ways to it.** Hub record type 0xe1 (arm `L2.26817`): a Player with that character and no link is answered 0 and gets +0xa50 = clock + 0x12c (`L2.26818`). Operator kick `L2.26819`: +0xa50 = clock - 1 and the pass at once. All-player removal `L2.19363` (callers `L2.26688`, `L2.26689`, `L2.26690`).
- **No timer.** The +0xa90 exit timer is started only in game type 0 (`L2.26820`). `L2.26692` has no direct call and no stored address.
- **Match end** (+0x208 = 1) removes nobody. `L2.19345..L2.26821` restarts only with no human Player left.
- **Rejoin.** `L2.08919`, called only for hub record 0xdd, rejects a new join with `Team play already started` while ready, with `Duplicated name` for an equal name and with `Shutdown initiated` after a match end. The one store that clears the mark after a join (`L2.26822`) runs from client message 2 on a live link of that player number (`L2.26823`); a dropped link is gone.
- **Census.** Direct stores to Player +0xa50: `L2.26687`, `L2.19369`, `L2.26824`, `L2.26822`, `L2.26818`, `L2.26814`, `L2.26825`, `L2.26826` (Church), `L2.26827`, `L2.26828`, `L2.26829`. Linear sweep of the inventoried functions; bulk copies are outside it.
- **Deaths.** No read step protects the abandoned units. A dying unit of the carrier's player drops the rune into the sack on its cell (R2-ENGINE-6260; Medium: composition, not run; how planners treat such units was not read).
- **The refused player.** The refusal text goes to the server's log. The hub gets record `0xd9` with the two ids and a reason code (`L2.21362`: 1 `Server full`, 2 `Duplicated name`, 8 `Team play already started`, 9 `Shutdown initiated`); a success sends record `0xd8` (`L2.26830`). What his screen shows was not read. A match hosted from `allods2.exe` was not read; it holds no rune names (R2-ENGINE-5863).

**Confidence.** High for the mark, the value `0x7fffffff`, the removal order, the listed stores, the three join refusals and the restart test. Medium that leaving by the menu reaches the server only as the link's end (no client message removes a player in type 2: the stores above; the client's exit path is R2-SESSION-1277's Medium), that a remaining pending player keeps the server from restarting in play, and that the hub asks when the dropped player signs in again.

**Unknown.** What makes the hub send 0xe1: the hub program was not read. Run: RU a2server teamplay, two clients, `#ready`, one takes the enemy rune; kill that client; then sign in again with the same character; watch his hero, the rune and the server log.

**Amends.** R2-SESSION-1277 (no rejoin; the removal ways), R2-ENGINE-5863 (the same clause).

**Builds on.** R2-ENGINE-6142, R2-ENGINE-5905, R2-ENGINE-6260.

## Owner of a Group and the Player whose list holds it

ROM2. The holder is the Player whose list holds the Group. The owner is Group +0x44.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| R2-SESSION-1291 | ROM2: in 141 distinct saves read (3581 Groups; 104 saves and 1340 Groups by the original) every Group names as owner the Player whose list holds it, and every member has that owner. None differs, is null or is unresolved. | High / Medium | ✔ promoted | [EXP-0835](../experiments/EXP-0835-group-owner/EXP-0835.md) |
| R2-SESSION-1292 | ROM2 EN: a unit's Group goes into the list of the unit's owner; no act found parts them (Medium); a Group made without a unit names nobody. SAVE writes both. LOAD keeps an owner earlier in the file, nulls a later or unknown one. | High / Medium | ✔ promoted | [EXP-0835](../experiments/EXP-0835-group-owner/EXP-0835.md) |

### R2-SESSION-1291

| Writer | Saves read | Groups | Groups without a member | Members | Owner is another Player, null or unresolved |
|---|---:|---:|---:|---:|---:|
| original, nothing of another program recorded before it | 25 | 297 | 17 | 879 | 0 |
| original, recorded research run | 49 | 707 | 34 | 2321 | 0 |
| original, saved after a LOAD of another program's file | 30 | 336 | 37 | 981 | 0 |
| another program | 37 | 2241 | 1797 | 1578 | 0 |

- Holder, owner key and the owner keys of the members are read at three places of the file.
- No save has a named owner that stands later in the list of Players: 0 of 0 differing Groups.
- Six saves were read to the end of the lists of Players and of the dead; a later section of them, an Outpost or a caster object, has no reader. They count with the recorded runs.
- The control rewrites one Group in memory to the key of an earlier Player, of a later Player, to 0 and to a key of nobody. The reader names each in all 96 saves that have a Player with one on each side. 45 saves have none.
- Of 1162 Groups past the first Player in the 104 saves, 1118 have the pair of holder and Group number of the map. The other 44 stand in four saves of hosted games of mission 10 with nine Players in place of eight; every holder there is one higher than in the map.
- The count shows that no save read parts the pair. It is no test of an act of play: no Group in it is known to come from a hand-over, Control Spirit or another act that makes a Group for another side, and past the first Player 1118 of 1162 Groups in the saves of the original stand as on the map. It does not support "no other act" in the card on the acts.

**Confidence.** High for the counts over the files read. Medium for the writer, which rests on the record of each file. The raw address in the Group's AI block +0x4c, nonzero and different in every Group, stands in all 104 saves of the original and is absent in 36 of the 37 files of another program.

**Unknown.** Saves outside the searched folders.

### R2-SESSION-1292

- Insert `L2.04535` takes the unit out of its old Group, appends it, and copies the unit's owner to Group +0x44 (`L2.15940`). It has 16 call sites. The append to a Player's Group list `L2.04047` has 15. Neither has a jump to it or a stored address.
- At every site but four kinds the list belongs to the Player whom the unit names as owner. The four are LOAD, the Group made without a unit, the Outpost and the return of a fallen hero, below. The makers are: the hand-over to another Player `L2.07385`, the hero `L2.00160`, the party on a new map `L2.01851`, the companions `L2.00174` and `L2.00175`, the group command, the unit maker of `L2.00171`, the typed command `L2.01062`, the units of a map `L2.00192`, Control Spirit, Summon, the unit maker of `L2.01850`, and LOAD.
- The hand-over `L2.07385` is called by two script instants (`L2.19096`, `L2.19097`) and by the escort quest of an Inn, at the take (`L2.19091`) and at the arrival (`L2.19093`): `R2-ENGINE-4530`, `R2-ENGINE-4531`.
- The Outpost puts the new Group into its own owner's list. The unit gets the owner of its template (`L2.26931`). The template is copied from a member of the Group whose owner the Outpost took (`L2.02533`, `L2.11727`). So the two agree unless one of them is changed; no store that changes an Outpost's owner in play was found.
- The return of a fallen hero (first arm of `L2.00160`) puts the hero named at the Player's +0x38 into that Player's unit list and, when he has no Group, into a new Group there. It neither reads nor sets his owner. The hand-over `L2.07385` does not touch +0x38. So a hero given to another Player who then fell and lost his Group would name the other Player. That play reaches this was not shown.
- A Player who leaves (`L2.06937`): his units get owner 0 and health -600, and his Group list is emptied.
- The constructor `L2.04046` stores 0 in Group +0x44. `L2.01851` can put a Group without a unit into the list, and it names nobody until a unit goes in. SAVE first deletes the Groups without a member of human Players (`L2.20443`, `R2-ENGINE-6524`).
- SAVE writes a Group under its holder and +0x44 as the raw address.
- The map of saved keys (`[L2.00805]+0xdc`) belongs to the server object: made at `L2.26932`, ended at `L2.26933`. LOAD from the menu builds a new server (`L2.01005`, `L2.11975`) and then reads the file (`L2.01093`). A key is added at five sites, all in serializers; before the first Player only 0 -> 0 is added (`L2.26934`). So no key of an older world is left. The second caller of the reader (`L2.01828`) needs server +0x1ac nonzero; the only store found on the server is the constructor's 0 (Medium).
- LOAD `R2.0084` registers the Player (`L2.05657`) before his Groups (`L2.26935`). It stores +0x44 at `L2.26936`, and lookup `L2.03199` gives the registered object or 0. So the holder himself and any Player before him stay the owner; a Player after him, or a key of nobody, gives 0. Then the unit's owner becomes the holder (`L2.14725`) and Group +0x44 stays.
- `L2.26937`, when the last member leaves a Group, reads the owner without a test for 0.

**Confidence.** High for the sites, the insert, SAVE, the lookup and its order, in EN. Medium for "no other act". The dword stores at displacement 0x44 were sorted by their routine (no script or table of that pass is kept). Of the stores at +0x14 (a unit's owner) and +0x28 (a Player's Group list) in the simulation code, 33 and 2 were read. Of the units among them, every one that stands in a Player's list gets its list and Group with its owner. One object under construction has no class told. 11 and 11 more stores were set aside by the name of their routine. Constants at +0x14 were set aside by value and name. A store through a computed address or by a block copy is not excluded, and no run was made.

**Unknown.** Whether play reaches the return of a hero who was given away. RU, a different file, was not read for this. What the original does in play with a file whose two values differ. Run: LOAD one with the owner of a Group set to a later Player, order a move, and read Group +0x44 before and after.

**Extends.** `R2-ENGINE-324`, `R2-ENGINE-732`, `R2-ENGINE-4530`, `R2-ENGINE-4531`, `R2-SESSION-145`.
