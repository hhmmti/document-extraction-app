# A Virtual Engineer tool over the confirmed design records

For the Virtual Engineer team. This defines one read-only tool, `get_confirmed_design`, which gives the Virtual Engineer (the VE) the design values an engineer confirmed for a well, with where each came from. It is written in the VE's own conventions, against `esp-optimization-v1-monorepo` at `dev` `a9c7c60` (26 November 2026), and against the extraction code in this folder. Paths under `python-packages/esp_resources_v2/esp_resources_v2/` are shortened to `esp_resources_v2/`.

## 1. In short

- Data science keeps, for each well, the values an engineer confirmed from the well's ESP design document: the pump string, the setting depths, the motor's figures, and fluid and reservoir properties. The VE can't reach them today.
- `get_confirmed_design` reads them for one well, in the system it runs in, for the chat's organisation. It returns them with their provenance, beside the well's own settings, and chooses between neither.
- The first build reads confirmed values only. Values the extraction proposed and no engineer reviewed are defined here (§ 4, § 10) for a later build, as a separate tool.
- Beside the tool, the build adds an environment setting for the VE's Lambda (§ 7) and one line in its system prompt (§ 6).
- Outside this spec: building the tool, which is the VE team's; changing the VE's existing tools, such as the pump-curve tools, to read these records; the tapered-string calculation; moving the curve tools to another pump catalogue; and any write.

## 2. The loop: from a design upload to a confirmed record

1. **A design document reaches extraction** in one of two ways: uploaded on the well in the product, which passes it to data science, or uploaded in data science's extraction app. Each upload carries its organisation, its well and its environment: `dev` for Test wells, the product's dev system, and `prd` for Live wells, production.
2. **The extraction reads the document** and proposes values for the well's settings. Each starts as "to check" or, for a few, already "settled"; the pump string can start "blocks publish". A scanned document is transcribed first.
3. **An engineer at Roam reviews the run** in the extraction app. Each value is settled as found, corrected, or not printed in the document, and the pump string is settled. Then the engineer confirms.
4. **The writer stores the confirmation,** create-only, never overwritten or deleted: a row for the well, and a version in the document's design record.
5. **On Test wells,** the writer also writes the row's values into the well's settings in the product's dev system, merged with what the well already holds and marked "From design document". Production waits for its own decision.
6. **A well's current entry** is its latest confirmation in an environment. A newer confirmation becomes current, and the older ones stay.

`RUNBOOK.md`, beside this file, covers the loop in full: the intakes, the review, the writer's checks and reruns.

## 3. Where the records live, and their shape

| What | Where |
|---|---|
| Account | data science, `640168431387`, `us-east-1` |
| Rows | `s3://roam-ds-assets/esp-design-extraction/well-entries/environment=<dev\|prd>/<confirmation_id>.json`, one JSON object each |
| Design records | `s3://roam-ds-assets/esp-design-extraction/design-records/<document_sha256>/`: the document once, as `document.pdf`, and one version per confirmation, as `versions/<confirmation_id>.json` |
| Athena | the database `esp_design_extraction`: the table `well_entries`, over the rows and partitioned by `environment`, and the view `well_entries_current`, each well's current row per environment and organisation |
| From the products accounts | the Athena data catalog `roam_ds_products`, which the core stack declares in each products account, pointing at data science's Glue catalog: `roam_ds_products.esp_design_extraction.well_entries_current` |

**Both environments sit in one table,** told apart by `environment`. The table also holds data science's own test rows, under an organisation the product doesn't have; filtering on the chat's organisation leaves them out.

### The row

| Field | What it holds |
|---|---|
| `organization_id`, `well_id` | the well, exactly as the product holds them |
| `pump_parameters`, `wellbore_parameters` | the confirmed values, in the product's keys and envelope (below) |
| `run_id` | the extraction run the values came from |
| `document_sha256` | the document's SHA-256, which names its design record |
| `design_date` | the date printed on the document, or null |
| `entry_method` | `extracted` from the document's text, `transcription` of a scan, or `manual`, typed by the engineer |
| `confirmation_id`, `confirmed_at`, `confirmed_by` | the confirmation: its id, its time in UTC (written without a zone), and the confirmer as recorded: in the hosted app, the engineer's sign-in address |
| `environment` | `dev` or `prd` |

Each value is in the product's envelope, `{value, unit, source, as_of?, note?}`, with `source` `design_document`, or `ops_entered` for a value corrected from outside the document. `pump_parameters.design_document_ref` holds the S3 address of the confirmation's version: a pointer, not a value to show.

The keys the extraction writes are the product's own:

| Map | Keys |
|---|---|
| `pump_parameters` | `pump_sections`, `setting_depth_tvd_ft`, `setting_depth_md_ft`, `motor_type`, `motor_nameplate_hp`, `motor_power_factor_fraction`, `motor_efficiency_fraction`, `design_document_ref` |
| `wellbore_parameters` | `fluid_specific_gravity`, `oil_sg`, `water_sg`, `gas_sg`, `bubble_point_psia`, `vapor_pressure_psia`, `reservoir_pressure_psia`, `bottomhole_temperature_f`, `solution_gor_scfstb`, `perforation_top_depth_ft` |

`pump_sections` is a list of sections, each with `section_order`, `pump_model`, `stages` and `section_role`. A row leaves out any key whose value was settled as empty, and leaves out the pump string when it can't be written (§ 4).

### The version

One per confirmation. The tool reads these parts of it:

| Part | What it holds |
|---|---|
| `labels.source_name` | the document's file name, as uploaded |
| `values[]` | one entry per key: `key`, `map`, `proposed` and `final` (envelopes, or null), `starting_status`, `status`, `reasons`, `printed` (the text as printed), `page`, and `history`, a list of `{status, by, at, reason}` |
| `pump_string.final_sections` | the string as the engineer settled it, written or not |
| `pump_string.checks_on_final_sections` | the checks on that string, each `{check, result, why}`. A failed `models` or `complete` check is why a string wasn't written |
| `pump_string.proposed.sections[]` | each section's `pump_model_as_printed`, its model name as printed, kept even when the model didn't resolve, and its `match`, which tells a model with no catalogue match from one with more than one. For a string the engineer edited, the names marked as not in the catalogue are kept only in the reason of the string's last `edited` history step |
| `row` | a copy of the row |

The version holds more, the run's other outputs and the upload's labels among them; the tool needs none of it.

## 4. The four kinds of value

| Kind | Where it lives | First build |
|---|---|---|
| **1. Confirmed and current** | the well's current row, from `well_entries_current` | returned |
| **2. Confirmed, kept only in the design record** | in the version: a pump string the engineer settled but that couldn't be written, because a section's model isn't in the catalogue or matches more than one entry, or a section has no model or no stage count; and the values settled as empty. Also the well's earlier confirmations: its other rows, each with its version | returned |
| **3. Unconfirmed** | a run's proposal, `runs/<run_id>/well_entry.json`, which no engineer has reviewed | defined here, for a later build (§ 10) |
| **4. The product's own** | the well's settings in the product, `pump_parameters` and `wellbore_parameters` on the well item: typed in Wells Management, or written back from a confirmation | read beside kinds 1 and 2, never merged with them |

### The rules that keep them apart

- **Separate tools.** `get_confirmed_design` returns kinds 1 and 2, with kind 4 beside them. Kind 3 gets a tool of its own in the later build. No tool returns kind 3 beside kind 1 or 2.
- **Every value carries its provenance.** It is returned once per confirmation, and each value belongs to its confirmation (§ 5).
- **How each value was settled** is part of its provenance: checked by the engineer as found, corrected by the engineer, or settled by the extraction without a check. A confirmed record can hold values no engineer looked at.
- **Where sources disagree,** the tool returns each, with its provenance, and picks none.
- **A run counts as pending** only if it is newer than the well's latest confirmation (the later build).
- **An unconfirmed value carries a fixed line** that reaches the user word for word: "Extracted from the design document; not reviewed by an engineer." (the later build, § 10).
- **One environment, and the chat's organisation.** In the product's dev system the tool reads `dev` records only, and in production `prd` records only. It reads only the chat's organisation, which the VE binds.

## 5. The tool

### Declaration

- **A `ScopedReadTool`** in `esp_resources_v2/llm/ve_tools/`, built like `curve_position`: `read=` a function over a lazily built source, with the description and the input schema as literals in the declaration.
- **Name:** `get_confirmed_design`.
- **Exposure:** `CUSTOMER_FACING`, and listed in `CHAT_TURN_TOOLS`. Customers already see these values on the well's settings page.
- **Input schema:**
  - `well_id`, required: the well's id exactly as `list_wells` reports it, as in `curve_position`;
  - `confirmation_id`, optional: one earlier confirmation, to read its values instead of the current one's.
- **The organisation** is bound by the VE and never in the schema; a call that supplies it is refused, as for every tool. A bound well follows the VE's existing rule.

### Description

A draft of the literal, for the VE team to adjust to the VE's voice:

> Reads one well's confirmed ESP design, as Roam engineering confirmed it from the well's design document: the pump string, setting depths, motor figures, and fluid and reservoir properties. It also returns what the design holds that isn't on the well's settings, the well's earlier confirmations, and the well's own setting beside each value. Use it when the user asks what the design says, which pump is in the well, how deep it is set, or whether the well's settings match its design. The organisation is automatic.
>
> A result of `no_confirmed_design` is a normal answer: say the well has no confirmed design in this system, and go on.
>
> Say where the values come from once per design, in one sentence: the document and its date, "confirmed by Roam engineering" and the date of the confirmation. Say the values are validated in that sentence, not on each figure. Use these phrases, and no status labels: "from the well's confirmed design"; "in the confirmed design but not on the well's settings"; "in the confirmed design, not checked by the engineer"; "entered by Roam engineering, not from the design document"; "on the well's settings". Whenever a value not checked by the engineer is in your answer, say so; likewise for a value whose `source` is `ops_entered`. Where the well's settings differ from the confirmed design, give both, each with its source, and don't choose between them. Answer what was asked, not the whole record. Never show ids, hashes, run ids, environment names, addresses, or the codes in notes and reasons. Give the printed text and the page only when the user asks where a value came from.

### What it returns

A dict, which the VE passes to the model as a JSON block:

| Field | What it holds |
|---|---|
| `status` | `confirmed`, or `no_confirmed_design` |
| `environment`, `well_id` | as read |
| `confirmation` | `confirmation_id`, `confirmed_at`, `confirmed_by` (as recorded, and never shown to users), `entry_method`, `run_id`, `document` (`name`, `sha256`, `design_date`), `record` (the version's address, from `design_document_ref`) and `trust`, `VALIDATED` |
| `values[]` | for each written key except `design_document_ref`: `key`, `map`, `value`, `unit`, `source`, `note` as stored, `settled`, `printed` and `page` where it was found, `well_setting` (the well's own `{value, unit, source}` for the same key, or null) and `differs` |
| `kept_in_design_record[]` | the pump string the engineer settled but that wasn't written: `key`, `sections` (each with `section_order`, `stages`, `section_role` and `model_as_printed`), `settled` and `reason`. The values settled as empty, except `design_document_ref`, grouped by reason: `keys`, `value` (null) and `reason` |
| `earlier_confirmations[]` | the well's other confirmations in this environment, from the table: `confirmation_id`, `confirmed_at`, `entry_method`, `design_date` and `document_sha256`. Their values come with `confirmation_id` |

**`settled`** is one of `engineer_found`, `engineer_corrected` or `extraction_unchecked`, read from the version. An entry that started `settled` and whose history holds no engineer's step (a step whose `by` isn't `extraction` and whose reason doesn't start `carried from `) is `extraction_unchecked`. Otherwise it is `engineer_corrected` where its `status` is `manually corrected`, and `engineer_found` where it is `settled`.

**Reasons are plain words,** not the version's codes:

| In the version | `reason` |
|---|---|
| a failed `models` check on the final sections, where the section's `match` in `pump_string.proposed.sections[]` is `none`, or an edited section is marked not in the catalogue | the pump model isn't in the catalogue |
| a failed `models` check on the final sections, where that `match` is `ambiguous` | the pump model matches more than one catalogue entry |
| a failed `models` check on the final sections, where an edited section has no model and no mark | a section has no pump model |
| a failed `complete` check on the final sections | a section has no stage count |
| an empty value with a `settled` step from a `not found` batch in its history | not printed in the document |
| any other empty value settled by the engineer | settled as empty by the engineer |
| `vapor_pressure_psia`, empty and settled by the extraction | not read from design documents |
| any other empty value settled by the extraction | not checked by the engineer |

**The trust label is the product's:** a `design_document` or `ops_entered` value is VALIDATED, as `trust_for_source` maps it, the same as the well's own copy of the value. The provenance, not the label, says what confirmation means.

### Nothing found, or a failure

- **No current row** for the well in this environment returns `{"status": "no_confirmed_design", ...}`: an ordinary result, not `DataUnavailable`, since a refusal would end the whole turn.
- **No environment set** (§ 7): the tool fails closed, with an error result. It never guesses, and never reads both environments.
- **A failed read,** from Athena or S3, returns the VE's usual error result.

### The read path

1. **The environment,** from the deployment (§ 7).
2. **Athena,** through `athenaguard.run_guarded_query` in the VE's workgroup, with the catalog named in the SQL, as `curve_position` reads the pump library:
   - the current row: `roam_ds_products.esp_design_extraction.well_entries_current`, where `environment`, `organization_id` and `well_id` equal the environment, the bound organisation and the well;
   - the earlier confirmations: `well_entries`, with the same filters, ordered by `confirmed_at`.
   - Ids are matched exactly, never folded or trimmed, and literals are quoted as the VE's other tools quote them.
3. **S3:** the version, at `design-records/<document_sha256>/versions/<confirmation_id>.json` from the row's own fields. It holds the row's copy, every value's history and the pump string, so one read covers a confirmation.
4. **The well's settings,** through the VE's existing well-item read, as `get_well_config` reads them.

### Access

- **Nothing new is needed.**
  - Data science's Glue catalog policy grants both products accounts' roots read on every database and table in its catalog.
  - The bucket policy of `roam-ds-assets` grants both roots `s3:*`.
  - The VE's Lambda runs as `esp-admin-v2`, which has `AdministratorAccess`.
- **What is tested:** on 26 November 2026, from the products dev account, Athena counts through `roam_ds_products` read `well_entries` and the view `well_entries_current`.
- **What isn't:** the S3 read of a version from a products account, and anything in production. Both rest on the same two policies, which name both accounts; the VE team's first read settles them.
- **Nothing in either repository sets or checks those two policies.** Narrowing either in the data science account would break this tool, as it would the VE's pump-library read, and nothing would signal it.

## 6. What the user reads

The result carries everything; the user reads a plain answer.
- **The values the question asks for,** not the whole record. The rest comes on a follow-up.
- **One sentence of attribution per design:** the document and its date, "confirmed by Roam engineering" and the date of the confirmation, with "validated" said once, there. For a design entered by hand, it says so.
- **Exceptions in words, when they bear on the question:** a well setting that differs from the confirmed value, both given and neither chosen; something in the design that isn't on the well, with its reason; and a value not checked by the engineer, or entered by Roam engineering from outside the document, whenever one is in the answer.
- **Never shown:** ids, hashes, run ids, environment names, the confirmer's address, codes, and status labels. Super admins see the whole result in the turn trace.
- **Tables carry values only,** as the system prompt already requires, with the attribution in the sentence above them.
- **The printed text and the page,** when the user asks where a value came from.

**One line in the system prompt.** Today the prompt tells the model never to say how data was obtained, which could suppress the attribution. A line on the pattern of its rule for attachments allows it:

> Attribute values from a well's confirmed design to that design, in words: the document and its date, and that Roam engineering confirmed it, and when. Say it once for all the values of one design.

## 7. Two changes beside the tool

- **The environment.** The VE's Lambda has no environment variables today, and nothing in the VE tells dev from production. The core stack sets one for the VE from the deploying workflow's environment name. The dev and production core workflows, `.github/workflows/v2-dev-deploy-core-resources.yaml` and `.github/workflows/v2-prd-deploy-core-resources.yaml`, already pass `AWS_ENV_NAME` as `dev` and `prd`, which the core CDK app uses today only for a tag. The tool reads `dev` or `prd` from that setting, and fails closed without it.
- **The system-prompt line,** in § 6.

What adding the tool touches, as for any read tool:
- `esp_resources_v2/llm/ve_tools/`: the tool's module, and in `__init__.py` its import, `VE_TOOLS` and `CHAT_TURN_TOOLS`;
- tests: `python-packages/esp_resources_v2/tests/test_ve_tools.py` checks the registry on its own, and `python-packages/esp_resources_v2/tests/test_ve_internal_fields.py` needs the tool in `SHAPERS` or a `NOT_SHAPED` set;
- docs, in `support-documentation/`: `VIRTUAL_ENGINEER_READ_TOOLS.md`, `VIRTUAL_ENGINEER_TOOL_SELECTION.md` and the README's index;
- evals, in `evals/cases/tenancy/`: a tenancy case, in which another organisation's well returns nothing.

## 8. Which VE calculation each field feeds

At `a9c7c60`, three of the extraction's keys feed a VE calculation, all of them `curve_position`, the well's position on its pump curve:

| Key | Fed into | Note |
|---|---|---|
| `pump_parameters.pump_sections` | `curve_position`, and the pump-curve figure of `draw_figure` | one section only: more than one is refused as tapered. The curve itself is found by `pump_parameters.pump_id`, which the product has retired and the extraction doesn't write, so a well whose only pump record is its string is refused |
| `pump_parameters.setting_depth_tvd_ft` | `curve_position`, and through it the pump-curve figure of `draw_figure` | the hydrostatic column, in feet |
| `wellbore_parameters.fluid_specific_gravity` | `curve_position`, and through it the pump-curve figure of `draw_figure` | the fluid gradient. Its `source` sets the trust of the result; without it, the tool falls back down a ladder ending at 0.85, labelled PROXY |

The other fifteen keys feed no VE calculation today; `get_well_config` passes them through as they are. No VE calculation reads `unit`: each value is taken in the unit its key's suffix names. Feeding the records into the existing tools is a later piece of work.

## 9. Worked example: `demo` / `SAMPLE_WELL_3`

A synthetic one-page design sheet, in the `demo` organisation.

**The record, on Test wells (`dev`).** One confirmation, `20261114T225550Z-7c594767`, of `synthetic-esp-design-sheet.pdf`, with the design date 11 November 2026 and the entry method `extracted`, confirmed on 14 November 2026 at 22:55 UTC. It holds:
- **written:** the setting depth, 5,000 ft true vertical and 5,000 ft measured, and the motor, 100 hp, each printed on page 1 and each checked by the engineer as found;
- **kept in the design record:** the pump string, one primary section of 20 stages, printed as `TEST400`, which isn't in the catalogue; twelve values the engineer marked as not printed; and `vapor_pressure_psia`, which the extraction doesn't read from design documents;
- **on the well's settings:** the same three values, marked "From design document";
- **earlier confirmations:** none.

**The call, in the product's dev system,** in a chat on `demo`: `get_confirmed_design` with `{"well_id": "SAMPLE_WELL_3"}`. It returns, shortened where marked:

```json
{
  "status": "confirmed",
  "environment": "dev",
  "well_id": "SAMPLE_WELL_3",
  "confirmation": {
    "confirmation_id": "20261114T225550Z-7c594767",
    "confirmed_at": "2026-11-14T22:55:50.094310",
    "confirmed_by": "<the engineer's sign-in address>",
    "entry_method": "extracted",
    "run_id": "20261111T163020Z-dc7e77f2",
    "document": {
      "name": "synthetic-esp-design-sheet.pdf",
      "sha256": "a2771c6fef6794930921e86ea6eba72f28bccae335f05d9aee5fed7ea4505a68",
      "design_date": "2026-11-11"
    },
    "record": "s3://roam-ds-assets/esp-design-extraction/design-records/a2771c6fef6794930921e86ea6eba72f28bccae335f05d9aee5fed7ea4505a68/versions/20261114T225550Z-7c594767.json",
    "trust": "VALIDATED"
  },
  "values": [
    {
      "key": "setting_depth_tvd_ft",
      "map": "pump_parameters",
      "value": 5000.0,
      "unit": "ft",
      "source": "design_document",
      "note": "pump setting, not intake; depth_reference_basis pump_setting",
      "settled": "engineer_found",
      "printed": "5,000 ft",
      "page": "p1",
      "well_setting": {"value": 5000.0, "unit": "ft", "source": "design_document"},
      "differs": false
    },
    {
      "key": "setting_depth_md_ft",
      "...": "as for the true vertical depth"
    },
    {
      "key": "motor_nameplate_hp",
      "map": "pump_parameters",
      "value": 100.0,
      "unit": "hp",
      "source": "design_document",
      "settled": "engineer_found",
      "printed": "100 hp",
      "page": "p1",
      "well_setting": {"value": 100.0, "unit": "hp", "source": "design_document"},
      "differs": false
    }
  ],
  "kept_in_design_record": [
    {
      "key": "pump_sections",
      "sections": [
        {"section_order": 1, "stages": 20, "section_role": "primary", "model_as_printed": "TEST400"}
      ],
      "settled": "engineer_found",
      "reason": "the pump model isn't in the catalogue"
    },
    {
      "keys": ["motor_type", "motor_power_factor_fraction", "motor_efficiency_fraction", "fluid_specific_gravity", "oil_sg", "water_sg", "gas_sg", "bubble_point_psia", "reservoir_pressure_psia", "bottomhole_temperature_f", "perforation_top_depth_ft", "solution_gor_scfstb"],
      "value": null,
      "reason": "not printed in the document"
    },
    {
      "keys": ["vapor_pressure_psia"],
      "value": null,
      "reason": "not read from design documents"
    }
  ],
  "earlier_confirmations": []
}
```

**What the user reads,** asked how deep the pump is set and what the motor is:

> The pump is set at 5,000 ft, true vertical and measured depth alike, with a 100 hp motor. Both come from the well's design sheet of 11 November 2026, confirmed by Roam engineering on 14 November, so they're validated. The design also lists a 20-stage pump, model TEST400, that isn't on the well's settings, because that model isn't in the catalogue.

**In production,** the same call reads `prd` records only. This well has no confirmation there, so it returns:

```json
{"status": "no_confirmed_design", "environment": "prd", "well_id": "SAMPLE_WELL_3"}
```

and the user reads that the well has no confirmed design in this system.

## 10. Later: unconfirmed values

A separate tool, in a later build, reads kind 3 for one well: the proposal of the well's latest run, and only if that run is newer than the well's latest confirmation. Every value it returns carries the fixed line "Extracted from the design document; not reviewed by an engineer.", which the VE's code appends to the answer, once and word for word, since nothing today makes the model repeat a line. Its read path is set when that build is planned; the confirmed tool needs none of it.

## 11. The code this is written against

- **The VE:** `esp-optimization-v1-monorepo` at `dev` `a9c7c60` (26 November 2026). `main`, at `7182a86`, was 76 commits behind it and 4 ahead. None of the 4 is in the VE's tools, and no file of the curve tools differs between the two.
- **The records:** the extraction code in this folder, `esp_design_extraction/`, and the stored records of the worked example.
