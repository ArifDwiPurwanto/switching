++++++++++++++++++++
21-06-2025         +
Created by -riff-  +
++++++++++++++++++++
# switching-platform
This project was initiated in Mid of June 2025.

This is a modular transaction orchestrator for handling internal and external transactional flows across multiple services such as PPOB and courier.

## Table of Contents
- [Architecture Overview](#architecture-overview)
  - [System Architecture](#system-architecture)
  - [Service Communication Flow](#service-communication-flow)
  - [Database Architecture](#database-architecture)
  - [Technology Stack](#technology-stack)
  - [Core Package Architecture](#core-package-architecture)
  - [ISO-8583 Integration](#iso-8583-integration)
  - [Performance Optimizations](#performance-optimizations)
  - [Security Features](#security-features)
  - [Monitoring & Observability](#monitoring--observability)
  - [Deployment Architecture](#deployment-architecture)
  - [Scalability Considerations](#scalability-considerations)
- [Getting Started](#getting-started)
- [Services](#services)
- [Migration](#migration)
- [Technologies Used](#technologies-used)
- [Development Guidelines](#development-guidelines)
  - [Commit Convention](#commit-convention)
  - [Branching Strategies](#branching-strategies)
- [Contact](#contact)
- [References](#references)

## Development Guidelines

### Commit Convention
This project implements simple set of rules for creating an explicit commit history; which makes it easier to write automated tools on top of it.

The commit message should be structured as follows: 


    <type>: <description>

Some examples:

    feat: develop feature retry send email notification
    fix: fix bug in get API transaction data
    docs: write logic flow of retry send email notification

Belows are list of commit types we can use:

| Commit Type  | Meaning |
| ------------- | ------------- |
| feat | Develop new feature/function in the app |
| fix | Bug fixing |
| docs | Add or update informational comments into the code |
| style | Develop the UI/view/front side of the application |
| refactor | Refactor/Re-code the existing logic code to another logic code |
| test | Add unit test/functional test |
| revert | Revert previous commit |
| wip | Commit unfinished work/Work in progress |

We need to implement this convention so we can have same nature of code and our project history more readable.

### Branching Strategies
To facilitate development and make developers collaborate. This project use `trunk based development` for branching strategies. The application is divided into three major levels that represent different stages of development and deployment: `production`, `staging` and `development`.

## Getting Started
1. Git Clone this repository
2. Checkout to your own development branch, DO NOT develop on `production` branch. EZ!

## How to Deploy

### Development Environment
1. **Prerequisites**
   ```bash
   # Install required tools
   - Go 1.23.7+
   - PostgreSQL 14+
   - Redis 5+
   - Docker & Docker Compose
   ```

2. **Setup Database**
   ```bash
   # Create databases
   createdb ppob_service
   createdb partner_service  
   createdb balance_service
   
   # Run migrations
   make migrate-up-ppob
   make migrate-up-partner
   make migrate-up-balance
   ```

3. **Environment Configuration**
   ```bash
   # Copy example configs
   cp configs/ppob-config-example.yaml configs/ppob-config.yaml
   cp configs/gateway-config-example.yaml configs/gateway-config.yaml
   
   # Update configuration values
   # Edit database, redis, and service endpoints
   ```

4. **Start Services**
   ```bash
   # Option 1: Docker Compose (Recommended)
   docker-compose up -d
   
   # Option 2: Manual start
   make run-gateway &
   make run-ppob &
   make run-balance &
   make run-partner &
   ```

### Production Deployment
1. **Build Production Images**
   ```bash
   # Build optimized binaries
   make build-all
   
   # Create Docker images
   docker build -t mts/gateway:latest -f deployments/gateway/Dockerfile .
   docker build -t mts/ppob:latest -f deployments/ppob/Dockerfile .
   ```

2. **Database Setup**
   ```bash
   # Production database migration
   ./bin/migrate -path scripts/ppob/migrations \
                 -database "postgres://user:pass@host:5432/ppob_prod?sslmode=require" \
                 up
   ```
```

## Testing

### Unit Testing
```bash
# Run all unit tests
make test

# Run tests with coverage
make test-coverage

# Run specific service tests
go test ./internal/ppob/... -v
go test ./internal/balance/... -v
```

### Integration Testing
```bash
# Test database connectivity
make test-db-connection

# Test ISO-8583 message handling
make test-iso8583

# Test service communication
make test-integration
```

### Load Testing
```bash
# PPOB transaction load test
./scripts/test_high_performance_connection.sh

# Balance service load test  
./scripts/test_scaling_migration_safety.sh

# Comprehensive system test
./scripts/test_migration_comprehensive.sh
```

### API Testing
```bash
# Test authentication
./test_auth_api.sh

# Test PPOB endpoints
./test_echo_api.sh

# Test service rate limiting
./test_service_rate_limiter.sh
```

## Services
The project uses microservice architecture, which allows for independent development, deployment, and scaling of individual services. This approach enhances maintainability, scalability, and fault isolation, making it easier to address specific business requirements and adapt to changing technology trends. For more details regarding each service, you can refer to the following documentation.

### Service Details
1. **Gateway Service** [`here`](gateway/README.md)
   - API Gateway and Load Balancer
   - Authentication and Authorization
   - Rate Limiting and Circuit Breaker
   - Request Routing and Service Discovery

2. **Partner Service** [`here`](partner/README.md)
   - Biller Management
   - Product Catalog Management
   - Callback Configuration
   - Partner Integration

3. **Balance Service** [`here`](balance/README.md)
   - Balance Management (Client, Biller, Courier)
   - Reserve/Commit/Rollback Operations
   - Balance Mutation Tracking
   - Account Limit Management

4. **PPOB Service** [`here`](ppob/README.md)
   - Transaction Processing (Inquiry/Payment)
   - ISO-8583 Message Handling
   - Host Connection Management
   - Product Pricing and Fee Calculation

5. **Courier Service** [`here`](courier/README.md)
   - Delivery Management
   - Tracking Services
   - Courier Balance Management
   - Pricing Calculation

### Service Configuration

Each service requires specific configuration files. Examples are provided in the `configs/` directory:

#### Gateway Service Configuration
```yaml
# gateway-config.yaml
application:
  group: "mts"
  name: "gateway-service"
  stage: "development"
  version: "1.0.0"
  max-timeout: "30s"

server:
  port: 8080

services:
  - name: "ppob-service"
    base-url: "http://localhost:8082"
    path-prefixes: ["/api/v1/ppob"]
    timeout: "30s"
```

#### PPOB Service Configuration
```yaml
# ppob-config.yaml
application:
  group: "mts"
  name: "ppob-service"
  cut-off-time: "23:00:00"

database:
  host: "localhost"
  port: 5432
  name: "ppob_db"

iso8583:
  spec87File: "specs/iso8583.json"

connection-pool:
  connection-timeout: "10s"
  read-timeout: "30s"
  retry-attempts: 3
```

## API Usage Examples

### PPOB Transaction Flow

#### 1. Product Inquiry
```bash
# Request
POST /api/v1/ppob/transactions/inquiry
Content-Type: application/json
Authorization: Bearer <jwt_token>

{
    "customerId":"588400000001",
    "productCode":"13101",
    "clientRef":"000005",
    "extrainfo":"",
    "nominal":0,
    "transactionRef":""
}

# Response
{
    "status": "00",
    "message": "Success",
    "data": {
        "debitAmount": 470889,
        "nominal": 469889,
        "clientRef": "000005",
        "dataBilling": "588400000001|TRX-207101-01K37NAMVRC7CT4R629GFGX1GD|469889|1|MB1",
        "dataReceipt": "588400000001|JUNG EUNBI|R1/450|OKT21|1|00003243 - 00003521|469889",
        "transactionRef": "TRX-207101-01K37NAMVRC7CT4R629GFGX1GD",
        "footer": "Terima Kasih|Rincian Tagihan dapat diakses di www.pln.co.id atau PLN Terdekat",
        "receipt": "TAGIHAN LISTRIK PLN||IDPEL : 588400000001|NAMA : JUNG EUNBI|TARIF/DAYA : R1/450VA|BL/TH : OKT21|TOTAL LEMBAR : 1|STAND METER : 00003243 - 00003521|RP TAG PLN : Rp 469.889",
        "productCode": "13101"
    },
    "time": "2025-08-22T08:11:15+07:00"
}
```

#### 2. Payment Processing
```bash
# Request
POST /api/v1/ppob/transactions/payment
Content-Type: application/json
Authorization: Bearer <jwt_token>

{
    "customerId": "588400000001|TRX-207101-01K37NAMVRC7CT4R629GFGX1GD|469889|1|MB1",
    "productCode": "13101",
    "clientRef": "000005",
    "extrainfo": "",
    "nominal": 469889,
    "transactionRef": "TRX-207101-01K37NAMVRC7CT4R629GFGX1GD"
}

# Response
{
    "status": "00",
    "message": "Success",
    "data": {
        "debitAmount": 470889,
        "nominal": 469889,
        "clientRef": "000005",
        "dataBilling": "588400000001|TRX-207101-01K37NAMVRC7CT4R629GFGX1GD|469889|1|MB1",
        "dataReceipt": "588400000001|JUNG EUNBI|R1/450|OKT21|00003243 - 00003521|469889|121R387D70E6F7042B1A01D08B9A3",
        "transactionRef": "TRX-207101-01K37NAMVRC7CT4R629GFGX1GD",
        "footer": "Informasi Hubungi Call Center: 123 Atau Hub. PLN Terdekat:",
        "receipt": "STRUK PEMBAYARAN TAGIHAN LISTRIK||IDPEL : 588400000001|NAMA : JUNG EUNBI|TARIF/DAYA : R1/450VA|BL/TH : OKT21|STAND METER : 00003243 - 00003521|RP TAG PLN : Rp 469.889|NO REF : 121R387D70E6F7042B1A01D08B9A3||PLN menyatakan struk ini sebagai|Bukti pembayaran yang sah.|TERIMA KASIH",
        "productCode": "13101"
    },
    "time": "2025-08-22T08:11:15+07:00"
}
```

### Balance Operations

#### Reserve Balance
```bash
POST /api/v1/balance/internal/transactions/reserve-biller
{
  "transactionId": 1001,
  "billerId": 1,
  "clientId": 0,
  "productId": 1,
  "amount": 469889,
  "buyPrice": 470389,
  "transaction_ref": "TRX-207101-01K37NAMVRC7CT4R629GFGX1GD",
  "operationType": "RESERVE",
  "isIdempotent": true,
  "retryAttempt": 0,
  "maxRetryAttempts": 3,
  "status": "PAYMENT_PENDING"
}


POST /api/v1/balance/internal/transactions/reserve-client
{
  "transactionId": 1001,
  "billerId": 0,
  "clientId": 1,
  "productId": 1,
  "amount": 469889,
  "buyPrice": 470889,
  "transaction_ref": "TRX-207101-01K37NAMVRC7CT4R629GFGX1GD",
  "operationType": "RESERVE",
  "isIdempotent": true,
  "retryAttempt": 0,
  "maxRetryAttempts": 3,
  "status": "PAYMENT_PENDING"
}
```

#### Commit Balance
```bash
POST /api/v1/balance/internal/transactions/commit
{
  "transactionId": 1,
  "billerId": 1,
  "clientId": 1,
  "transactionRef": "TRX-207101-01K37NAMVRC7CT4R629GFGX1GD",
  "operationType": "COMMIT",
  "isIdempotent": true
}
```

#### Refund Balance
```bash
POST /api/v1/balance/internal/transactions/refund
{
  "transactionId": 1,
  "billerId": 1,
  "clientId": 1,
  "transactionRef": "TRX-207101-01K37NAMVRC7CT4R629GFGX1GD",
  "operationType": "REFUND",
  "isIdempotent": true,
  "amount": 470889 // debit jual
  "buyPrice": 470389 // debit beli
}
```

## Troubleshooting

### Common Issues

#### 1. Database Connection Issues
```bash
# Check database connectivity
psql -h localhost -p 5432 -U username -d dbname

# Common solutions:
- Verify database credentials in config
- Check PostgreSQL service status
- Validate network connectivity
```

#### 2. Redis Connection Issues
```bash
# Test Redis connectivity
redis-cli -h localhost -p 6379 ping

# Expected response: PONG
```

#### 3. ISO-8583 Host Connection Issues
```bash
# Check host connectivity
telnet <host_ip> <host_port>

# Verify in logs:
tail -f logs/ppob-service.log | grep "socket"
```

### Performance Tuning

#### Database Optimization
```sql
-- Check slow queries
SELECT query, mean_time, calls 
FROM pg_stat_statements 
ORDER BY mean_time DESC LIMIT 10;

-- Analyze table statistics
ANALYZE transactions;
```

#### Connection Pool Tuning
```yaml
# Optimal settings for high load
database:
  max-open-conns: 25
  max-idle-conns: 5
  conn-max-lifetime: "1h"
  
connection-pool:
  max-connections: 10
  connection-timeout: "5s"
  keepalive-interval: "30s"
```

## Migration
The project uses migrations as a solution to control and organize the database structure. The golang-migrate package is the most recommended for this. See the [`/migrations`](scripts/migrations/README.md) directory for more informations.

## Seeder
The project uses seeder as a solution to control and organize the database structure. The golang-migrate package is the most recommended for this. For more details regarding each service, you can refer to the following documentation.
1. Partner Service [`here`](partner/scripts/seeders/README.md)
2. Balance Service [`here`](balance/scripts/seeders/README.md)
3. PPOB Service [`here`](ppob/scripts/seeders/README.md).

## Technologies Used
- **Go Fiber Framework** - version 2.52.6 (High-performance web framework)
- **Go-Lang** - version 1.23.7 (Primary programming language)
- **PostgreSQL** - version 14 (Primary database with ACID compliance)
- **Redis** - version 5 (Caching and session management)
- **Go-Migrate** - Database migration management
- **Bun SQL** - Modern Go SQL toolkit and ORM
- **Slog** - Structured logging library
- **Viper** - Configuration management with environment support
- **Go-Validator** - version 10 (Request validation)
- **UUID v7** - Time-ordered unique identifiers
- **ISO-8583** - Financial message protocol implementation
- **JWT (golang-jwt/jwt/v5)** - Stateless authentication
- **Docker & Docker Compose** - Containerization and orchestration
- **Decimal (shopspring/decimal)** - Precise financial calculations

### Additional Libraries
- **Resty v2** - HTTP client with retry mechanisms
- **Crypto** - Security and encryption utilities
- **Robfig Cron v3** - Scheduled job management
- **ULID v2** - Universally unique lexicographically sortable identifiers

## Maintenance & Operations

### Log Management
```bash
# Service logs location
logs/
├── gateway-service.log
├── ppob-service.log
├── balance-service.log
└── partner-service.log

# Log rotation (daily)
logrotate /etc/logrotate.d/mts-switching

# Real-time log monitoring
tail -f logs/ppob-service.log | grep "ERROR"
tail -f logs/ppob-service.log | grep "transaction.completed"
```

### Database Maintenance
```bash
# Regular maintenance tasks
# 1. Vacuum and analyze
psql -d ppob_service -c "VACUUM ANALYZE;"

# 2. Reindex for performance
psql -d ppob_service -c "REINDEX DATABASE ppob_service;"

# 3. Check database size
psql -d ppob_service -c "
SELECT schemaname, tablename, 
       pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size
FROM pg_tables 
WHERE schemaname NOT IN ('information_schema','pg_catalog')
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;"
```

### Performance Monitoring
```bash
# Monitor active connections
psql -d ppob_service -c "
SELECT state, count(*) 
FROM pg_stat_activity 
WHERE datname = 'ppob_service' 
GROUP BY state;"

# Check slow queries
psql -d ppob_service -c "
SELECT query, mean_time, calls, total_time
FROM pg_stat_statements 
ORDER BY total_time DESC 
LIMIT 10;"

# Redis memory usage
redis-cli INFO memory
```

### Backup & Recovery
```bash
# Database backup
pg_dump -h localhost -U postgres ppob_service > backup_$(date +%Y%m%d).sql

# Automated backup script
./scripts/backup_cleanup.sh

# Recovery
psql -h localhost -U postgres -d ppob_service < backup_20250822.sql
```

### Security Maintenance
```bash
# Rotate JWT secrets (quarterly)
# Update application.jwt-secret in configs

# Certificate renewal (if using SSL)
# Update TLS certificates in deployments/

# Audit logs review
grep "authentication.failed" logs/*.log
grep "rate.limit.exceeded" logs/*.log
```

### Capacity Planning
```bash
# Monitor transaction volume
psql -d ppob_service -c "
SELECT DATE(created_at) as date, 
       COUNT(*) as transaction_count,
       AVG(duration_in_second) as avg_duration
FROM transactions 
WHERE created_at >= NOW() - INTERVAL '30 days'
GROUP BY DATE(created_at)
ORDER BY date DESC;"

# Monitor balance mutations
psql -d balance_service -c "
SELECT DATE(created_at) as date,
       COUNT(*) as mutation_count,
       SUM(amount) as total_amount
FROM balance_mutations
WHERE created_at >= NOW() - INTERVAL '7 days'
GROUP BY DATE(created_at);"
```


## Architecture Overview

### System Architecture

MTS Switching Platform adalah sistem switching finansial berbasis microservices yang dirancang untuk menangani transaksi PPOB (Payment Point Online Bank) dan courier services. Sistem ini menggunakan arsitektur event-driven dengan dukungan protokol ISO-8583 untuk komunikasi dengan host eksternal.

#### High-Level Architecture Diagram

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client Apps   │    │   Mobile Apps   │    │  Web Dashboard  │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │    Gateway Service      │
                    │    (API Gateway)        │
                    │    - Authentication     │
                    │    - Load Balancing     │
                    │    - Rate Limiting      │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   Service Orchestrator  │
                    └─┬─────────────────────┬─┘
                      │                     │
             ┌────────▼───────┐     ┌───────▼─────────┐
             │ PPOB Service   │     │ Courier Service │
             │ - Inquiry      │     │ - Delivery      │
             │ - Payment      │     │ - Tracking      │
             │ - Check Status │     │ - Pricing       │
             │ - Reversal     │     │                 │
             │ - ISO-8583     │     │                 │
             └────────┬───────┘     └───────┬─────────┘
                      │                     │
                      └──────────┬──────────┘
                                 │
                       ┌─────────▼─────────┐
                       │  Balance Service  │
                       │ - Reserve Balance │
                       │ - Commit/Rollback │
                       │ - Account Mgmt    │
                       │ - Pricing Rules   │
                       └─────────┬─────────┘
                                 │
                       ┌─────────▼─────────┐
                       │ Partner Service   │
                       │ - Biller Mgmt     │
                       │ - Client Mgmt     │
                       | - Callback Mgmt   |
                       └───────────────────┘
```

### Service Communication Flow

#### PPOB Transaction Flow
```
Client Request → Gateway → PPOB Service → Balance Service → External Host
                                    ↓
                               Partner Service
                                    ↓
                              Database Layer
```

#### Data Flow Sequence
1. **Authentication**: Gateway validates JWT token
2. **Request Routing**: Gateway forwards request to appropriate service
3. **Balance Check**: Service checks available balance
4. **Product Validation**: Validates product availability and pricing
5. **ISO-8583 Message**: Builds and sends ISO message to external host
6. **Response Processing**: Processes host response and updates database
7. **Balance Update**: Commits or rollbacks balance changes
8. **Client Response**: Returns formatted response to client

### Database Architecture

#### Database Schema Overview

The platform uses PostgreSQL with service-specific schemas:

##### Core Tables by Service

**Partner Service Schema:**
```sql
-- Biller management
billers (id, code, name, type, status)
callback_configurations (id, biller_id, url, token)
callback_workers (id, configuration_id, status)
transaction_callbacks (id, transaction_id, status, response)
```

**Balance Service Schema:**
```sql
-- Balance management
client_balances (id, client_id, balance, currency)
biller_balances (id, biller_id, balance, currency)
courier_balances (id, courier_id, balance, currency)
balance_mutations (id, subject_type, subject_id, amount, balance_before, balance_after)
ppob_product_limits (id, product_id, daily_limit, monthly_limit)
```

**PPOB Service Schema:**
```sql
-- Product catalog
products (id, code, name, type, category, status)
product_biller_prices (id, product_id, biller_id, buy_price, sell_price)
product_client_prices (id, product_id, client_id, sell_price)
product_fee_templates (id, product_id, fee_flat, fee_percent)

-- Transaction management
transactions (id, client_id, biller_id, product_id, transaction_ref, 
              customer_id, bill_amount, payment_amount, status)

-- Host management
hosts (id, name, host, port, connection_type)
host_connection_logs (id, host_id, connection_status, response_time)

-- ISO-8583 logging
iso_transaction_log_0200 (request message logs)
iso_transaction_log_0210 (response message logs)
iso_transaction_log_0400 (reversal request logs)
iso_transaction_log_0410 (reversal response logs)
```

#### Database Relationships

```
Partners (1:N) Billers (1:N) Products (1:N) Transactions
    │                              │
    └─────── Balance Management ───┘
    │                              │
Client_Balances (1:N) Balance_Mutations
```

### Technology Stack

#### Backend Technologies
- **Language**: Go 1.23.7
- **Web Framework**: Fiber v2.52.8 (FastHTTP-based)
- **Database**: PostgreSQL 14 with Bun ORM
- **Cache**: Redis 5
- **Migration**: golang-migrate
- **Logging**: Structured logging with slog
- **Configuration**: Viper
- **Validation**: go-playground/validator v10

#### Communication Protocols
- **HTTP/REST**: Service-to-service communication
- **ISO-8583**: Financial message protocol for host communication
- **TCP Socket**: Direct socket connections for real-time messaging
- **JSON**: Data serialization format

#### Infrastructure Components
- **Connection Pooling**: Database and Redis connection management
- **Load Balancing**: Built-in gateway load balancing
- **Rate Limiting**: Request throttling and circuit breakers
- **Health Checks**: Service health monitoring
- **Graceful Shutdown**: Proper resource cleanup
```

### ISO-8583 Integration

#### Message Types Supported
- **0200**: Financial Request (Inquiry/Payment)
- **0210**: Financial Response
- **0400**: Reversal Request
- **0410**: Reversal Response
- **0800**: Network Management Request (Echo, Sign-on)
- **0810**: Network Management Response

#### Socket Connection Management
```go
// Connection pool with failover
type ConnectionPool struct {
    connections []*Connection
    config      *PoolConfig
    monitor     *HealthMonitor
}

// Simple socket for testing
type SimpleSocket struct {
    conn    net.Conn
    timeout time.Duration
}
```

### Performance Optimizations

#### Database Optimizations
- **Concurrent Indexes**: Background index creation
- **Partitioning**: Transaction table partitioning by date
- **Connection Pooling**: Optimized connection management
- **Query Optimization**: Prepared statements and efficient queries

#### Application Optimizations
- **Caching**: Redis for frequently accessed data
- **Connection Reuse**: HTTP client connection pooling
- **Goroutine Management**: Controlled concurrency
- **Memory Management**: Efficient memory allocation

### Security Features

#### Authentication & Authorization
- **JWT Tokens**: Stateless authentication
- **API Rate Limiting**: Request throttling
- **Input Validation**: Comprehensive request validation
- **Encryption**: Sensitive data encryption

#### Financial Security
- **Balance Locking**: Prevents double spending
- **Transaction Integrity**: ACID compliance
- **Audit Trails**: Complete transaction logging
- **Rollback Mechanisms**: Automatic error recovery

### Monitoring & Observability

#### Logging Strategy
```go
// Structured logging with context
logger.Info("transaction.processed",
    "transaction_id", txnID,
    "client_id", clientID,
    "amount", amount,
    "duration_ms", duration)
```

#### Health Monitoring
- **Service Health Checks**: Regular health verification
- **Connection Monitoring**: Socket connection status
- **Performance Metrics**: Response time tracking
- **Error Rate Monitoring**: Error frequency analysis

#### Service Discovery
- **Docker Compose**: Local development orchestration
- **Environment-based**: Configuration through environment variables
- **Health Checks**: Built-in service health verification

### Scalability Considerations

#### Horizontal Scaling
- **Stateless Services**: All services are stateless
- **Database Sharding**: Ready for horizontal database scaling
- **Load Distribution**: Request distribution across instances
- **Cache Distribution**: Redis clustering support

#### Performance Targets
- **Response Time**: < 500ms for standard transactions
- **Throughput**: 1000+ TPS per service instance
- **Availability**: 99.9% uptime target
- **Error Rate**: < 0.1% transaction failure rate

## Contact
Email : arifdwipurwanto@gmail.com

## License
MTS

## Project Members
| Name  | Role |
| ------------- | ------------- |
| Budi Hendrawan                                  | Technical Lead     |
| [@arif.dwi](https://gitlab.com/ArifDwiPurwanto) | Software Engineer  |

## References
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
[Branching Strategies](https://trunkbaseddevelopment.com/#trunk-based-development-for-smaller-teams)
[Go Fiber Docs](https://docs.gofiber.io/)
[Golang Standards](https://github.com/golang-standards/project-layout)
[Golang-migrate](https://github.com/golang-migrate/migrate)
[Bun SQL](https://bun.uptrace.dev/)
[Validator](https://github.com/go-playground/validator)
[ISO-8583](https://github.com/moov-io/iso8583)
