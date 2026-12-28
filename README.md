# Header Scout

[Download ZIP](https://github.com/zinxblaze/header-scout/archive/refs/heads/main.zip)

See where a web address redirects and which response headers your site sends. Run from the project folder with Python 3.10+.

```sh
python -m header_scout https://example.com
```

The report shows up to ten redirects and the final HTTP status. It checks HTTPS enforcement, content-type protection, referrer and permissions policies. HTML responses also get content security and framing checks.

Use `--json` for scripts or `--timeout 15` for a slower site. Exit codes are `0` for no warnings, `1` for warnings and `2` for invalid input or a failed request.

A passing result confirms the checks shown. Review the policy values separately.

**Tests** · `python -m unittest discover -s tests -v` · [MIT license](LICENSE)
