# Ecosystem UI requirements

The official UI of ecosystem: one set of datatypes, read from one reading of the facts and shown by every technology. This page records the requirements before any code of the official UI exists (wiki first). The status panel requirements (`Status-panel-requirements`) remain the requirements of the panel block and are met by the same types.

Published here from the wiki of the private repository ecosystem-ops (the same page, commit `50c55f3`), where the status panel requirements (`Status-panel-requirements`, `PAN-REQ-...`) named below live. The type set and the parser are in this repository (`src`, `types`); its README carries the same open points.

Source of the page: the operator's word to the lead of 08:06:18+01:00 on 17 December 2026, verbatim: "I have a better idea. I need you to kickoff a design pass for new requirements meant to create the official UI for ecosystem. The initial scope will be using typescript only, because the full scope requires establishing the datatypes first as type definitions in LabVIEW, following the datatypes that typescript uses. Do not create a single datatype, you will establish a coherent set of datatypes that can be ported into LabVIEW once the design has been established."

Publication: the type set and the parser are published in the public repository `svelderrainruiz/ecosystem-ui` (main `3be8a9f`, 08:29:07+01:00 on 17 December 2026) on the operator's word of 08:26:24+01:00 of that day, verbatim: "publish the type set and the parser (not the live frame fixture) in svelderrainruiz/ecosystem-ui, with the UI requirements on its wiki". This page is on the wiki of that repository too; the frame of the live panel holds host facts and stays in ecosystem-ops.

### UI-REQ-001: One official UI, one contract
- **Requirement.** The official UI shall be built from one set of datatypes (the type set); every technology that shows the facts (TypeScript page, LabVIEW panel, gateway, tests) shall read the same types, so a value has one form, one unit and one state wherever it appears.
- **Rationale.** Two panels with two grammars drifted on 17 December 2026 (a name cut one character short, a runner fact not read, lines without fact form); one contract makes such a fault visible once, in the type-check.
- **Acceptance.** The reference reading of the type set (`tools/ecosystem-ui/examples`) compiles against the types; the live frame maps into a `Reading` without a field left over (phase 1b).
- **Evidence.** Met 17 December 2026, 08:22:06+01:00 (ecosystem-ops main `88e072c`): the live frame of 08:15:19+01:00 maps into a `Reading` by `parseFrameText` (`tools/ecosystem-ui/src/parse.ts`) with no field left over (38 lines, 36 facts, 0 malformed lines, the health row and the age against `now`).
- **Status.** `Met` (the page that shows the reading is not part of this requirement).
- **Source.** The operator's message of 08:06:18+01:00 on 17 December 2026.

### UI-REQ-002: Phase 1 in TypeScript only
- **Requirement.** The first scope shall be TypeScript only: the type set, its reference example and its type-check (`tsc --noEmit`, strict). No LabVIEW file is created in phase 1.
- **Rationale.** The operator's word: the full scope requires the datatypes first as type definitions in LabVIEW, following the datatypes that TypeScript uses; so the types are designed once and ported, not written twice.
- **Acceptance.** `npm run typecheck` in `tools/ecosystem-ui` exits 0; the directory holds no binary file.
- **Evidence.** Met 17 December 2026, 08:11:07+01:00 (ecosystem-ops main `525b725`): `tools/ecosystem-ui` holds 9 type files (eight domains and `index.ts`), `examples/reference-reading.ts`, `tsconfig.json` strict, `package.json` with one development dependency (`typescript` 5.9.3, installed inside the directory, `node_modules` ignored by git); `npm run typecheck` exits 0; no binary file. Phase 1b, same day 08:22:06+01:00 (main `88e072c`): `src/` (format, time, parse, index) and `test/parse.test.ts`; two development dependencies (`typescript` 5.9.3, `@types/node`), both inside the directory; no binary file committed.
- **Status.** `Met` (phases 1 and 1b in TypeScript; phase 2, the LabVIEW port, is open).
- **Source.** The operator's message of 08:06:18+01:00 on 17 December 2026.

### UI-REQ-003: A coherent set of datatypes, not one
- **Requirement.** The type set shall be a coherent set, portable to LabVIEW, in eight domains: vocabulary (12 enums: state, state word, colour, unit, limit kind, line kind, block kind, request, reference kind, lane state, order state, record state), time (time stamp, time of day, date, offset), values (quantity, limit, entry, age, fact, change entry, change, health, line, the `Read` form), the reading (banner, reading), the frame (body, encoded frame, frame format), documentation links (page, links), layout (rectangle, font, block), and the objects of ecosystem (repository, reference, record, lane, order, handoff). Every type shall name its LabVIEW form and the name of its type-definition file.
- **Rationale.** One datatype would be one string per row and would carry no unit, no state and no age; a set lets each technology bind its controls to one type and keeps the port mechanical.
- **Acceptance.** Every domain has a file in `tools/ecosystem-ui/types`; the mapping table of the README names the LabVIEW form of every type (cluster, enum, array, numeric, string).
- **Evidence.** ecosystem-ops main `525b725` (17 December 2026, 08:11:07+01:00): 44 named types (12 enums, 4 string types, 28 record forms) and the mapping table of `tools/ecosystem-ui/README.md` (one `.ctl` per type, named by the TypeScript type).
- **Status.** `Draft` (the lanes review the fields).
- **Source.** The operator's message of 08:06:18+01:00 on 17 December 2026.

### UI-REQ-004: Portability rules
- **Requirement.** Every type shall be one of: `string`, `boolean`, `number` (documented per field as a 64-bit real or a 32-bit integer), an enum (a union of string literals), a record of named required fields, or an array of one element type. No optional field, no `null`, `any` or `unknown`, no union other than an enum, no map with variable keys (an array of key-value records instead), no function in a data type, and no generic beyond the concrete forms listed in `index.ts`.
- **Rationale.** Each rule is a LabVIEW limit (a cluster has fixed fields; an enum is a fixed list; a map is not a wire type).
- **Acceptance.** The rules hold in the type files by review; `tsconfig.json` forbids implicit `any` and unchecked index access.
- **Evidence.** `tools/ecosystem-ui/tsconfig.json` (strict, no unchecked index access) and the review of 17 December 2026: no optional field, no `null`, `any` or `unknown`, no union other than the 12 enums, no map, no function, no generic beyond `ReadFact` and `ReadChange`.
- **Status.** `Met` (phase 1); held by review on every change of a type file.
- **Source.** The lead's design pass of 08:06:18+01:00 on 17 December 2026.

### UI-REQ-005: Two forms of absence
- **Requirement.** A value that was to be read and was not shall be a `Read` record (`read` false, the value's default and the reason, for example "not measured: on battery"); a rule that does not apply shall be an enum member `none` (a limit of kind `none`). The two forms shall not be mixed.
- **Rationale.** "Not measured" and "not applicable" are different states for the operator (one is a fault to explain, the other is a property of the component).
- **Acceptance.** No type has an optional field; every possibly unread value is a `Read` record.
- **Evidence.** `tools/ecosystem-ui/types/value.ts` (`Read`, `Limit`); the reference example shows both forms (a `Limit` of kind `none`, a `Line` of kind `plain` whose `fact` is a `Read` with `read` false and the default value).
- **Status.** `Met` (phase 1).
- **Source.** The lead's design pass of 08:06:18+01:00 on 17 December 2026.

### UI-REQ-006: The frame grammar maps to the set one to one
- **Requirement.** Every line of the frame shall map to one type: a fact line (`group | name (description): key value unit; ...; state`) to a `Fact` with its `Entry` records, the health row to `Health`, a change line to `Change`, a line without fact form to a `Line` of kind `plain` (kept and counted), and the four header lines to `FrameBody`; today's frame (42 lines, block of 38 rows) shall be an instance of the set.
- **Rationale.** The existing frame and grammar stay; the types describe them, so nothing is re-read or re-formatted.
- **Acceptance.** The reference example holds one fact of each form of the live frame of 17 December 2026; (phase 1b) the parser maps the live frame into a `Reading` and the tests of `tools/ecosystem-dx-gui/tests` keep passing.
- **Evidence.** `tools/ecosystem-ui/examples/reference-reading.ts` (ecosystem-ops main `525b725`): the banner, the health row, a fact line, the caption line of kind `plain` and a stale reading (`stale` true, rows kept); the eight row groups of the live frame are listed in the README. Phase 1b met 17 December 2026, 08:22:06+01:00 (main `88e072c`): `src/parse.ts` maps the live frame of the fixture into a `Reading` (case i of `npm test`: 8192 bytes, 38 lines, 36 facts, 0 malformed lines, 36 of 36 groups, exit 0); the gateway's six regression cases keep passing (`dotnet run --project tools/ecosystem-dx-gui/tests`: 6 of 6, exit 0, run before 08:22+01:00).
- **Status.** `Met` (phase 1b; the banner decision stays the gateway's and is not ported).
- **Source.** The lead's design pass of 08:06:18+01:00 on 17 December 2026.

### UI-REQ-007: Phase 2, LabVIEW type definitions ported from the TypeScript types
- **Requirement.** After the design is agreed, every record and enum of the set shall be ported to a LabVIEW type definition (`.ctl`), one file per type, named by the TypeScript type (`Fact.ctl`, `Quantity.ctl`, ...); a `Read` form becomes one cluster per concrete type; the LabVIEW panel reads the same frame through the same types.
- **Rationale.** The operator's encouragement of a `.ctl` file (received between 07:38:20+01:00 and 07:42:46+01:00 on 17 December 2026) and the word of 08:06:18+01:00: the datatypes come first, as a set.
- **Acceptance.** Every type of the mapping table has a `.ctl` file of its name; the panel's indicators are bound to those type definitions.
- **Route decision (17 December 2026, 09:38:18+01:00; the clock of the laptop that keeps this record read 2026-12-17 09:39:54+01:00 when the decision was written).** The operator chose route (c): the `.ctl` set is parked until a session or a person can create custom control files (measured 09:26 to 09:36+01:00: the lead's session cannot see LabVIEW; LabVIEW's ActiveX interface creates no control; the Nigel agent of LabVIEW, enabled by the operator at 09:33+01:00, answered twice that it cannot create or save `.ctl` files and creates and edits VIs). The types reach LabVIEW as type VIs built by the Nigel agent: one VI per type of the mapping table, named by the type (`Fact.vi`, `Quantity.vi`, ...), whose front panel holds one control named by the type (a cluster with its fields in the order of the TypeScript type, an enum with the literals as its items in order, or a string); a `.ctl` is made from a type VI's control in the Control Editor when that route opens (one file per type, the same names). The acceptance of this step: every type of the mapping table has a type VI of its name, and a report written by LabVIEW names each control with its label and its data type, equal field by field to the TypeScript type (checked by a script).
- **Evidence.** Not started for the `.ctl` files (route parked). Supersedes open point 6 of `Status-panel-requirements` (one `.ctl` for the caption of the panel): the type definitions come as the set ported from the TypeScript types, not one at a time.
- **Status.** `Specified`. The type VIs: in progress since 09:38:18+01:00 (the Nigel agent builds; the lead checks the report). The `.ctl` files: parked.
- **Source.** The operator's messages of 17 December 2026.

### UI-REQ-008: Verification by one command
- **Requirement.** The type set shall be checked by one command (`npm run typecheck`, `tsc --noEmit` with `strict`) and the reference example shall compile with it; the command shall need nothing beyond the SDK (Node.js, npm) and the one development dependency `typescript`.
- **Rationale.** A type set that cannot be checked by a command is a document.
- **Acceptance.** The command exits 0 on the committed code.
- **Evidence.** Measured 17 December 2026 (run before 08:11:00+01:00, committed 08:11:07+01:00): `npm run typecheck` exits 0 (TypeScript 5.9.3, 9 type files and the example); a wrong state literal (`'X'`) is rejected with `TS2322`, exit 2, and the command exits 0 again once the test line is removed. Phase 1b (main `88e072c`): `npm test` (`node --test "test/*.test.ts"`) exits 0, 10 of 10 cases; with the name cut of `splitFact` reverted (the fault fixed in the gateway by 6aac416) 5 cases fail (exit 1); restored, exit 0.
- **Status.** `Met`.
- **Source.** The lead's design pass of 08:06:18+01:00 on 17 December 2026.

## Trace to the system requirements (written 2026-12-17 08:41:57+01:00)

The system requirements are the rows `SYS-REQ-001` to `SYS-REQ-078` of the system requirements specification of the installer kit (`docs/installer-spec/syrs.md` in `svelderrainruiz/ecosystem`, main `9357eb3`), the parent of every software requirement by the operator's direction of 08:36:26+01:00 on 17 December 2026 ("software requirements needs to be linked to system requirements"). Of the 8 requirements of this page, 1 have a parent on main, 5 have none (a proposed row follows each, for the operator's decision; the lead writes no row there) and 2 are rules of the work. The index of the requirements carries the same link in its column "System requirement".

| Requirement | System requirement | Verified by |
|---|---|---|
| `UI-REQ-001` | SYS-REQ-054, SYS-REQ-055 | the parser tests (11 cases) and the gateway frame tests |
| `UI-REQ-002` | rule of the work (not a system behaviour): no system parent by nature | - |
| `UI-REQ-003` | no parent on main; proposed row P1 | `npm run typecheck` |
| `UI-REQ-004` | no parent on main; proposed row P1 | `npm run typecheck` |
| `UI-REQ-005` | no parent on main; proposed row P2 | the parser cases on the two forms of absence |
| `UI-REQ-006` | no parent on main; proposed row P1 | `npm test` (11 of 11) |
| `UI-REQ-007` | rule of the work (not a system behaviour): no system parent by nature | - |
| `UI-REQ-008` | no parent on main; proposed row P3 | `npm run typecheck` (exit 0) |

### Proposed system requirements rows (for the operator; none is written by the lead)

1. **Proposed row P1.** The ecosystem shall give the status of its members and hosts as one reading in a fixed form, read by every view of the status; the data of that reading shall be defined once, as one coherent set of datatypes that the language of every view can carry.
2. **Proposed row P2.** A value of the status that is not measured, or for which no record exists, shall say which of the two it is; a value that is measured shall carry its unit.
3. **Proposed row P3.** Each software deliverable of the ecosystem shall be verifiable by one command.
4. **Proposed row P4.** The status view shall be readable without colour alone and from three metres, each fact at a fixed position.
5. **Proposed row P5.** The status of a host of the ecosystem shall state its hardware as measurements, one component per line, and for each of its backup disks its presence, health, free space and the age of its last backup.
6. **Proposed row P6.** The status view shall start at the sign-in of the operator's laptop and run unattended, without a user.

## Decisions on the open points (written 2026-12-17 08:58:26+01:00)

The lead decides each open point with its reason and its evidence; each decision names the requirement it serves (this page for UI-REQ-001 to 008; the status panel requirements page for PAN-REQ-006 and PAN-REQ-009). A later change of a decision is a new commit on this page with its reason.

| Open point | Requirement | Decision | Reason and evidence |
| --- | --- | --- | --- |
| 1. Group names | UI-REQ-003, UI-REQ-006 | `string`, as drafted; the README lists the known groups. | A group is named by the facts script, which another lane changes: a new group must not be a change of the type in two languages (TypeScript and the `.ctl` set). Measured on the frame of 08:09:33+01:00 of 17 December 2026: 8 group names (`workstation`, `developer`, `ecosystem`, `records`, `orders`, `machine`, `models`, `docs`) over 38 rows. A misspelt group name in the script shows as a group of that spelling on the page: a fault of the script to correct, not a type fault. |
| 2. Time stamp in LabVIEW | UI-REQ-004, UI-REQ-007 | A string in the fixed format `HH:MM:SS+HH:MM` (a date in front when the day matters), as drafted; never a LabVIEW timestamp in the type. | The zone is part of the value under the time rule; a LabVIEW timestamp has no zone (the machine's settings decide how it is shown), so the rule would be lost or need a second field. The frame carries text only, and the parser's `time.ts` validates the form (`normalizeStamp`). A panel that wants a LabVIEW timestamp converts the string for display only; the type does not change. |
| 3. Fields of the ecosystem objects | UI-REQ-001, UI-REQ-003 | The fields stand as drafted, checked against the live records on 17 December 2026. | `Record` (number, title, state, head, updated): GitHub's record of pull request 208 of ecosystem-ops carries exactly these (closed, head `1b85d3d`, updated 2026-12-17T07:33:37Z in machine form); an issue has no head (empty string). `Lane` and `Handoff`: the live handoff (issue 106, comment 7666998219) carries the issue number, the comment identifier, and the lane's line with its session identifier, its model, its state and the time it was written; the build number is the lead's count of its rewrites (not a GitHub field), kept as an I32. `Order`: the operator's words are recorded in the handoff with who gave the order, to whom, about what and when; the authority and the state are the lane's words. `Repository` and `Ref`: owner and name; the kinds branch, commit, pull request, issue and comment are the kinds the handoff names. |
| 4. Units of the layout | UI-REQ-003, PAN-REQ-006 | Pixels at the reference scaling of 150 %, as drafted. | Every measurement of the panel is in pixels at that scaling (screen 2560 x 1440 pixels; the 38 rows of the panel from pixel row 462 to 1313), and the panel's tools (`capture-panel.ps1`, `measure-panel.py`) count pixels. A logical unit has no measurement behind it and would add a conversion in two languages. |
| 5. The page | UI-REQ-002, PAN-REQ-009 | Built in TypeScript from the parser (`Reading`), reading the gateway's frame over loopback; the lead builds it as item 5 of the plan on the judge's verdict; no LabVIEW file is touched. | The parser is done (main `88e072c`, 11 of 11 cases), so the page has a stable input. PAN-REQ-009 (no page before the design is agreed) is met: the six decisions of this table are the agreed design, and this decision (point 5) records it. |
| 6. The parser's rules | UI-REQ-006, UI-REQ-008 | The six rules stand as written. | Each rule has a case in `npm test` (11 of 11 on main `c8200c5` and later); the operator's fix of open point 7 changed one rule with a failing case first (case k). Any further change follows the same route: a failing case first, then the rule and the README. |

## Open points (brought to the lanes)
1. Decided 2026-12-17 09:05:03+01:00: `string`, as drafted; the README lists the known groups. As brought to the lanes: group names: a `string` (a new group needs no change of a type) or an enum (a typo is caught, a new group is a change of the type). The draft uses `string` with the known groups listed in the README.
2. Decided 2026-12-17 09:05:03+01:00: a string in the fixed format `HH:MM:SS+HH:MM` (a date in front when the day matters), never a LabVIEW timestamp in the type. As brought to the lanes: the LabVIEW form of a time stamp: a string in the fixed format (the draft) or a LabVIEW timestamp; the time rule (`HH:MM:SS+HH:MM`, dates when the day matters) holds in both.
3. Decided 2026-12-17 09:05:03+01:00: the fields stand as drafted, checked against the live records on 17 December 2026. As brought to the lanes: the fields of the ecosystem objects (`Repository`, `Record`, `Lane`, `Order`, `Handoff`) are to be confirmed against the live records (issue 106, issue 219, the lanes' sessions) before phase 2.
4. Decided 2026-12-17 09:05:03+01:00: pixels at the reference scaling of 150 %, as drafted. As brought to the lanes: the units of the layout: pixels at the reference scaling of 150 % (the draft) or logical units of the LabVIEW panel.
5. Decided 2026-12-17 09:05:03+01:00: built in TypeScript from the parser, reading the gateway's frame over loopback (item 5 of the lead's plan); no LabVIEW file is touched. As brought to the lanes: the page that shows a `Reading`: open; no page is built before the design is agreed (PAN-REQ-009). The parser of the frame into a `Reading` (phase 1b) is done (17 December 2026, main `88e072c`).
6. Decided 2026-12-17 09:05:03+01:00: the six rules stand as written. As brought to the lanes: the parser's own rules (`tools/ecosystem-ui/README.md`, phase 1b), for the lanes' review: the key of an entry (the last alphabetic word that is not a unit, else the first lower-case word, else none); a number read as a word, never a digit inside a word (`Data1`); a stated limit as a ceiling; the state `N` of a value without a state word; the banner decision (the gateway's `Decide`) is not ported.
7. Resolved 17 December 2026 (a defect of the parser, fixed on the operator's word of 08:31:04+01:00, verbatim "fix open point 7 in ecosystem-ops (the state segment of a value is not an entry), with a test case, then republish in ecosystem-ui"): an entry is a value segment other than the state segment; the state segment gives the state of the fact only. Evidence: ecosystem-ops main `c8200c5` (08:32:07+01:00), `npm test` 11 of 11 with case k; with the fix reverted 4 cases fail (exit 1); republished in ecosystem-ops's public repository `ecosystem-ui`.
