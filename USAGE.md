# Using kupub

This usage guide shows how to run kupub on INI and config files, from a one-off quote scan check to a step in a CI job.

```sh
python -m kupub sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N settings |
| `--apply` | write fixes to a new file |
