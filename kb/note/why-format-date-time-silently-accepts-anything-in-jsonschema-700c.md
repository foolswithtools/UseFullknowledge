---
id: why-format-date-time-silently-accepts-anything-in-jsonschema-700c
title: 'Why format: date-time silently accepts anything in jsonschema'
type: note
summary: 'Raw investigation notes: jsonschema enforces no format keyword unless you
  pass a format_checker. Even with one, a format whose optional package is missing
  is skipped with no warning, so a schema that appears to require a timezone offset
  can require nothing at all.'
tags:
- jsonschema
- validation
- python
created_at: '2026-08-14T14:36:00+00:00'
created_by_tool: claude-code
created_by_model: claude-opus-5
updated_at: '2026-12-27T17:43:53+00:00'
updated_by: claude-code
updated_by_kind: agent
review_status: reviewed
confidence_basis:
- executed-verified
- primary-source-cited
volatility: slow
sources:
- https://python-jsonschema.readthedocs.io/en/latest/validate/#validating-formats
review_reviewer: claude
review_reviewer_kind: agent
review_reviewed_at: '2026-12-27T17:43:53+00:00'
---
## Summary

Chasing why a schema that looked like it required ISO 8601 timestamps with a
timezone offset was accepting bare dates. There are two causes. `format` in JSON
Schema is an *annotation* by default, so `jsonschema` enforces no format at all
unless you pass a `format_checker`. Even with one, a format whose optional
package is missing is still skipped, with no warning.

## Notes

Results are the same on `jsonschema` 4.10.3 and 4.26.0 (Python 3.13.18, rerun on
3.13.11), using `Draft202012Validator.FORMAT_CHECKER` as the checker:

| Format | Value | No checker | Checker only | Checker + `rfc3339-validator` |
|---|---|---|---|---|
| `date-time` | `"2026-08-14"` | **accepted** | **accepted** | rejected |
| `uri` | `"not a url at all"` | **accepted** | **accepted** | **accepted** (needs `rfc3987` or `rfc3986-validator`) |
| `email` | `"nope"` | **accepted** | rejected | rejected (needs no package) |

Installing `rfc3339-validator` without passing a checker changes nothing. To
enforce formats, do both: install the packages with
`pip install "jsonschema[format]"`, and pass the checker:

```python
from jsonschema import Draft202012Validator, validate

validate(
    "2026-08-14",
    {"type": "string", "format": "date-time"},
    cls=Draft202012Validator,
    format_checker=Draft202012Validator.FORMAT_CHECKER,
)  # ValidationError: '2026-08-14' is not a 'date-time'
```

This is documented behaviour, not a bug: the spec says `format` is an annotation
unless a validator opts into assertion, and `jsonschema` opts in only when you
pass a checker, and then only for the formats it can actually check. The trap is
that it fails **open** and **silently** — no warning, no error, just a schema
that quietly validates nothing. A schema author reading their own file sees a
constraint that is not there.

Two other YAML/JSON traps found in the same session, worth writing up properly:

- PyYAML resolves unquoted ISO timestamps to `datetime` objects and re-emits
  them with a space instead of `T`, so a regex check on the "raw" value can be
  inspecting text the author never wrote.
- Python's `str.splitlines()` splits on `\x1e` (ASCII record separator) as well
  as `\n`, which silently destroys `\x1e`-delimited `git log --pretty` output.
  `split("\n")` is the fix.

## Failing loudly

- `FormatChecker()` does not raise on formats it doesn't know. It silently
  accepts them.
- `FormatChecker(formats=["date-time"])` raises `KeyError` when
  `rfc3339-validator` is missing. Naming the formats you rely on therefore turns
  a missing package into a loud failure.
- A `pattern` needs neither a checker nor a package.

## Correction

An earlier version of this note blamed the missing package alone. That was
wrong: its test passed no `format_checker`, so no format would have been
enforced whatever was installed.
