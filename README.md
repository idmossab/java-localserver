# Java Local Server

An HTTP/1.1 server written from scratch in Java, using only `java.nio`.

## Overview

This is a team project from Zone01 Oujda. The server is written in plain Java and uses only the standard library (`java.nio` channels and a `Selector`). It uses no frameworks such as Netty or Jetty, and no external libraries. Even the JSON config parser is our own code.

Its behavior comes from `config.json`: hosts, ports, routes, allowed methods, root directories, error pages and CGI interpreters.

## Features

- `GET`, `POST` and `DELETE`, allowed per route. Any other method returns `405`.
- Several ports per server, and several servers in one config file
- A single thread runs a non-blocking event loop on one `Selector`
- Static file serving, with the MIME type set from the file extension
- Directory listing (`autoindex`)
- Default file for a directory (`default_file`)
- Custom error pages for `400`, `403`, `404`, `405`, `413` and `500`
- Request body size limit, checked against `Content-Length` (`413` when it is exceeded)
- `multipart/form-data` upload on `POST /upload`, parsed by hand from the raw bytes
- Cookies and in-memory sessions (30-minute lifetime): `POST /login`, `GET /profile`, `DELETE /logout`
- Python CGI: the script runs with `ProcessBuilder`, gets the request body on stdin and receives CGI/1.1 environment variables (`REQUEST_METHOD`, `QUERY_STRING`, `PATH_INFO`, `CONTENT_TYPE`, `HTTP_COOKIE`, …). It is killed after `timeout_seconds`.
- JSON config with validation. A server block with errors is skipped with a warning, and unknown keys are reported and ignored.

## My role

I built most of the server: configuration parser and validation, server core and router, and the CGI handler.

## Team

TODO

## Architecture

All source files are in `java-server/java/`.

| File | Role |
|------|------|
| `server/Main.java` | Reads `config.json`, creates one `Router` per server, binds every host:port |
| `server/Server.java` | Non-blocking sockets and the single-thread `Selector` event loop |
| `server/Router.java` | Longest-prefix route matching, method check, static files, autoindex, CGI dispatch, login/upload/delete, error pages |
| `server/CGIHandler.java` | Starts the CGI process, sets its environment, reads its headers and body |
| `server/FileUploadHandler.java` | Parses multipart bodies and saves the files |
| `server/HttpRequest.java` / `HttpResponse.java` | Parse the raw request / build the response |
| `config/JsonParser.java` | Hand-written JSON parser |
| `config/ParsingHandler.java` | Reads and validates server and route keys, applies defaults |
| `config/RegexValidator.java` | Validation rules (IPv4, ports, methods, error-page and CGI paths) |
| `config/ConfigLoader.java` | Gives the loaded config to the server (CGI interpreter, timeout) |
| `utils/Cookie.java` / `Session.java` | Cookie parsing and building, in-memory session store |

## Configuration

This is the `java-server/config.json` that ships with the project:

```json
{
  "servers": [
    {
      "host": "127.0.0.1",
      "ports": [8080],
      "name": "localhost",
      "client_body_limit_bytes": 100000000000,
      "timeout_seconds": 60,
      "routes": [
        {
          "path": "/",
          "methods": ["GET", "POST"],
          "root_directory": "www",
          "autoindex": true
        },
        {
          "path": "/best",
          "methods": ["GET"],
          "root_directory": "www",
          "autoindex": true
        }
      ],
      "error_pages": {
        "400": "errors/400.html",
        "403": "errors/403.html",
        "404": "errors/404.html",
        "405": "errors/405.html",
        "413": "errors/413.html",
        "500": "errors/500.html"
      },
      "cgi": {
        ".py": "/usr/bin/python3"
      },
      "cgi_root": "root"
    }
  ]
}
```

### Server keys

| Key | Type | Required | Default / rule |
|-----|------|----------|----------------|
| `host` | string | no | `127.0.0.1`. Must be a valid IPv4 address. |
| `ports` | array of numbers | no | `[8080]`. Each port is 1–65535, with no duplicates. |
| `name` | string | no | `server1`, `server2`, …. Must be unique. |
| `client_body_limit_bytes` | number | yes | Must be ≥ 0 |
| `timeout_seconds` | number | yes | Must be > 0. Used as the CGI timeout. |
| `root_directory` | string | no | `www`. Root for routes without their own root, and the parent of `uploads/`. |
| `default_file` | string | no | Fallback when a route has no `default_file` |
| `autoindex` | boolean | no | `false`. When `true`, directory listing is on for every route. |
| `error_pages` | object | yes | Code (`400`, `403`, `404`, `405`, `413`, `500`) → `errors/*.html` |
| `routes` | array | yes | See the next table |
| `cgi` | object | yes | Extension (for example `.py`) → absolute path of the interpreter |
| `cgi_root` | string | no | Parsed, but not used by the router yet |

### Route keys

| Key | Type | Required | Default / rule |
|-----|------|----------|----------------|
| `path` | string | yes | Must start with `/`. The longest matching prefix wins. |
| `methods` | array of strings | yes | Not empty. The validator accepts `GET`, `POST`, `PUT`, `DELETE` and `PATCH`, but the router only handles `GET`, `POST` and `DELETE`. |
| `root_directory` | string | no | The server's `root_directory` |
| `default_file` | string | no | The server's `default_file` |
| `autoindex` | boolean | no | `false` |

All paths are relative to `java-server/`, so the server must be started from that folder.

## Getting started

Requirements:

- Java 17 (it was developed with OpenJDK 17)
- Python 3 at `/usr/bin/python3` for CGI (or change `cgi` in `config.json`)

Run:

```bash
cd java-server
sh run.sh
```

`run.sh` compiles the sources into `build/` and starts `server.Main`.

Example requests:

```bash
curl -i http://127.0.0.1:8080/                  # directory listing of www/
curl -i http://127.0.0.1:8080/index.html        # static file
curl -i http://127.0.0.1:8080/cgi_test.py       # Python CGI
curl -i -X POST http://127.0.0.1:8080/upload -F "file=@/path/to/file.txt"   # saved to www/uploads/
```

## Testing

All features can be tested with `curl -i`. Here is the session flow:

```bash
# Login: the response has a Set-Cookie: sessionId=... header
curl -i -X POST http://127.0.0.1:8080/login -d "username=mo"

# Profile: send the cookie back
curl -i http://127.0.0.1:8080/profile --cookie "sessionId=YOUR_SESSION_ID"

# Logout: add "DELETE" to the "/" route methods first, or you get 405
curl -i -X DELETE http://127.0.0.1:8080/logout --cookie "sessionId=YOUR_SESSION_ID"
```

Error pages:

```bash
curl -i http://127.0.0.1:8080/missing           # 404
curl -i -X DELETE http://127.0.0.1:8080/best    # 405 (only GET is allowed on /best)
```

Load test (siege): TODO

## Known limitations

- CGI blocks the event loop: while a script runs, the server handles no other request.
- Each request is read in one pass, until the socket has no more data. A large upload that arrives in several packets can be cut off, and chunked requests (`Transfer-Encoding: chunked`) are not supported.
