# PostgreSQL Database Service

**English** | [中文](README_zh.md)

## Description

PostgreSQL is a powerful open-source object-relational database system with more than 30 years of active development, known for reliability, robustness, and performance. This service builds on PostgreSQL to deliver enterprise-grade, highly available, and high-performance database capabilities.

## Features

### Core capabilities
- **High availability**: Supports primary-standby replication and automatic failover
- **Durable storage**: Relies on Kubernetes persistent volumes
- **Monitoring and alerting**: Integrates Prometheus metrics and alert rules
- **Backup and restore**: Supports logical backups and WAL archiving
- **Connection pooling**: Optional PgBouncer integration
- **Security and authentication**: Multiple authentication methods plus SSL

### Advanced features
- **Auto scaling**: Dynamically adjusts the replica count
- **Resource management**: Flexible CPU and memory sizing
- **Network isolation**: Works with host-network and Pod-network modes
- **Time zone control**: Defaults to the Asia/Shanghai time zone
- **Logging**: Supports file-based and stdout logging
- **Auditing**: Bundles the pgaudit extension

## Supported versions

### PostgreSQL releases
- **16.1** (latest)
- **14.13** (recommended)
- **14.7** (default)
- **14.2**
- **13.8**
- **13.6**
- **13.5**
- **12.10**
- **11.15**

### Component releases
- **PostgreSQL Operator**: v1.7.1-2.8.2
- **Spilo image**: v1.5.0-spilo
- **PostgreSQL Exporter**: v0.17.1-1.0.0-exporter
- **PgBouncer**: master-19
- **Logical Backup**: v1.7.1

## Architecture

### Deployment modes

#### 1. Standalone
- **Use cases**: Development, testing, and small workloads
- **Traits**: Single instance, minimal resources, quick to deploy
- **Topology**: 1 PostgreSQL instance

#### 2. Primary-standby
- **Use cases**: Production workloads that need read/write separation
- **Traits**: Primary-replica replication with automatic failover
- **Topology**: 1 primary + N replicas, count configurable

#### 3. Highly available
- **Use cases**: Mission-critical workloads with strict uptime targets
- **Traits**: Multi-instance deployment, automatic failover, strong consistency
- **Topology**: 3+ instances with synchronous replication

### Technical architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    PostgreSQL Cluster                      │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   Master    │  │   Replica   │  │   Replica   │        │
│  │  (Primary)  │  │  (Standby)  │  │  (Standby)  │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
├─────────────────────────────────────────────────────────────┤
│                    Patroni (HA Manager)                    │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   Service   │  │  ConfigMap  │  │   Secret    │        │
│  │  (Endpoints)│  │  (Config)   │  │ (Passwords) │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
├─────────────────────────────────────────────────────────────┤
│                 Kubernetes Storage (PVC)                   │
└─────────────────────────────────────────────────────────────┘
```

### Component overview

- **PostgreSQL**: Core database engine
- **Patroni**: HA manager for failover orchestration
- **Spilo**: Container image bundling PostgreSQL, Patroni, and tooling
- **PostgreSQL Exporter**: Prometheus metrics collector
- **PgBouncer**: Optional connection pooler
- **Logical Backup**: Logical backup utility

## Usage guidance

### Environment selection

#### Development and test
- **Recommended topology**: Standalone
- **Resources**: CPU 1 core, memory 4 Gi, storage 20 Gi
- **Suggested version**: PostgreSQL 14.7
- **Monitoring**: Basic metrics only

#### Production
- **Recommended topology**: Primary-standby or highly available
- **Resources**: CPU 2+ cores, memory 8+ Gi, storage 100+ Gi
- **Suggested version**: PostgreSQL 14.13 or 16.1
- **Monitoring**: Full metrics plus alerting

### Configuration guidance

#### Resource planning
```yaml
# Recommended production settings
resources:
  limits:
    cpu: "2"        # 2 cores
    memory: "8Gi"   # 8 GB
  requests:
    cpu: "1"        # 1 core
    memory: "4Gi"   # 4 GB

# Storage profile
volume:
  size: 100         # 100 GB
  storageClass: "fast-ssd"  # SSD-backed class
```

#### High availability settings
```yaml
# Primary-standby configuration
patroni:
  ttl: 30                    # Heartbeat timeout
  loop_wait: 10              # Check interval
  retry_timeout: 10          # Retry timeout
  synchronous_mode: true     # Enable sync mode
  maximum_lag_on_failover: 33554432  # Lag threshold
```

#### Monitoring profile
```yaml
# Monitoring and alerting
monitor:
  enableAlert: true          # Turn on alerts
  enableExporter: true       # Enable metrics exporter
  exporterResource:
    exporter_default_cpu_limit: 100m
    exporter_default_memory_limit: 128Mi
```

### Best practices

#### 1. Security
- Enforce strong passwords with mixed character classes
- Enable SSL/TLS for all connections
- Rotate database credentials periodically
- Apply least-privilege access controls

#### 2. Performance tuning
- Adjust `shared_buffers` and `work_mem` to match workload
- Enable the `pg_stat_statements` extension for query insights
- Tune `checkpoint` and `wal` parameters for throughput
- Use a connection pool to limit connection churn

#### 3. Backup strategy
- Enable WAL archiving for continuous protection
- Schedule recurring logical backups
- Regularly test restore drills
- Store backups in a secure off-site location

#### 4. Monitoring and alerting
- Track connection count, query latency, and disk usage
- Define alert thresholds for critical KPIs
- Review slow-query logs routinely
- Watch replication lag across replicas

#### 5. Operations
- Run maintenance tasks (VACUUM, ANALYZE) on a schedule
- Monitor database size and growth trends
- Establish capacity plans
- Document incident response procedures

### Incident handling

#### Common issues
1. **Replication lag**: Validate network health and disk I/O
2. **Too many connections**: Raise `max_connections` or rely on pooling
3. **Insufficient disk**: Purge logs or expand persistent volumes
4. **Slow queries**: Review execution plans, indexes, and SQL

#### Recovery steps
1. **Primary failure**: Patroni triggers automatic failover
2. **Data corruption**: Restore from backups or rebuild replicas
3. **Network partition**: Wait for recovery or intervene manually

### Upgrades

#### Strategy
- Rehearse the upgrade in a staging environment first
- Prepare detailed upgrade and rollback documentation
- Schedule changes during low-traffic windows
- Execute comprehensive post-upgrade tests

#### Procedure
1. Back up the existing database
2. Upgrade the PostgreSQL Operator
3. Update the PostgreSQL version configuration
4. Perform a rolling restart or upgrade
5. Validate that the upgrade succeeded

## Related Projects

| Project | Description |
|---------|-------------|
| [OpenSaola Operator](https://github.com/harmonycloud/opensaola) | Core Kubernetes operator for middleware lifecycle management |
| [saola-cli](https://github.com/harmonycloud/saola-cli) | Command-line tool for middleware management |
| [MySQL](https://github.com/harmonycloud/mysql) | MySQL database package |
| [Kafka](https://github.com/harmonycloud/kafka) | Apache Kafka streaming platform package |
| [Redis](https://github.com/harmonycloud/redis) | Redis in-memory data store package |
| [Elasticsearch](https://github.com/harmonycloud/elasticsearch) | Elasticsearch search engine package |
| [ZooKeeper](https://github.com/harmonycloud/zookeeper) | Apache ZooKeeper coordination service package |
| [RabbitMQ](https://github.com/harmonycloud/rabbitmq) | RabbitMQ message broker package |

---

**Note**: Always verify configuration and functionality thoroughly in a test environment before deploying to production.
