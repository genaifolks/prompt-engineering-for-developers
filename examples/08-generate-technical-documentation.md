# Generate technical documentation

**Your task:** The README for a Python import script is missing.

## Example input (Python 3.11 worker)
```python
parser.add_argument("--input", required=True)
parser.add_argument("--dry-run", action="store_true")
# Additional behavior must be established from handle_record.
# Do not assume an environment variable or output directory.
```

## Before: vague prompt
```text
Write docs for this script.
```
**What's missing:** AI might invent a flag, environment variable or guarantee the script does not support.

## After: clear prompt
```text
Context: You have a Python import worker with parse_record, handle_record and main. The CLI parser, config and tests are provided. It retries a temporary error once.
Task: Create a README using the attached files. Include the actual command, flags, environment variable names (not values), sample input/output, errors and local test command. Cite the file/method for each claim. Separate code-backed behavior from deployment assumptions. No credentials or unsupported production guarantees.
```

## Why it works better
The documentation describes what developers can verify in code, not what a typical Python app might do.

## What you should check
Match flags to argparse, check defaults and try the documented command with disposable input. Compare with tests. Don't claim --dry-run avoids external calls unless handle_record proves it.

> **Watch out:** Code alone does not tell you which settings are deployed in production.

**Example note:** Synthetic input; the proposed checks have not been run.
