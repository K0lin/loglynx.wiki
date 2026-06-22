# HAProxy Logs

LogLynx supports HAProxy HTTP access logs in the standard HTTP log format, with or without a syslog prefix.

## Supported Format

LogLynx parses HAProxy HTTP lines like this:

```text
203.0.113.10:45678 [22/Jun/2026:10:15:30.123] fe_main be_app/srv1 0/0/1/12/13 200 1234 - - ---- 10/20/30/5/0 0/0 "GET / HTTP/1.1"
```

It also accepts the same HAProxy payload after a syslog prefix:

```text
Jun 22 10:15:30 proxy haproxy[123]: 203.0.113.10:45678 [22/Jun/2026:10:15:30.123] fe_main be_app/srv1 0/0/1/12/13 200 1234 - - ---- 10/20/30/5/0 0/0 "GET / HTTP/1.1"
```

## Recommended HAProxy Configuration

Use HTTP logging and write logs through your normal syslog pipeline.

```haproxy
global
    log stdout format raw local0

defaults
    mode http
    option httplog
    log global

frontend fe_main
    bind :80
    default_backend be_app

backend be_app
    server srv1 app:8080 check
```

If your deployment writes HAProxy logs to a file, mount that file or directory into LogLynx.

## Docker Volume Example

```yaml
services:
  haproxy:
    volumes:
      - ./haproxy-logs:/var/log/haproxy

  loglynx:
    volumes:
      - ./haproxy-logs:/logs/haproxy:ro
    environment:
      LOG_AUTO_DISCOVER: "true"
```

## Parsed Fields

LogLynx extracts the client IP and port, accept timestamp, frontend, backend, request line, status code, bytes, total response time, and retry count.

## Notes

- `option httplog` is required; TCP logs are not the supported format.
- The request line must be quoted, for example `"GET /path HTTP/1.1"`.
- Ensure your syslog service writes HAProxy logs to a file path visible to LogLynx.
