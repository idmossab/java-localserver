# Java Local Server

An HTTP/1.1 server written from scratch in Java, using only `java.nio`.

## Overview

This is a team project from Zone01 Oujda. The server uses only the Java standard library (`java.nio` channels and a `Selector`), with no frameworks such as Netty or Jetty and no external libraries. Even the JSON config parser is our own code.

Its behavior comes from `config.json`: hosts, ports, routes, allowed methods, root directories, error pages and CGI interpreters.

## Features

- `GET`, `POST` and `DELETE`, allowed per route. Any other method returns `405`.
- Several ports per server, and several servers in one config file
- A single thread runs a non-blocking event loop on one `Selector`
- Static file serving, with the MIME type set from the file extension
- Directory listing (`autoindex`) and default file for a directory (`default_file`)
- Custom error pages for `400`, `403`, `404`, `405`, `413` and `500`
- Request body size limit (`413` when it is exceeded)
- `multipart/form-data` upload, parsed by hand from the raw bytes
- Cookies and in-memory sessions: `POST /login`, `GET /profile`, `DELETE /logout`
- Python CGI with `ProcessBuilder`: request body on stdin, CGI/1.1 environment variables (`REQUEST_METHOD`, `QUERY_STRING`, `PATH_INFO`, …), killed after `timeout_seconds`
- JSON config with validation at startup

## My role

I built most of the server: configuration parser and validation, server core and router, and the CGI handler.

## Architecture

All source files are in `java-server/java/`.

| File | Role |
|------|------|
| `server/Main.java` | Reads `config.json`, creates one `Router` per server, binds every host:port |
| `server/Server.java` | Non-blocking sockets and the single-thread `Selector` event loop |
| `server/Router.java` | Route matching, method check, static files, autoindex, CGI, upload, delete, error pages |
| `server/CGIHandler.java` | Starts the CGI process, sets its environment, reads its output |
| `server/FileUploadHandler.java` | Parses multipart bodies and saves the files |
| `server/HttpRequest.java` / `HttpResponse.java` | Parse the raw request / build the response |
| `config/JsonParser.java` | Hand-written JSON parser |
| `config/ParsingHandler.java` | Reads and validates server and route keys |
| `utils/Cookie.java` / `Session.java` | Cookies and in-memory session store |

## Configuration

Example `java-server/config.json`:

```json
{
  "servers": [
    {
      "host": "127.0.0.1",
      "ports": [8080],
      "name": "localhost",
      "client_body_limit_bytes": 10485760,
      "timeout_seconds": 60,
      "routes": [
        { "path": "/", "methods": ["GET", "POST"], "root_directory": "www", "autoindex": true },
        { "path": "/best", "methods": ["GET"], "root_directory": "www", "autoindex": true }
      ],
      "error_pages": {
        "400": "errors/400.html",
        "404": "errors/404.html",
        "405": "errors/405.html",
        "413": "errors/413.html",
        "500": "errors/500.html"
      },
      "cgi": { ".py": "/usr/bin/python3" }
    }
  ]
}
```

Main keys:

- **Server:** `host`, `ports`, `name`, `client_body_limit_bytes`, `timeout_seconds`, `root_directory`, `default_file`, `autoindex`, `error_pages`, `routes`, `cgi`
- **Route:** `path` (longest matching prefix wins), `methods`, `root_directory`, `default_file`, `autoindex`

## Getting started

Requirements: Java 17, and Python 3 for CGI.

```bash
cd java-server
sh run.sh
```

Example requests:

```bash
curl -i http://127.0.0.1:8080/                  # directory listing
curl -i http://127.0.0.1:8080/index.html        # static file
curl -i http://127.0.0.1:8080/cgi_test.py       # Python CGI
curl -i -X POST http://127.0.0.1:8080/upload -F "file=@file.txt"   # upload
curl -i -X POST http://127.0.0.1:8080/login -d "username=mo"       # session cookie
curl -i http://127.0.0.1:8080/missing           # 404 error page
```

## Known limitations

- CGI blocks the event loop while a script runs.
- Large uploads split across several packets and chunked requests are not fully supported yet.