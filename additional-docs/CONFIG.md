# Configuration contract

Run from the repository root: `make` then `./webserv conf/default.conf`.
Paths are relative to the process working directory, not the configuration file.
The parser reads the complete file before App opens sockets. A rejected file stops startup with a nonzero exit code. Parsing throws an exception handled by App; the destination ConfigData is replaced only after successful validation.

## Syntax and defaults

Only top-level `server { ... }` blocks and server-level `location /path { ... }` blocks are supported. Directives end in `;`. Whitespace separates tokens; `#` starts a comment. Quotes, escapes, variables, includes, regex locations and nested locations are unsupported. Tokens cannot contain spaces. ASCII text only (tab, CR and LF are permitted whitespace). Limits: 1 MiB per configuration and 4096 bytes per token. These are deliberate limits, not nginx compatibility bugs.

| Directive | Context | Accepted values/default |
| --- | --- | --- |
| listen | server, once, required | IPv4 host:port; port alone uses 0.0.0.0; host alone uses port 80; `*` means 0.0.0.0; port 1–65535 |
| server_name | server, once | One literal name using letters, digits, dot, hyphen or underscore; lowercased; default empty |
| client_max_body_size | server/location, once | Decimal bytes with optional K/M/G (case insensitive, powers of 1024); 0 unlimited; server default 1m, location inherits |
| error_page | server, repeatable | One or more codes 400–599 followed by an absolute URI; each status once |
| location | server, repeatable | Unique canonical absolute path; at least one location per server |
| root | location, once | Existing readable/searchable directory; required unless return is present |
| index | location, once | Single filename, no slash, neither . nor ..; default index.html |
| methods | location, once | Nonempty unique subset of GET POST DELETE; default GET |
| autoindex | location, once | on/off; default off |
| upload_store | location, once | Existing writable/searchable directory; default absent |
| return | location, once | 301/302/303/307/308 and target beginning /, http:// or https:// |
| cgi | location, repeatable | Unique extension beginning with dot and containing no slash/backslash; absolute executable regular interpreter file |

Unknown directives, wrong contexts, duplicate scalar directives, missing delimiters, malformed/overflowing numbers, empty files and unmatched blocks are rejected. No automatic directory creation is performed. Missing default index files are allowed: runtime directory listing or error handling applies. Configuring POST without upload_store is allowed for CGI; a non-CGI upload without a store fails at request time. A configured upload store without POST or autoindex with return is accepted without warnings.

Location and error-page paths must start with `/`, have no `?`, `#`, percent escapes, backslashes, doubled slash or dot segments. Trailing slashes are preserved. `/directory` matches itself and children; `/directory/` does not match `/directory`. Index names are resolved inside the selected filesystem directory. An error-page URI must match some location; existence and successful serving of that individual page are not guaranteed by the parser.

Multiple server blocks may share an identical listen string when server_name differs; the first is the fallback. Duplicate listen/name pairs are rejected. Port leading zeros are removed. Deliberate conservative restriction: one port cannot use different host spellings, including distinct IPs; use distinct ports. Hostnames must resolve to IPv4. Aliases are not canonicalized to an IP. IPv6 and wildcard server names are unsupported. External port conflicts and later filesystem changes can still cause startup/request failures.

## Similarities and differences with nginx

| Feature | This project | nginx comparison |
| --- | --- | --- |
| Grammar | server/location, braces, semicolons, comments | Familiar subset; not a drop-in nginx config |
| root mapping | Removes the matched location prefix before joining root | Closer to nginx alias than nginx root: `/kapouet/a` with root `/tmp/www` reads `/tmp/www/a`, as required by subject |
| methods | Explicit allow-list, GET does not imply HEAD | Custom directive; not nginx limit_except; HEAD may receive 405 |
| CGI/uploads | cgi and upload_store | Project directives; no FastCGI or nginx upload module required |
| index | One basename | nginx supports lists and richer processing |
| redirects | Five redirect codes with literal target | No variables, rewrites or arbitrary return bodies |
| paths | Working-directory relative, validated at startup | nginx prefix/path handling and validation differ |
| address binding | Conservative same-port host restriction | nginx supports more address combinations |

A live nginx comparison confirmed matching static content, custom 404 content and 301 redirect destinations. HEAD confirmed the documented difference: nginx returns 200, while this server returns 405 when only GET is allowed. This focused check does not establish full nginx compatibility.

## Evaluation examples

- `conf/default.conf`: ports 8080/8081, static sites, custom 404, directory listing, uploads, DELETE, redirect, Python CGI. `public/` contains minimal files. `make e2e` generates additional temporary test fixtures, including a 200 MB file.
- `conf/tester.conf`: port 8000 and the school tester routes. Supply YoupiBanane, its post_here directory, and change `/tmp/cgi_tester` to the absolute executable path of the tester CGI. This configuration intentionally fails validation until those external fixtures exist.

## Bonus

`conf/bonus.conf`: port 8082, `.py` and `.sh` interpreters. Test `/hello.py` and `/hello.sh`. Multiple CGI types need no C++ changes. Shell scripts are CGI programs explicitly configured by the operator.

Run `./webserv conf/bonus.conf`, then request `http://127.0.0.1:8082/hello.py` and `/hello.sh`. The complete configuration is shown in the README Bonus section.

Subject bonus also lists cookies and session management with examples. Multiple CGI types are demonstrated; cookies/session management is not claimed as completed. It needs an application that emits Set-Cookie, reads Cookie and maintains server-side session state. Configuration alone does not create that application. Mandatory requirements must pass before bonuses are assessed.

## Checks

`make test` runs 38 real-binary configuration and HTTP checks. `make e2e` runs the existing normal e2e suite. `make e2e-all` additionally requests load/slow checks. Errors include filename and token line/column; semantic errors can point to the following token, and file-read/byte-validation errors currently use 1:1. No warnings are emitted. Legacy MockConfig sources remain as references and are excluded from the production build.
