# Header Scout

[Download ZIP](https://github.com/zinxblaze/Header-Scout/archive/refs/heads/main.zip)

See where a web address redirects and which response headers your site sends. Run from the project folder with Python 3.10+.

```sh
python -m header_scout https://example.com
```

## Reading a report

The report shows up to ten redirects and the final HTTP status. It checks HTTPS enforcement, content-type protection, referrer and permissions policies. HTML responses also get content security and framing checks.

- **PASS** means the response met the individual check.
- **WARNING** identifies a header to review. A report-only content policy does not count as enforcement.
- **INFO** explains context, such as a check that does not apply to a non-HTML response.

An HTTP 404 still produces a report. A failed connection produces a request error. The tool reads headers without downloading the response body.

## Options and development

HTTPS is assumed if you omit the scheme. The timeout defaults to eight seconds and accepts 1–30 seconds. Use `--json` for scripts or `--timeout 15` for a slower site. Exit codes are `0` for no warnings, `1` for warnings and `2` for invalid input or a failed request.

A passing result confirms the checks shown. Review the policy values separately.

[cli.py](header_scout/cli.py) formats output and sets the exit code. [audit.py](header_scout/audit.py) follows redirects and evaluates the final response. The [test suite](tests/test_audit.py) uses a local HTTP server.

**Tests** · `python -m unittest discover -s tests -v` · [MIT license](LICENSE)
