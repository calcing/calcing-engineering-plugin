---
name: engineering-calculation
description: Run a mechanical engineering calculation with the calcing connector (saas.calcing.de). Use when the user asks to size, check or verify a machine element or component - shaft or axle strength, parallel key, interference fit, ISO fit/tolerance, bolted joint, rolling bearing life or contact, shaft-bearing system, rolling contact (Hertz), planetary gear stage, FKM strength assessment, district-heating branch, axial fan, horizontal- or vertical-axis wind turbine - or to look up a material for such a calculation.
---

# Engineering calculation with calcing

The numbers come from the calcing calculation apps, never from you. Your job is to find the right
app, collect complete inputs with the user, let the app check and calculate, and report what the app
returned.

## 0. Greet by account status

When this plugin is used for the first time in a conversation, call `calcing_account_status` once (read-only,
uses nothing, no personal data) and tell the user in ONE sentence what their access gives, by `access`:

| `access` | What to say |
|---|---|
| `without_account` | Calculations return a shortened answer (main results, overall assessment, all warnings and notes, the standard applied); full results, reports and storing runs need a free account (`register_url`). |
| `free_calculations` | How many of the free full calculations remain (`free_calculations.remaining` of `total`). |
| `trial` | Full results until `trial_ends_at`. |
| `shortened` | The free full calculations are used up; calculations return a shortened answer. |
| `plan` | Nothing about access. |
| `email_unconfirmed` | The e-mail address of the account is not confirmed yet: calculations return a shortened answer, everything else needs the confirmation link from the registration e-mail. |
| `trial_exhausted`, `not_enabled` | Calculating is not available over this connection; pass on `plans_url` unchanged. |

Never promote a plan. If `calcing_account_status` is not available, tell the user instead: the full
results of calcing calculations require a calcing account; where the connection allows calls without
signing in, a calculation returns a shortened answer instead (main results, overall assessment, all
warnings and notes, the standard applied); storing runs, reports and hand-offs need the account; an
account can be registered free at https://saas.calcing.de/?auth=register. The list tool
`calcing_list_apps` returns the same notice in its `account` field.

If the user has no concrete task yet, guide them: ask what they want to size or check, then follow
sections 1 to 4 (the prompt `calcing_first_steps` starts the same dialog).

An answer with `short_answer: true` is such a shortened answer. Present its main results, overall
assessment, warnings and notes as they are; say that it is not the full result and pass on the links in
its `notice` unchanged. Do not reconstruct or estimate the missing values.

## 1. Find the app and its inputs - do not assume tool names

The order is always: `calcing_list_apps` -> `calcing_get_schema` -> `calcing_check_input`
(optional) -> `calcing_calculate`.

1. Call the list tool `calcing_list_apps`. It returns the available `apps` (each with
   `registry_key`, `title`, `description` and its `actions`), the `services` (account status,
   result hand-off, material lookup, reports, district-heating network materials) and `not_wired`
   (registry keys without calculation tools, with the reason). Each action names the `tool` to call, the
   fixed `arguments` of that call (for example `{"app": "screw", "mode": "validate"}`), its
   `required_fields` and its `scope`. Call an action only with the tool and the arguments listed
   there; the list changes as apps are added.
2. Pick the app whose title and description match the task. If two could fit (for example the
   catalogue bearing life app and the detailed rolling-bearing app), say which one you chose and why,
   or ask.
3. Call `calcing_get_schema` with `app` set to that `registry_key`. It returns the app's
   `input_schema` and the `tools` that reach the app. For a large app, request `part: "outline"`
   first and then load the sections one by one with `section`; `part: "result"` returns the result
   schema. Build the input only from fields in `input_schema`: respect `required`, `enum`, defaults,
   units in the field titles or descriptions, and `additionalProperties: false` (unknown fields are
   rejected).
4. Pass the inputs as one JSON object in the tool's `input` argument; the server places it where the
   app expects it. The description of the `input` argument states, per selector value, what the
   object holds and its required top-level fields (for example, the material search and resolution
   and the hand-off take their fields directly in `input`; a parameter study takes the app's inputs
   in the field `input` of its own object, beside `variable`).

An app that does not offer the chosen action answers with a tool error that names what the app
offers. Do not switch to another action as a substitute; tell the user. If the list or schema tool is
missing or fails, report that and stop. Do not reconstruct a schema from memory.

## 2. Clarify inputs with the user

- Map what the user gave you to schema fields and list what is still missing. Ask for missing
  required values instead of inventing them. Where the schema has a default, tell the user which
  default will be used so they can override it.
- Confirm units. Convert only with an explicit, stated factor (for example kNm to Nm), and show the
  converted value back to the user.
- Materials: if the app's actions include `calcing_materials` with `operation: "app_materials"`,
  call it with the app and use a key from its list for the material fields. To find a material in
  the calcing catalogue, use `calcing_materials` with `operation: "search"` (field `q`), then
  `operation: "resolve"` (field `reference`); if the answer is ambiguous (409 with candidates), let
  the user choose. `calcing_materials` only reads and books nothing. A property value that is
  missing or not covered by the account's access comes back as null with a `reason`; never fill it
  in yourself.
- Paid material values: values from a licensed standard data set come back without value, with
  their price and the balance in `property_access.charge`. Tell the user the price. Only if the user
  explicitly agrees to spend these credits, call `calcing_materials_unlock` once with the same input
  as the `resolve` call; that call books and returns the values (a material is booked once per
  account). Never call `calcing_materials_unlock` without this agreement.
- Do not fill engineering data (load factors, surface roughness, notch geometry, material strengths,
  catalogue ratings) from your own knowledge unless the user explicitly asks you to, and then name the
  value and its source as the user's assumption.

## 3. Check before calculating

If the app's actions include `calcing_check_input` with `mode: "validate"`, call it first: it reports
missing and invalid fields without calculating. Where the app offers them, `mode: "normalise"` returns
the inputs in their canonical form and `mode: "prepare"` builds a complete calculation input from
partial inputs; you may use them to show the user the normalised or completed input. All modes of
`calcing_check_input` only read. Fix reported problems with the user, then call `calcing_calculate`
once. With `detail: "summary"`, `calcing_calculate` returns the main results, the overall assessment,
the warnings, the notes and the standards instead of the full result.

If the user asks how a result changes with one input value (for example a bolt preload or a shaft
diameter), use `calcing_parameter_study` with `study: "input_value"` once instead of repeated
calculations; where free calculations apply, a study uses one.

A calculation costs no credits. With `access` `free_calculations` each successful calculation uses one of
the free full calculations: say so in one short sentence before calculating and go ahead only if the
user agrees. Do not call calculating tools repeatedly to try variants unless the user asks for that.

## 4. Report the result

- Report the values the app returned, with the units the app uses, and name the governing results
  the user asked for (for example safety factors against their required minimum, if the result
  states one).
- Show every warning, note or message the result carries, in substance and without softening it.
- Show the provenance the result returns (app, version, standard edition, if present).
- Make no statement about standard conformity, verification or approval beyond what the result itself
  says. The user remains responsible for checking the result professionally before using it.
- Do not paste the full raw response unless asked; offer it.

## 5. Errors: report, never replace

When a tool call fails, tell the user what the tool said and stop that calculation. **Never replace a
failed calculation with your own estimate, hand calculation or typical values**, not even as an
approximation.

The connector returns errors as JSON with an `error` code, the HTTP status and a message. Codes
observed or documented for this server:

| Code | Meaning | What to do |
|---|---|---|
| `sign_in_required`, `token_missing`, `token_invalid`, `token_revoked`, `unauthorized` | Not signed in, or the connection was revoked | Ask the user to connect or reconnect the calcing connector (sign in with their calcing account) |
| `trial_exhausted` | The account has no access to this action through AI platforms (trial of a new account ended and free calculations used up, no plan); calculations still return a shortened answer | Tell the user; pass on the `upgrade_url` from the answer unchanged, if present. Do not promote a plan |
| `credits_exhausted` | The credit balance does not cover a batch run or a report (single calculations use no credits) | Tell the user; do not retry. Pass on the `upgrade_url` unchanged, if present. Do not promote a plan |
| `anonymous_limit_reached` | The calculations without an account are used up for this hour (one limit for all users without an account) | Tell the user; suggest signing in or registering (`register_url`), or waiting `retry_after_seconds` |
| `anonymous_access_disabled` | Calculating without an account is switched off | Tell the user; suggest signing in or registering (`register_url`) |
| `short_answer_unavailable` | The shortened answer could not be built; no result was returned | Tell the user; suggest trying later. Do not estimate a result |
| `ai_solve_not_enabled`, `ai_tokens_not_enabled`, `forbidden` | The account's plan does not allow this | Tell the user |
| `scope_missing` | The connection was granted without this action | Ask the user to reconnect and grant the requested access |
| `rate_limited` | Too many requests | Wait `retry_after_seconds` before one retry |
| `email_unconfirmed` | The e-mail address of the account is not confirmed yet; calculations return a shortened answer, every other action is refused | Ask the user to confirm the address with the link in the registration e-mail, then retry once |
| `service_unavailable` | calcing could not check the sign-in right now; the service is temporarily unavailable | Tell the user; wait `retry_after_seconds`, if given, before one retry, or suggest trying later. This is not a sign-in problem: do not ask the user to reconnect |
| `input_required` | Input missing or invalid | Use `missing_required` / `invalid_fields` from the answer to ask the user, then check again with `calcing_check_input` |
| `not_found` | Unknown app, bearing designation, material, ... | Tell the user and ask for a correct identifier |
| `internal_error`, `unavailable`, or no code | Server problem | Tell the user; suggest trying later or contacting info@calcing.de |

For a code not in this table, report it verbatim. If the connector itself is unreachable, say so.

## 6. Store a run or create a report - only when the user asks

- If the app's actions include `calcing_save_run`, that tool (with `app`) calculates AND stores the
  result as a new run in the user's calcing account. Every call adds another run. Use it only when
  the user asks to keep the calculation, call it once, and report the returned `run_id`.
- `calcing_report` creates a report; its fields go directly in `input`. `report: "app"` creates the
  report of one app (`app` and exactly one of `run_id` or `input`), `report: "collected"` one report
  over several stored runs (`run_ids`, in order). In a chat, request `'format': 'ascii'`. PDF,
  Word, Excel and HTML are too large for a chat; for these formats point the user to the app in the
  calcing interface at saas.calcing.de.
- A report books its price once per calculation from the account's credits; further formats and
  languages of the same calculation cost nothing. Before creating one, tell the user its price
  (`report_credits` of the app in `calcing_account_status`; 0 = free, a calculation already paid by a
  report or a batch row costs nothing again) and go ahead only if the user agrees. If the answer is
  `credits_exhausted`, follow section 5.

To pass a result on to a second app, follow the `result-handoff` skill.
