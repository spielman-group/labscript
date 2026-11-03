# Known issues

- `outputs.py`, `Output.add_instruction`: a new ramp containing an existing ramp can pass the endpoint-only overlap check, making overlap acceptance depend on insertion order (source review; not executed).
- `labscript.py`, `_vcs_cache`/`save_labscripts`: cached provenance is keyed only by source path, so compiler save_git/save_hg option changes and HEAD changes without source edits can archive stale or missing VCS records (source review).

- `outputs.py`, `Output.expand_timeseries`: ramp values are evaluated at sample times that are differences of absolute float times, so compiled values carry float noise in their last bit, in either direction; counting each sample's time within the ramp in whole clock ticks would make them exact.
- `outputs.py`, `Trigger.trigger`: a trigger clocked by a secondary pseudoclock whose rise and fall land on one tick is not refused, since a secondary's times are rounded to ticks only in `offset_instructions_from_trigger`, which warns and keeps the fall, losing the trigger.
- `outputs.py`, `Output.add_instruction`: on a secondary pseudoclock, a ramp replaced by an instruction on its own tick but at a different time still refuses a later ramp inside its interval, since a secondary's ticks are known only after its trigger offsets.
- `labscript.py`, `generate_code`: a compile outside runmanager that fails partway leaves a partial run file, which cannot be recompiled until it is deleted. The fix, deferred, is a refactor that reuses the temp-file and `os.replace` machinery runmanager already has (`save_document` in `runmanager/globals_file.py`), not new code.
- `outputs.py`, `Output._add_ramp`: a ramp that ends exactly on a period boundary, `repeat_pulse_sequence` and `pulse_sequence_ramp` included, can hold the wrong final value, since its span is `(start + duration) - start` in floats and can land a hair before the boundary; CompilerCleanup's integer ticks fix it.
