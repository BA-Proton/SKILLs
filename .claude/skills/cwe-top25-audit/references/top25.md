# 2025 CWE Top 25

Source: https://cwe.mitre.org/top25/archive/2025/2025_top25_list.html (ranks and IDs). The "Look for" column is audit guidance, not MITRE text.

| Rank | CWE | Name | Look for (sinks / patterns) |
|---|---|---|---|
| 1 | CWE-79 | Cross-site Scripting | `innerHTML`, `outerHTML`, `document.write`, `dangerouslySetInnerHTML`, `v-html`, `\|safe`, `{% autoescape off %}`, `mark_safe`, `html_safe`, `raw()`, unescaped template output, reflected params in responses |
| 2 | CWE-89 | SQL Injection | SQL built by string concat / f-strings / `+` / `format`, `execute(f"...")`, `$queryRawUnsafe`, `.raw(`, `knex.raw`, `Sequelize.query` with interpolation |
| 3 | CWE-352 | Cross-Site Request Forgery | state-changing GET, cookie auth without CSRF token, `csrf_exempt`, CSRF middleware disabled, `SameSite=None` cookies |
| 4 | CWE-862 | Missing Authorization | handlers with no authz check, admin routes without role check, decorators missing on some routes, GraphQL resolvers without auth |
| 5 | CWE-787 | Out-of-bounds Write | `memcpy`/`strcpy`/`sprintf`/`strcat`, index math without bounds check, `unsafe` Rust writes |
| 6 | CWE-22 | Path Traversal | `open`/`readFile`/`send_file`/`sendFile`/`Path.join` with user input, no `realpath` + prefix check, archive extraction (zip slip) |
| 7 | CWE-416 | Use After Free | `free` then use, dangling refs, double free, iterator invalidation (C/C++) |
| 8 | CWE-125 | Out-of-bounds Read | unchecked length fields, parser index math, `memcpy` with attacker length |
| 9 | CWE-78 | OS Command Injection | `os.system`, `subprocess(..., shell=True)`, `exec`/`execSync`/`child_process` with strings, backticks, `Runtime.exec` with concat |
| 10 | CWE-94 | Code Injection | `eval`, `exec`, `new Function`, `vm.runIn*`, template engines rendering user templates (SSTI), dynamic `require`/`import` of user input |
| 11 | CWE-120 | Classic Buffer Overflow | `gets`, `strcpy`, `scanf("%s")`, fixed buffers + unchecked copy |
| 12 | CWE-434 | Unrestricted File Upload | upload saved under web root, extension/MIME trusted from client, no size limit, original filename used |
| 13 | CWE-476 | NULL Pointer Dereference | unchecked `malloc`/lookup results (C/C++/Go nil maps/pointers) |
| 14 | CWE-121 | Stack-based Buffer Overflow | stack arrays + unchecked copy, `alloca` with attacker size |
| 15 | CWE-502 | Deserialization of Untrusted Data | `pickle.loads`, `yaml.load` (not `safe_load`), `ObjectInputStream`, `BinaryFormatter`, `unserialize`, `Marshal.load`, `node-serialize` |
| 16 | CWE-122 | Heap-based Buffer Overflow | heap buffers sized from input, integer overflow in size calc |
| 17 | CWE-863 | Incorrect Authorization | role checks on wrong field, client-supplied role, checks only in UI, tenant ID taken from request |
| 18 | CWE-20 | Improper Input Validation | no schema validation at boundaries, type coercion, unchecked ranges/lengths |
| 19 | CWE-284 | Improper Access Control | public buckets/endpoints, default-allow policies, missing auth middleware on routers |
| 20 | CWE-200 | Exposure of Sensitive Information | stack traces to clients, secrets in logs/responses, over-broad API serializers, `.env` served |
| 21 | CWE-306 | Missing Authentication for Critical Function | admin/debug/metrics/actuator endpoints without auth, internal APIs exposed |
| 22 | CWE-918 | Server-Side Request Forgery | `fetch`/`requests.get`/`HttpClient` on user URLs, webhooks, image/URL previewers, no allow-list / metadata-IP block |
| 23 | CWE-77 | Command Injection | building commands for any interpreter (git, ffmpeg, ImageMagick args), argument injection (`--` missing) |
| 24 | CWE-639 | Authorization Bypass Through User-Controlled Key (IDOR) | `findById(req.params.id)` without owner/tenant check |
| 25 | CWE-770 | Allocation of Resources Without Limits | no body-size/page-size/rate limits, unbounded loops on input, regex DoS, zip bombs |
