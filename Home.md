# LogLynx Wiki

Welcome to the **LogLynx** documentation! LogLynx is a high-performance, real-time log analytics platform designed to provide deep insights into your web traffic.

## What is LogLynx?

LogLynx is an advanced log analytics platform built with **Go** and optimized for **Traefik** reverse proxy logs. It offers:

- Real-time analytics with Server-Sent Events (SSE)
- Beautiful dark-themed responsive dashboard
- Comprehensive REST API for integrations
- Geographic insights with interactive maps
- Performance monitoring and backend health tracking
- Device, browser, and OS analytics
- Automatic GeoIP enrichment with country, city, and ASN data

## Quick Links

- **[API Documentation](API-Documentation)** - Complete reference for all REST API endpoints
- **[Environment Variables](Environment-Variables)** - Configuration reference
- **[Standalone Deployment](Standalone-Deployment)** - Install and run LogLynx natively
- **[Docker Deployment](Docker-Deployment)** - Run LogLynx in containers

## Key Features

### Real-time Analytics
- Live metrics updated every second
- Server-Sent Events (SSE) streaming for real-time updates
- Per-service breakdown of traffic
- Active request monitoring with error rate tracking

### Dashboard Pages
LogLynx provides 9 comprehensive dashboard pages:

1. **Overview** - Executive summary with key metrics (requests, visitors, bandwidth, success rates)
2. **Real-time Monitor** - Live traffic monitoring with streaming updates
3. **Traffic Analysis** - Timeline charts showing patterns and trends over time
4. **Geographic Analytics** - Interactive Leaflet map with clustering and heatmaps
5. **Performance Monitoring** - Response time percentiles (P50, P95, P99) and backend health
6. **Security & Network** - IP analysis, ASN tracking, TLS version distribution
7. **User Analytics** - Browser, OS, device type, and referrer analysis
8. **Content Analytics** - Top paths, referrer domains, and content trends
9. **Backend Health** - Service performance monitoring and backend statistics

Plus a detailed **IP Analytics** page for deep-dive analysis of individual IP addresses.

### Geographic Insights
- Interactive world map with traffic visualization
- Country and city-level geolocation data
- Autonomous System Number (ASN) tracking
- ISP and organization information
- Dark-themed map styling for seamless UI integration

### Performance Tracking
- Response time percentiles (P50, P95, P99)
- Backend service health monitoring
- Bandwidth analysis (total bytes served)
- Request rate tracking over time
- Per-service performance metrics

### Device Analytics
- Browser detection and version tracking
- Operating system identification
- Device type classification (desktop, mobile, tablet, bot)
- User-Agent string parsing
- Referrer tracking and analysis

## Architecture Overview

LogLynx follows a layered/modular monolithic architecture with clear separation of concerns:

### Backend Stack
- **Language**: Go 1.25
- **Web Framework**: Gin (HTTP router with middleware)
- **ORM**: GORM (Object-Relational Mapping)
- **Database**: SQLite with WAL mode for concurrent access
- **GeoIP**: MaxMind GeoIP2 libraries (City, Country, ASN)
- **Logging**: pterm (pretty terminal logger)

### Frontend Stack
- **Templates**: Go's html/template with nested layouts
- **CSS**: Custom dark theme + Bootstrap 5.3
- **JavaScript**: jQuery, Chart.js, DataTables, Leaflet
- **Visualization**: Chart.js for graphs, Leaflet for maps
- **Real-time Updates**: EventSource API for SSE streaming

### Data Flow

```
Log Files (Traefik, etc.)
    ↓
File Watcher (monitors new content)
    ↓
Format Detector (JSON vs CLF)
    ↓
Parser (extracts fields)
    ↓
User-Agent Parser (browser/OS/device)
    ↓
GeoIP Enricher (location data with caching)
    ↓
Batch Repository (bulk inserts)
    ↓
SQLite Database
    ↓
┌────────────┬──────────────┬─────────────┐
│ Real-time  │ API Handlers │  Dashboard  │
│  Metrics   │    (JSON)    │   (HTML)    │
└────────────┴──────────────┴─────────────┘
            ↓
        Browser/Client
```

## Database Schema

LogLynx uses **SQLite** with three main tables:

### 1. LogSource
Tracks log file sources being monitored:
- Source name and file path
- Parser type (traefik, clf, etc.)
- Last read position for incremental processing
- Timestamps for monitoring

### 2. HTTPRequest
Individual HTTP request records with:
- Client information (IP, port)
- Request details (method, protocol, host, path, query string)
- Response data (status code, size, response time)
- Parsed headers (User-Agent, Referer)
- Device analytics (browser, OS, device type)
- Traefik-specific fields (backend, router, TLS)
- GeoIP enrichment (country, city, coordinates, ASN)
- Trace IDs for request correlation

### 3. IPReputation
GeoIP cache for performance optimization:
- IP address with location data
- Country, city, coordinates
- ASN and organization
- Lookup statistics (count, first/last seen)

**Database Optimizations**:
- WAL (Write-Ahead Logging) mode for concurrent reads/writes
- Strategic indexing on frequently queried fields (IP, timestamp, host, status code)
- Connection pooling (10 max connections, 3 idle)
- 64MB page cache
- Prepared statements for query performance

## Log Parsing

LogLynx supports multiple log formats:

### Traefik Formats
1. **JSON Format** (recommended) - Structured logs with all fields
2. **Common Log Format (CLF)** - Text-based with regex parsing
3. **Auto-detection** - Automatically identifies the format

### Parser Features
- Registry pattern for extensibility (easy to add new parsers)
- Field validation and error handling
- User-Agent string parsing for browser/OS/device detection
- Graceful handling of malformed logs
- Support for custom log formats via parser plugins

### Supported Fields
- Client IP and port
- HTTP method, protocol, host, path
- Status code and response size
- Response time in milliseconds
- User-Agent and Referer headers
- Traefik-specific: backend name/URL, router name
- TLS version and cipher
- Request ID for distributed tracing

## Performance Characteristics

LogLynx is designed for high-volume log ingestion:

- **Throughput**: Batch processing with configurable batch size (default 1000)
- **Parallelism**: Configurable worker pool (default 4 workers)
- **Caching**: Multi-level GeoIP caching (in-memory + database)
- **Database**: SQLite WAL mode supports concurrent reads/writes
- **Real-time**: 5-second metric collection intervals (configurable)
- **Graceful**: Handles missing files, permission errors, and database issues

## Data Retention

Automatic cleanup service with configurable retention:
- Default retention: 60 days
- Scheduled cleanup (default: 2 AM daily)
- Optional VACUUM to reclaim disk space
- Configurable cleanup intervals
- Zero-downtime operation

## Security Features

- CORS middleware for API access control
- Prepared statements to prevent SQL injection
- Environment variable configuration for sensitive data
- Input validation on all API parameters
- File permission verification
- Graceful error handling without exposing internals

## Getting Started

1. **[Standalone Deployment](Standalone-Deployment)** - Install Go, build, and run natively
2. **[Docker Deployment](Docker-Deployment)** - Use Docker for containerized deployment
3. **[Environment Variables](Environment-Variables)** - Configure LogLynx for your environment
4. **[API Documentation](API-Documentation)** - Integrate with external systems

## System Requirements

### Minimum Requirements
- **CPU**: 1 core (2+ cores recommended for production)
- **RAM**: 512MB (2GB+ recommended for high traffic)
- **Disk**: 100MB + log storage (grows with retention period)
- **OS**: Linux, macOS, or Windows

### For Docker
- Docker 20.10+
- Docker Compose 1.29+ (optional, for multi-container setups)

### For Standalone
- Go 1.25 or higher
- GeoIP databases from MaxMind (optional but recommended)

## Supported Log Sources

Currently optimized for:
- **Traefik v2.x and v3.x** - Full support with all fields
- **Generic web servers** - Basic CLF support

Extensible parser system allows adding support for:
- Nginx access logs
- Apache access logs
- HAProxy logs
- Custom application logs

## GeoIP Data

LogLynx uses MaxMind GeoLite2 databases for IP geolocation:

- **GeoLite2-City** - City-level location data
- **GeoLite2-Country** - Country-level data
- **GeoLite2-ASN** - Autonomous System Numbers

**Download**: [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data)

**Note**: GeoIP enrichment is optional. LogLynx will function without GeoIP databases, but geographic features will be unavailable.

## API Overview

Base URL: `http://localhost:8080/api/v1`

### Endpoint Categories
- **Statistics** (`/stats/*`) - Analytics and aggregations
- **Real-time** (`/realtime/*`) - Live metrics and SSE streaming
- **IP Analytics** (`/ip/{ip}/*`) - Per-IP detailed analysis
- **Utility** (`/domains`, `/health`) - Service discovery and health checks

All endpoints return JSON and support optional `host` filtering parameter.

See **[API Documentation](API-Documentation)** for complete reference.

## Community & Support

- **Issues**: [GitHub Issues](https://github.com/K0lin/loglynx/issues)
- **Discussions**: [GitHub Discussions](https://github.com/K0lin/loglynx/discussions)
- **Wiki**: This documentation

## License

LogLynx is licensed under the MIT License. See [LICENSE](https://github.com/K0lin/loglynx/blob/main/LICENSE) for details.

---

**Made with ❤️ for the community**
