# Apache Logs

LogLynx supports Apache HTTP Server access logs in combined, common, and vhost_combined formats.

## Recommended Combined Format

Most Apache installations already use combined logs.

```apache
LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"" combined
CustomLog /var/log/apache2/access.log combined
```

Example:

```text
203.0.113.10 - - [22/Jun/2026:10:15:30 +0000] "GET / HTTP/1.1" 200 1234 "-" "Mozilla/5.0"
```

## Common Format

Common format is supported but contains less information.

```apache
LogFormat "%h %l %u %t \"%r\" %>s %b" common
CustomLog /var/log/apache2/access.log common
```

## Virtual Host Format

LogLynx supports `vhost_combined` where the first token is `hostname:port`.

```apache
LogFormat "%v:%p %h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"" vhost_combined
CustomLog /var/log/apache2/access.log vhost_combined
```

## Docker Volume Example

```yaml
services:
  apache:
    volumes:
      - ./apache-logs:/var/log/apache2

  loglynx:
    volumes:
      - ./apache-logs:/logs/apache:ro
    environment:
      LOG_AUTO_DISCOVER: "true"
```

## Notes

- Use combined or vhost_combined when possible so LogLynx can analyze referers and user agents.
- Common format works for request volume, status codes, paths, and bandwidth.
- Keep Apache log rotation enabled for long-running deployments.
