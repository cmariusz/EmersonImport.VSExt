---
applyTo: "**"
description: "CMsoft Import for PAC Machine Edition - how a PAC Machine Edition project of a PACSystems controller is organized and how its PLCopen XML files are built: reading imported files and writing new blocks (Structured Text, Ladder), variables and data types that PME compiles"
---
<!-- cmsoft:managed emerson-import - Prepare Workspace of CMsoft Import for PAC Machine Edition updates this file; delete this line to keep your own version -->
# PAC Machine Edition Projects and Their XML Files

How an Emerson PAC Machine Edition (PME) project of a PACSystems controller is organized, how the files that
**CMsoft Import for PAC Machine Edition** writes into `PmeImport/` are built, and how to write new blocks, variables
and data types (from scratch) that PME accepts and compiles. Everything here was verified with PME 10.7 on projects
made from the *PACSystems RX3i* template (CPU IC695CPE330): new objects were exported to PME and validated, PME's own
exports were read back. The examples are synthetic. The workflow (connect → import → edit → export → compile) and
the `pme_*` tools are in `emerson-import.instructions.md`.

## 1. The PAC Machine Edition project

A PME project holds one or more **targets**; a PLC target (type *Controller*, e.g. *PACSystems RX3i*) is one
controller. What the workspace mirrors of a PLC target:

| PME Navigator | Content | In the workspace |
| --- | --- | --- |
| Target → Logic → **Program Blocks** → `_MAIN` | The block the controller runs every sweep | `PmeImport/<project>/<target>/Logic/_MAIN.xml` (+ `_MAIN.st` for ST) |
| Target → Logic → Program Blocks → other blocks | Program blocks and user defined function blocks (UDFB) | `Logic/<block>.xml` (+ `<block>.st` for ST) |
| Target → **Data Types** | User defined data types (structures, UDT) | `Data Types/<type>.xml` |
| Navigator, tab *Variables* | The variable list of the target: mapped and symbolic variables, instances | `Variables.xml` |
| Target → **Hardware Configuration** | Racks, slots, modules and their parameters (CPU memory sizes, Ethernet ports) | `Hardware.xml` |
| Target → **Ethernet Global Data** | EGD exchanges | `EGD.zip` (what PME reads) and `EGD.xml` |
| HMI targets (QuickPanel, View), reference view tables, data watch lists | - | not handled by the add-on |

- **Execution.** The controller runs `_MAIN` once per sweep. Every other program block runs only when it is called -
  `CALL` in Ladder, `Name();` in Structured Text - in the order of the calls; a block that is never called never runs
  (it still compiles). A function block runs when one of its instances is called.
- **Block kinds** - `<addData name="www.ge-ip.com"><BlockType>` of the `pou`: `BLK` a program block (also `_MAIN`;
  `pouType="function"`), `FB` a user defined function block (`pouType="functionBlock"`). PME also has parameterized
  blocks, interrupt blocks and C blocks: read them; writing them from scratch was not verified.
- **Languages** (`pme_list_items` shows them): Ladder (LD), Structured Text (ST), Function Block Diagram (FBD),
  Instruction List (IL), C. Write ST or LD; read FBD and IL (section 6.3). **A block keeps its language:** PME refuses
  a block over one of the same name in another language (*Block "_MAIN" cannot be imported because it already exists
  in a different language*). The `_MAIN` of the RX3i template is Ladder: write `_MAIN` in Ladder (a `CALL` per block,
  section 6.2) - only the user can change its language in PME.
- **Block folders** of the Navigator are not part of the XML: an export keeps an existing block in its folder, a new
  block lands at the top of *Program Blocks*.
- **Typical organization:** `_MAIN` calls one block per function in a fixed order - input mapping (raw I/O to named
  variables, scaling), the control of each device (a UDFB per device type with one instance per device, or one block
  per device), sequences, alarms, output mapping; a simulation block called only while a simulation switch is on.
  The data of a device in a structured variable (a UDT) or in variables named `<Device>_<Signal>`.

## 2. The file: PLCopen XML (TC6) with the vendor data `www.ge-ip.com`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
  <fileHeader companyName="Emerson" productName="PAC Machine Edition" productVersion="10.7" creationDateTime="2010-03-26T00:00:00"/>
  <contentHeader name="LDPROG1">
    <addDataInfo name="www.ge-ip.com" vendor="Emerson"/>
    <coordinateInfo><ld><scaling x="2" y="2"/></ld></coordinateInfo>   <!-- Ladder blocks only -->
  </contentHeader>
  <types>
    <dataTypes>...</dataTypes>                 <!-- the file of a data type (section 3) -->
    <pous>
      <pou name="Pumps" pouType="function">
        <addData name="www.ge-ip.com"><BlockType>BLK</BlockType></addData>
        <interface>...</interface>             <!-- the variables of the block (section 5) -->
        <body>...</body>                       <!-- <st> or <ld> (section 6) -->
      </pou>
    </pous>
  </types>
</project>
```

- **No XML namespace** on `<project>`: PME writes and reads PLCopen without it.
- **Encoding UTF-8.** PME writes the declaration, a line break and the whole document on ONE line; the add-on indents
  it for the workspace and removes the indentation again on export. Whitespace between elements does not matter; the
  text of an element is its value - never wrap or indent the text of `<documentation>`, `<st>`, `<content>`,
  `<variable>`, `<expression>` onto lines of its own.
- `fileHeader` and `contentHeader` (with `addDataInfo`) as above; their values are not checked. A Ladder block also
  needs `coordinateInfo/ld/scaling x="2" y="2"` - the grid of section 6.2.
- **One block or data type per file**, the file name is its name. PME accepts several POUs in one file; the workspace
  keeps one per file so that each can be exported alone.
- PME's own export writes `<body>` before `<interface>` and adds `SizeData` (memory reserved for the block) and
  `VersionSettings` to the vendor data of the `pou`: leave both out of new files - PME adds its defaults.

Vendor data - `<addData name="www.ge-ip.com">`:

| Element | Where | Meaning |
| --- | --- | --- |
| `BlockType` | `pou` | `BLK` program block (`_MAIN` too), `FB` function block |
| `SizeData`, `VersionSettings` | `pou` | written by PME - not needed in new files |
| `UDTInfo MemoryType` | `dataType` | `Analog` or `Discrete` - required (section 3) |
| `VariableData Publish retentive DisplayFormat` | `variable` of an interface | how PME created the variable (`retentive="T"`, `DisplayFormat="Decimal"`) - optional in new files |
| `InstrInfo InstrID Flags FlagsEx` (+ `SegmentFlags`) | Ladder `contact`, `coil`, `block` | the instruction and the links of its grid cell - the export computes them (section 6.2) |
| `VarInfo Flags FlagsEx ConstType` | Ladder `inVariable`, `outVariable` | operand kind; `ConstType` 0 = INT constant, 1 = REAL constant - computed by the export |
| `WireList` (`WireInfo x y InstrID="5" Flags`), `dimension` | Ladder `pou` | the wires through empty cells, the size of the drawing (`width="31"`, `height` in rows) - computed by the export, which also raises the size of a block PME exported when you add rungs to it |

## 3. Data types (UDT)

```xml
<types>
  <dataTypes>
    <dataType name="PumpData">
      <baseType>
        <struct>
          <variable name="Cmd"><type><BOOL/></type><documentation>Run request</documentation></variable>
          <variable name="Running"><type><BOOL/></type></variable>
          <variable name="Speed"><type><REAL/></type></variable>
          <variable name="Starts"><type><DINT/></type></variable>
        </struct>
      </baseType>
      <addData name="www.ge-ip.com"><UDTInfo MemoryType="Analog"/></addData>
    </dataType>
  </dataTypes>
  <pous/>
</types>
```

- `UDTInfo MemoryType` is required - without it PME refuses the type (*'' is not a valid value for memory_types*).
  `Analog` takes members of any type.
- Member types: `BOOL`, `BYTE`, `WORD`, `DWORD`, `INT`, `UINT`, `DINT`, `REAL`, `LREAL` (a type with all of them was
  exported and validated), other data types (`<derived name="…"/>`); members may carry a `<documentation>`.
- A type must exist in PME before a block that uses it: `pme_export_folder` exports `Data Types/` first; a single
  block exported before its type fails (`0x80030002`, section 9).
- A variable of a data type is declared in the `<globalVars>` of a block (`<type><derived name="PumpData"/></type>`),
  not in `Variables.xml` - there it needs the project's internal type id (*Invalid data type*). Its members are read
  and written as `Pump1.Cmd` in Structured Text.

## 4. Variables (`Variables.xml`)

The variable list of the target. A file written by hand needs five elements per variable:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Variables>
<Variable><Name>LevelHigh</Name><Description>Level switch high</Description><DataType>BOOL</DataType><Retentive>YES</Retentive><IOAddress>%I00001</IOAddress></Variable>
<Variable><Name>Pump1_Contactor</Name><Description>Pump 1 contactor</Description><DataType>BOOL</DataType><Retentive>NO</Retentive><IOAddress>%Q00001</IOAddress></Variable>
<Variable><Name>TankLevelRaw</Name><Description>Tank level, 0-32000</Description><DataType>INT</DataType><Retentive>YES</Retentive><IOAddress>%AI00001</IOAddress></Variable>
<Variable><Name>Setpoint</Name><Description>Pressure setpoint, bar</Description><DataType>REAL</DataType><Retentive>YES</Retentive><IOAddress>%R00011</IOAddress></Variable>
<Variable><Name>LeadRequest</Name><Description>The lead pump should run</Description><DataType>BOOL</DataType><Retentive>NO</Retentive></Variable>
</Variables>
```

- `IOAddress` maps the variable to reference memory (section 7); without it the variable is **symbolic** (PME
  allocates it; PME's export writes `&lt;Symbolic&gt;`). `Retentive` is `YES` / `NO`.
- **PME's export** has more elements per variable: `ArrayDimension1` / `ArrayDimension2` (number of elements, `0` =
  no array), `Publish`, `OPCAccessLevel`, `MarkAsUsed`, `Force2`, `InitialValue` (`0`, `0.0`, `0, 0, 0` for an
  array), `MaxLength`, `DisplayFormat` (`On / Off`, `Decimal`, `General format`), `DataSourceClsid`, `DataSource`
  (`Controller`). The elements of an array (`Table[0]` ...), of a structured variable (`Pump1.Cmd`) and of a function
  block instance (`Ton1.Q`) are `<Variable>` children of their variable.
- **Elements are not exported:** the add-on leaves the children of structured variables and instances out of the file
  PME reads - PME creates them from the variable and its type. Change them in the data type, not here.
- **Retentive:** variables at `%I`, `%AI`, `%AQ`, `%R` must be retentive - PME sets it and warns (*4394: Variable
  must be retentive for memory area*); PME also makes symbolic non-BOOL variables and instances retentive (*4360*).
  Write `YES` for them and the warnings go away.
- **Names:** case-insensitive; letters, digits and `_`. PME refused the single-letter names
  `S` and `R` (`0x800A03EB` on export) - avoid single letters; use names like `Pump1_Run`, `TankLevel`, `Alm_PumpFault`.
- Instead of `Variables.xml` a block can declare the variables it uses in the `<globalVars>` of its interface (section
  5): PME creates them with the block. **A variable keeps its first definition:** a block export does not change the
  type of a variable that exists already, and a block export that fails can leave its `<globalVars>` behind as
  variables. A later block that declares the name with another type then gets *8022: Type mismatch* - use a new name
  or correct the variable in `Variables.xml` / PME.
- Export `Variables.xml` before the blocks (`pme_export_folder` does), and keep each global variable in ONE place -
  either `Variables.xml` or one block's `<globalVars>`.

## 5. Blocks

**A program block** (`BLK`) declares the global variables it uses (optional when they are in `Variables.xml`):

```xml
<pou name="PumpControl" pouType="function">
  <addData name="www.ge-ip.com"><BlockType>BLK</BlockType></addData>
  <interface>
    <globalVars>
      <variable name="Pump1"><type><derived name="PumpData"/></type><documentation>Pump 1</documentation></variable>
      <variable name="Pump1Ctl"><type><derived name="PumpFB"/></type><documentation>Pump 1 control</documentation></variable>
      <variable name="StartDelay"><type><array><dimension lower="0" upper="3"/><WORD/></array></type></variable>
    </globalVars>
  </interface>
  <body><st></st></body>      <!-- ST: the code is in PumpControl.st -->
</pou>
```

- **Arrays:** in PME's XML the `upper` of a `dimension` is the NUMBER of elements, not the last index:
  `<dimension lower="0" upper="10"/>` is `Table[0]` ... `Table[9]` (PME writes it so and reads it so). A Ladder timer
  instance is `<dimension lower="0" upper="3"/><WORD/>` - 3 WORDs.

**A function block** (UDFB, `FB`) has inputs, outputs and local variables that keep their values between calls:

```xml
<pou name="PumpFB" pouType="functionBlock">
  <addData name="www.ge-ip.com"><BlockType>FB</BlockType></addData>
  <interface>
    <inputVars>
      <variable name="Cmd"><type><BOOL/></type><documentation>Run request</documentation></variable>
      <variable name="Overload"><type><BOOL/></type></variable>
      <variable name="Reset"><type><BOOL/></type></variable>
    </inputVars>
    <outputVars>
      <variable name="Contactor"><type><BOOL/></type></variable>
      <variable name="Fault"><type><BOOL/></type></variable>
      <variable name="Starts"><type><DINT/></type></variable>
    </outputVars>
    <localVars>
      <variable name="LastContactor"><type><BOOL/></type>
        <addData name="www.ge-ip.com"><VariableData Publish="0" retentive="T" DisplayFormat="On / Off"/></addData>
      </variable>
    </localVars>
  </interface>
  <body><st></st></body>
</pou>
```

- An instance is a variable of the FB type (`<derived name="PumpFB"/>`, in a block's `<globalVars>`). In ST:
  `Pump1Ctl(Cmd := Pump1.Cmd, Overload := Pump1_Overload, Reset := ResetButton);` then `Pump1.Fault := Pump1Ctl.Fault;`.
  Inside the FB its own variables are used without a prefix.
- Export the FB before the blocks that declare its instances (`pme_export_folder` orders the files).
- Ladder cannot write an element of an instance (*9683: Elements of function block instance variables cannot be used
  as outputs*) - copy outputs into variables in ST, or call the FB from an ST block.

**A new block from scratch:** write `Logic/<Name>.xml` (as above, `<body><st></st></body>` for ST) and, for ST,
`Logic/<Name>.st` with the code; export the folder or the `.st` (the add-on puts the code into the block). Then call
the block from `_MAIN`.

## 6. Bodies

| Body | Language | Write it? |
| --- | --- | --- |
| `<body><st>…</st></body>` + the `.st` file | Structured Text | **Yes** - edit the `.st` file (section 6.1) |
| `<body><ld>` with `contact`, `coil`, `block`, `inVariable`, `outVariable`, `comment` | Ladder | **Yes** - positions and connections; the export computes PME's vendor data (section 6.2) |
| FBD, IL, C bodies | Function Block Diagram, Instruction List, C | No - read only (section 6.3) |

### 6.1 Structured Text

PME stores the ST of a block in `<body><st>` encoded twice (HTML inside XML: `&lt;br/&gt;` for a line break): never
edit it there. The add-on writes the plain text to `<block>.st` and puts it back on export; errors of the validation
point to lines of the `.st` file.

```st
(* PumpFB - one pump: the contactor follows the request unless the pump has a fault. *)
IF Overload THEN
    Fault := 1;
ELSIF Reset THEN
    Fault := 0;
END_IF;
Contactor := Cmd AND NOT Fault;

// count the starts: rising edge of the contactor
IF Contactor AND NOT LastContactor THEN
    Starts := Starts + 1;
END_IF;
LastContactor := Contactor;
```

Validated without errors in PME 10.7:

- Statements: `:=`, `IF / ELSIF / ELSE / END_IF` (`ELSEIF` is accepted too), `CASE x OF 1: … 2, 3: … 4..9: … ELSE …
  END_CASE;`, `FOR i := 1 TO 10 BY 1 DO … END_FOR;`, `WHILE … DO … END_WHILE;`, `REPEAT … UNTIL … END_REPEAT;`,
  `EXIT;`, `RETURN;`; comments `(* … *)` and `// …`.
- Operators in expressions: `+ - * /`, `MOD`, `**` (power), `AND OR XOR NOT` (also on WORDs), `= <> < <= > >=`,
  parentheses. Literals `5`, `-7`, `100000`, `1.5`, `-2.5`, `1.0E3`, `16#FF`, `2#1010`.
- **BOOL values are `1` and `0`:** `TRUE`, `FALSE` and `ON` are *8004: Unknown variable*.
- Arrays `Table[Idx]` with a variable index; members of structured variables `Pump1.Cmd`; outputs of instances
  `Pump1Ctl.Fault`.
- System variables (section 7): `IF #FST_SCN THEN … END_IF;`, `Blink := #T_SEC;`, `#T_100MS`, `#ALW_ON`.
- Calls: a block `Pumps();`, an FB instance `Inst(In1 := x, In2 := y);` with outputs read as `Inst.Out`.
- **Built-in functions are statements, not expressions.** Pass the inputs, then the output variable - or call them
  with formal parameters (`IN :=`, `Q =>`):

  ```st
  INT_TO_REAL(TankLevelRaw, TankLevel);          (* TankLevel := REAL of TankLevelRaw *)
  INT_TO_REAL(IN := TankLevelRaw, Q => TankLevel);
  REAL_TO_INT(Speed, SpeedRaw);
  ABS_REAL(Deviation, AbsDeviation);
  SQRT_REAL(Flow, FlowRoot);
  SIN(Angle, SinAngle);
  EXPT(Base, 2.0, Square);                       (* or Square := Base ** 2.0; *)
  ```

  Verified this way: `INT_TO_REAL`, `REAL_TO_INT`, `INT_TO_DINT`, `DINT_TO_INT`, `DINT_TO_REAL`, `REAL_TO_DINT`,
  `INT_TO_WORD`, `WORD_TO_INT`, `TRUNC_INT`, `ABS_INT`, `ABS_REAL`, `SQRT_REAL`, `SIN`, `EXPT`, `MOVE_INT(IN, Length,
  Q)`. `x := SQRT(y);`, `ABS(x)`, `SIN(x)`, `LN(x)`, `EXP(x)`, `LOG(x)`, `SEL(…)`, `MIN(…)`, `MAX(…)`, `LIMIT(…)` inside
  an expression are *8604: Statement missing semicolon* / *8601: Expected: :=* - write `IF` for MIN / MAX / LIMIT /
  SEL. A formal call needs every input: `ROL_WORD(IN := w, N := 1, Length := 1, Q => w);`, `SHIFTL_WORD` also `B1`
  (*8107: Missing required input operand*).
- **Timers and edges** are built-in function block types - declare the instance in `<globalVars>`
  (`<derived name="TON"/>`): `TON`, `TOF`, `TP` with `IN`, `PT` → `Q`, `ET` (`PT` and `ET` are DINT milliseconds),
  `R_TRIG`, `F_TRIG` with `CLK` → `Q`:

  ```st
  StartDelay(IN := Pump1_Request, PT := 5000);       (* 5 s *)
  Pump1_Start := StartDelay.Q;
  StartEdge(CLK := StartButton);
  IF StartEdge.Q THEN
      Starts := Starts + 1;
  END_IF;
  ```

  `CTU` / `CTD` are not types in ST (`0x80030002` on export) - count with an `R_TRIG` and an INT / DINT.
- **Not in ST** (each one was a validation error):
  - `T#5s` time literals (*8605: Unclosed parenthesis* / *8604*) - write milliseconds as a DINT: `PT := 5000`;
  - direct addresses `%Q00010 := %I00001;` (*8609: Invalid statement: '%'*) - declare variables at the addresses
    (section 4) and use their names;
  - bit access of a word `Status.X3`, `Status.3` (*8004* / *8604*) - use BOOL variables;
  - implicit conversion: `RealVar := IntVar;`, `IF RealVar > IntVar`, `WordVar := IntVar;` and an INT constant in a
    REAL expression (`Flow * 2`) are *8022: Type mismatch between variable and instruction* - convert with
    `INT_TO_REAL(...)`, `INT_TO_WORD(...)` and write REAL constants with a decimal point (`Flow * 2.0`).

### 6.2 Ladder

Write a Ladder block as PLCopen XML with the **positions and the connections** of its elements only. PME needs
vendor data on every element (instruction ids, the flags that draw the links of parallel branches, the wires): the
export to PME computes it, moves every coil to the last column and every operand next to its pin, and refuses - with
the element and the reason - what PME would drop or misread. A block PME exported carries that data already: when you
change the connections of an existing rung, remove the `<addData>` of the elements you changed (or of all elements of
the block), and the export computes the whole block again.

**The block file** `Logic/<Block>.xml` (one block per file; `_MAIN` is the Ladder block PME runs - export your
`_MAIN.xml` over the template's empty one):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
  <fileHeader companyName="Emerson" productName="PAC Machine Edition" productVersion="10.7" creationDateTime="2026-01-01T00:00:00"/>
  <contentHeader name="LDPROG1"><addDataInfo name="www.ge-ip.com" vendor="Emerson"/><coordinateInfo><ld><scaling x="2" y="2"/></ld></coordinateInfo></contentHeader>
  <types><pous><pou name="Pumps" pouType="function">
    <addData name="www.ge-ip.com"><BlockType>BLK</BlockType></addData>
    <interface><globalVars>
      <variable name="Start"><type><BOOL/></type><documentation>Start push button</documentation></variable>
      <variable name="StartDelay"><type><array><dimension lower="0" upper="3"/><WORD/></array></type></variable>
    </globalVars></interface>
    <body><ld>
      <leftPowerRail localId="0"><position x="0" y="0"/></leftPowerRail>
      <comment localId="1" height="2" width="42"><position x="2" y="0"/><content>Pump P1: start / stop</content></comment>
      ... rungs ...
    </ld></body>
  </pou></pous></types>
</project>
```

- **Variables:** every variable the block uses is declared in `<globalVars>` (PME creates it with the block) or in
  `Variables.xml` (exported before the blocks). A timer needs a variable of 3 WORDs (`StartDelay` above). System
  bits are used by name: a contact on `#T_SEC` blinks, one on `#FST_SCN` is closed in the first sweep.
- **The grid:** column = x / 2 (1 to 10), row = y / 2; one element per cell; coils in column 10 (x = 20). Each rung
  takes rows of its own, the rows below it its parallel branches; a `<comment>` takes a row of its own (x = 2).
- **Connections:** an element's `<connectionPointIn>` names the element that powers it - `refLocalId="0"` is the left
  power rail; `formalParameter="ENO"` / `"Q"` names the output pin of a box. Power flows left to right: the source is
  always in a column left of its target. **Parallel (OR):** the element after the branches has one
  `<connectionPointIn>` per branch (branches on the rows below; the link closes at the right edge of the rightmost
  branch). **Two outputs:** two coils (or contacts) on two rows connect to the same element.
- **Contact** (`negated="true"` = normally closed, `edge="rising"` / `"falling"` = transition):
  `<contact localId="2"><position x="2" y="2"/><variable>Start</variable><connectionPointIn><connection refLocalId="0"/></connectionPointIn><connectionPointOut/></contact>`
- **Coil** (`negated="true"`, `storage="set"` / `"reset"`; a coil ends its rung - read its variable with a contact):
  `<coil localId="5"><position x="20" y="2"/><variable>Run</variable><connectionPointIn><connection refLocalId="4"/></connectionPointIn></coil>`
  One coil per variable: a second coil of it (an `OUT` and a `SET`, two blocks) is the warning *8124: Coil conflict*.
- **Box** (a timer, compare, math, move or conversion): occupies one column and one row per pin, from its position
  down. Power into `EN` (and `R` of ONDTR); power out of `ENO`, or of `Q` of a compare. Values come from operands:
  `<inVariable localId="3"><position x="2" y="4"/><expression>50</expression><connectionPointOut/></inVariable>`
  (a variable or a constant - `50`, `1.5`) into an input pin, and a result goes to
  `<outVariable localId="7"><expression>Speed</expression><connectionPointIn><connection refLocalId="6" formalParameter="Q"/></connectionPointIn></outVariable>`
  (the export puts operands left / right of their pin). Keep the rows of a box's operands free of other branches.

  ```xml
  <block localId="4" typeName="TMR_TENTHS" instanceName="StartDelay"><position x="4" y="2"/>
    <inputVariables>
      <variable formalParameter="EN"><connectionPointIn><connection refLocalId="2"/></connectionPointIn></variable>
      <variable formalParameter="PV"><connectionPointIn><connection refLocalId="3"/></connectionPointIn></variable>
    </inputVariables><outputVariables/></block>
  <coil localId="5"><position x="20" y="2"/><variable>Run</variable><connectionPointIn><connection refLocalId="4" formalParameter="ENO"/></connectionPointIn></coil>
  ```

  | Boxes | Pins by row (inputs → outputs) |
  | --- | --- |
  | `TMR_SEC`, `TMR_TENTHS`, `TMR_HUNDS` (on delay), `OFDT_SEC/_TENTHS/_HUNDS` (off delay) | EN, PV → ENO; `instanceName` = the 3-WORD variable, PV in the unit of the name |
  | `ONDTR_SEC/_TENTHS/_HUNDS` (retentive on delay) | EN, R, PV → ENO |
  | `EQ`, `NE`, `GT`, `GE`, `LT`, `LE` + `_INT` / `_DINT` / `_REAL` | EN, IN1, IN2 → Q (row 1, power) |
  | `RANGE_INT`, `RANGE_DINT` | EN, L1, L2, IN → Q (row 1, power) |
  | `ADD`, `SUB`, `MUL`, `DIV` + `_INT` / `_DINT` / `_REAL`, `MOD_INT` | EN, IN1, IN2 → ENO, Q (row 1) |
  | `MOVE_BOOL`, `MOVE_INT`, `MOVE_DINT`, `MOVE_REAL`, `MOVE_WORD` | EN, IN → ENO, Q (row 1) |
  | `INT_TO_REAL`, `REAL_TO_INT`, `DINT_TO_REAL`, `REAL_TO_DINT`, `INT_TO_DINT`, `DINT_TO_INT`, `ABS_INT/_DINT/_REAL` | EN, IN → ENO, Q (row 1) |

  A data output (`Q` of math, move, conversion) goes to an outVariable, or straight into the next box placed in the
  next column on the same row - never to a contact or a coil. Boxes chain their power through `ENO` → `EN`. A box of
  three rows leaves no cell for the `IN2` operand of a box right next to it: for arithmetic in several steps write each
  result to a variable (outVariable) and read it in the next box, one box per rung.
- **Calling a block** (from `_MAIN`; blocks without parameters):
  `<block localId="2" typeName="CALL" instanceName="Pumps"><position x="2" y="2"/><inputVariables><variable formalParameter="EN"><connectionPointIn><connection refLocalId="0"/></connectionPointIn></variable></inputVariables><outputVariables/></block>`
  A function block instance, a parameterized block, counters and the other instructions of PME (shifts, bit
  operations, `PID`, `COMM_REQ`, ...) are not in the table: put them into an ST block, or copy the rung from a block
  PME exported (its vendor data included) and change only the variables.
- After the export, `pme_compile`: PME's problems of Ladder name the rung (`[LD Block,'Pumps': Rung 4]` - comments
  count as rungs).

What the vendor data means (the export writes it; read it to understand a block PME exported): every cell of the grid
carries `InstrInfo/@Flags` - `0x001` power from the left, `0x100` the left neighbour is no rail, `0x404` power to the
right, `0x202` a link up at the right edge of the cell, `0x808` a link down, `0x0F0` the body of a contact or wire
(`0x010` of a coil). PME recomputes the horizontal bits but takes the vertical ones as written - a branch without them
is *8134: Unexpected end of rung*. `InstrID` is the instruction: contacts 1 (NO), 2 (NC), 354 / 355 (transitions);
coils 13, 14 (negated), 17 (SET), 18 (RESET); `CALL` 29; boxes by name (`<PME>\fxversapro\instructions.xml`).
Without `InstrInfo` PME drops a contact or coil silently and fails on a box (`0x80010105`).

### 6.3 FBD, IL and C - read only

A Function Block Diagram body is graphical like Ladder (`block`, `inVariable`, `outVariable`, connections by
`refLocalId`, PME's layout in its vendor data); read it by following the connections from the outputs back to the
inputs. Instruction List and C blocks: read them, never generate them. Rewrite such logic in ST or Ladder if the user
agrees.

## 7. PACSystems memory, addresses and system variables

| Memory | Meaning | Unit | Size in the RX3i template |
| --- | --- | --- | --- |
| `%I` / `%Q` | discrete inputs / outputs | bit | 32768 each |
| `%M` | internal discrete | bit | 32768 |
| `%T` | temporary discrete (never retentive) | bit | 1024 |
| `%G` | Genius global data | bit | 7680 |
| `%S`, `%SA`, `%SB`, `%SC` | system status (read only) | bit | 128 each |
| `%AI` / `%AQ` | analog inputs / outputs | word | 64 each |
| `%R` | registers | word | 1024 |
| `%W` | bulk memory | word | 0 |
| symbolic | variables without an address (PME allocates them) | | 32768 bits, 65536 words |

- Addresses as PME writes them: `%I00001`, `%Q00001`, `%M00001`, `%T00001`, `%AI00001`, `%AQ00001`, `%R00001`. A BOOL
  sits at a bit (`%I`, `%Q`, `%M`, `%T`), an INT / WORD at one word (`%AI`, `%AQ`, `%R`, `%W`), a DINT / REAL takes two
  words (`%R00011` = `%R00011`-`%R00012`): leave the second word free.
- The sizes are parameters of the CPU (`Hardware.xml`, group *Memory*): a project that needs more `%AI`, `%AQ` or `%R`
  needs a hardware change - the user's decision.
- Retentive: `%I`, `%AI`, `%AQ`, `%R` always (section 4); `%T` never.
- **System variables** (`%S`): `#FST_SCN` (on in the first sweep), `#LST_SCN` (last sweep), the clock contacts
  `#T_10MS`, `#T_100MS`, `#T_SEC`, `#T_MIN`, and `#ALW_ON`, `#ALW_OFF`. Used by name in ST (all of them validated)
  and as contacts in Ladder (`#FST_SCN`, `#T_SEC` validated).
- Real I/O addresses come from the hardware configuration (the modules and their reference addresses): ask the user
  or take them from the I/O list of the specification.

## 8. `Hardware.xml` and EGD

- `Hardware.xml` is `<hardware_configuration version="7">`: racks → slots → modules (catalog numbers, e.g.
  `IC695CPE330`) → groups of parameters (`<group><name>LAN 1</name> … <parameter><name>IP Address</name><value>…`).
  Change a value in place; the export reads the whole file (about 700 warnings about read-only parameters are normal).
- **A new RX3i project does not validate as created:** *8300: Invalid configuration for Ethernet module [HWC Location:
  0.2.0, LAN 1:IP Address]* (and LAN 2) until both LAN ports have IP addresses (group `LAN 1` / `LAN 2`, parameters
  `IP Address`, `Subnet Mask`).
- `Hardware.xml` and EGD change the controller configuration: export them only when the user asks
  (`pme_export_folder` with `parts`).

## 9. Writing a project from scratch

1. **Project:** the user creates it in PME (*File → New Project*, template *PACSystems RX3i*, the CPU of the
   specification), sets the LAN 1 / LAN 2 IP addresses, saves and **closes PME**. The add-on does not create projects.
2. **Import** the target (`pme_connect` with `projectName`, `pme_import_device`): the workspace gets `_MAIN.xml` (the
   template's Ladder), `Variables.xml` and `Hardware.xml`.
3. **Files**, one object per file in `PmeImport/<project>/<target>/`: `Data Types/` → `Variables.xml` (I/O at their
   addresses, then data; retentive where section 4 says) → function blocks → program blocks (ST: `.xml` + `.st`;
   Ladder: `.xml`) → `_MAIN.xml` (Ladder: one `CALL` per block, in execution order).
4. **Export** the folder (`pme_export_folder`, parts `udts`, `variables`, `blocks` - it orders the files: types,
   variables, function blocks, the blocks that use them) or file by file in that order.
5. **Compile** (`pme_compile`, `pme_get_problems`), fix the files, export them again, compile - until 0 errors. PME
   reports the problems of all blocks at once; fix all of one kind, then compile again.
6. **Import** the target again: every file in PME's form (Ladder with its vendor data). The user downloads and tests
   in PME (or in the PACSystems Simulator) - `pme_open_in_pme` hands the project over.

Messages seen and their fixes:

| Code | Message (shortened) | Fix |
| --- | --- | --- |
| `8004` | Unknown variable 'TRUE' / 'x' | BOOL values `1` / `0`; declare the variable (section 4) |
| `8022` | Type mismatch between variable and instruction | no implicit conversion: `INT_TO_REAL(...)`, REAL constants `2.0`; an existing variable of another type (section 4) |
| `8601` / `8604` | Expected: := / Statement missing semicolon | a function inside an expression (call it as a statement), `T#…` literal, `Word.3` (section 6.1) |
| `8605` | Unclosed parenthesis detected | `T#…` in a call - DINT milliseconds |
| `8603` / `8609` | Unexpected token / Invalid statement: '%' | a direct address in ST - use a variable at that address |
| `8107` | Missing required input operand 'Length' | a formal call needs every input |
| `8134` | Unexpected end of rung | Ladder branch without its links - remove the `<addData>` of the rung's elements and export again |
| `9523` | Disconnected operand | an operand not next to its pin, or a row of a box's operands used by another branch |
| `9567` | Disconnected instruction | a box not wired as PME expects - its operands not next to their pins, no power into `EN` |
| `9683` | Elements of function block instance variables cannot be used as outputs | no coil on `Inst.Out` - ST |
| `8124` (warning) | Coil conflict at x | one coil per variable |
| `8300` | Invalid configuration for Ethernet module … IP Address | LAN 1 / LAN 2 IP addresses (section 8) |
| `4360`, `4394` (warnings) | Setting the Retentive property to True / Variable must be retentive | `Retentive` `YES` (section 4) |
| `0x80030002` on export | a data type or function block it uses does not exist | export the type / FB first; `CTU` is no type in ST |
| `0x800A03EB` on export | PME refused the block without a reason | seen for the variable names `S` and `R` - rename |
| `0x80010105` on export | PME failed inside the import | a Ladder element PME cannot read - the export refuses what it knows; report the rest |
| *already exists in a different language* | | a block keeps its language (section 1) |

## 10. Reading an imported project quickly

- Start at `_MAIN`: its `CALL`s (Ladder) or `Name();` lines (ST) give the blocks and their order; follow them.
- The interfaces between blocks are the global variables: `Variables.xml` (mapped ones are the I/O and the data other
  devices read - HMI, EGD, Modbus) and the `<globalVars>` of the blocks.
- In Ladder read a rung from the left rail: contacts in series are AND, parallel branches OR, boxes in the order of
  their `ENO` → `EN` chain. `pme_get_problems` names the rung (comments count as rungs).
- Describe what each block does in `.github/ProjectDescription.md` (the rule of `emerson-import.instructions.md`), not
  in these files.
