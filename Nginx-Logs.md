# Nginx Logs

LogLynx supports Nginx access logs in combined CLF, common CLF, and JSON formats.

## Recommended JSON Format

JSON is the best option when you want richer fields and reliable parsing.

```nginx
log_format loglynx_json escape=json '{'
  '"time":"$time_iso8601",'
  '"remote_addr":"$remote_addr",'
  '"request":"$request",'
  '"method":"$request_method",'
  '"path":"$uri",'
  '"status":$status,'
  '"body_bytes_sent":$body_bytes_sent,'
  '"request_time":$request_time,'
  '"http_referer":"$http_referer",'
  '"http_user_agent":"$http_user_agent",'
  '"host":"$host"'
'}';

access_log /var/log/nginx/access.log loglynx_json;
```

## Combined Format

LogLynx also auto-detects the standard combined format.

```nginx
access_log /var/log/nginx/access.log combined;
```

Example:

```text
203.0.113.10 - - [22/Jun/2026:10:15:30 +0000] "GET / HTTP/1.1" 200 1234 "-" "Mozilla/5.0"
```

## Common Format

Common format is supported but contains less information because it omits referer and user agent.

```text
203.0.113.10 - - [22/Jun/2026:10:15:30 +0000] "GET / HTTP/1.1" 200 1234
```

## Docker Volume Example

```yaml
services:
  nginx:
    volumes:
      - ./nginx-logs:/var/log/nginx

  loglynx:
    volumes:
      - ./nginx-logs:/logs/nginx:ro
    environment:
      LOG_AUTO_DISCOVER: "true"
```

## Notes

- JSON format is recommended for new deployments.
- Combined format is usually enough for traffic, country, device, status, and page analytics.
- Common format works, but user-agent based charts will be less complete.
