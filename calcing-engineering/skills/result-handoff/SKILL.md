---
name: result-handoff
description: Pass the result of one calcing calculation on as the input of another calcing app (saas.calcing.de connector). Use when the user wants a follow-up calculation from a result they just got, for example "now check the key on this shaft" or "use this bearing result in the next step".
---

# Hand a calcing result on to the next app

The calcing connector has a result hand-off service. Find it in the `services` of the list tool
`calcing_list_apps`: its actions name the tools `calcing_handoff_check` and
`calcing_handoff_execute` and their `required_fields` (`from_app`, `to_app`). Both tools take their
fields directly in the `input` object, without a further `input` object inside. Use only the tools the
list names.

1. **Source.** The source is a complete calculation result envelope returned by `calcing_calculate`
   (or `calcing_handoff_execute`) in this conversation. Pass it as `from_result`, with `from_app` set
   to that app's `registry_key` and `to_app` to the target app's `registry_key`. A run stored with
   `calcing_save_run` can be the source instead, by its `run_id` as `from_run_id`. Do not edit or
   shorten the envelope, and do not build one by hand.
2. **Check first.** Call `calcing_handoff_check`. It prepares the transfer without calculating the
   target and reports the target's missing required fields. Show the user which values were
   transferred and which are missing.
3. **Missing values.** Ask the user for each missing value with its unit. Do not fill them yourself.
4. **Execute.** Only when nothing required is missing and the user agrees, call
   `calcing_handoff_execute`. It transfers and calculates, and returns the target's full envelope,
   which can be the next step's `from_result`.
   If the user's missing values cannot be passed in the hand-off call, run the target app through the
   `engineering-calculation` skill instead (`calcing_get_schema`, `calcing_check_input`,
   `calcing_calculate`), starting from the inputs the check prepared.
5. **Report** the target's result as the `engineering-calculation` skill describes: values with units,
   every warning and note, provenance, no conformity claims beyond what the result says.

If a hand-off call fails, report the `error` code and message and stop. Never substitute an estimated
value for a failed transfer or calculation; the error codes and what to tell the user are in section 5
of the `engineering-calculation` skill. `calcing_handoff_execute` calculates the target app and counts
like a calculation; `calcing_handoff_check` only reads.
