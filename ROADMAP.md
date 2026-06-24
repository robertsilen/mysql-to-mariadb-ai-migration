# MySQL to MariaDB AI Migration — Roadmap

**Date:** 2026-06-24 (initial draft)

MySQL to MariaDB AI Migration is an AI-powered migration assessment tool that connects to a MySQL server, analyzes its configuration, schema, queries, and features in use, and produces a comprehensive migration report with a step-by-step plan for moving to MariaDB. It runs as a Claude Code skill — the user says "migrate", connects to their MySQL server, and gets a full assessment report covering compatibility issues, required changes, and a tailored migration plan.

---

## Lessons from MariaDB AI-DBA

This tool follows the architecture and practices proven in [MariaDB AI-DBA](https://github.com/robertsilen/mariadb-ai-dba):

- **Python collector + AI report** — a single Python script collects all data as structured JSON; the AI interprets it and writes the report. This separation keeps collection deterministic and repeatable while letting the AI handle nuanced analysis.
- **Snapshot-based** — one-shot collection, no long-running sessions. The collector connects, gathers everything, disconnects. The AI works from the JSON offline.
- **Read-only** — the collector never modifies the source MySQL server. Every query is SELECT, SHOW, or information_schema/performance_schema read.
- **Reference files for AI guidance** — domain knowledge lives in reference markdown files that the AI reads at report time, not hardcoded in the collector. This makes the knowledge easy to update without changing code.
- **HTML report with template** — professional output using a styled HTML template. The AI fills in the content; the template provides consistent structure and styling.
- **Evidence-based** — every finding cites the actual query result that triggered it. No assumptions, no fabricated data.
- **Plain language** — every abbreviation expanded on first use. The report should be readable by a project manager, not just a DBA.
- **Fail loud** — if a query fails or a feature can't be checked, report the error. Don't skip silently.

---

## How It Works

### Architecture

```
SKILL.md (AI instructions)
    ↓ runs
collect.py --assess <mysql-connection-args> (one-shot → JSON)
    ↓ data
AI reads JSON + reference files, writes migration report
    ↓
Final HTML report opened in browser
```

The collector connects to the **source MySQL server only**. It does not need access to a target MariaDB server — the assessment is based on what's found in MySQL and what's known about MariaDB compatibility.

### User Experience Flow

```
User: "migrate"
  ↓
AI: "What MySQL version are you migrating from?" (auto-detected after connection)
  ↓
AI: "How should I connect to the MySQL server?" (socket / defaults file / remote)
  ↓
User: picks connection method
  ↓
AI: Connects, detects MySQL version, collects all data
  ↓
AI: "What MariaDB version are you targeting?" (default: 11.8 LTS)
  ↓
AI: Reads JSON → writes assessment report → opens in browser
  ↓
AI: "Report generated. Dig deeper into a specific finding, or done?"
```

### Report Structure

The report has three main parts:

1. **MySQL Server Overview** — what the source server looks like (version, size, features in use, workload profile)
2. **Compatibility Assessment** — what needs attention, organized by category, with severity levels:
   - **Blocker** — will break on migration; must be fixed before or during migration
   - **Action Required** — works but behaves differently; needs code/config change
   - **Review** — may or may not need changes depending on usage
   - **Compatible** — works as-is, no changes needed
3. **Migration Plan** — step-by-step instructions, split into:
   - **Standard steps** — apply to every migration (dump, schema adjustments, restore, verify)
   - **Server-specific steps** — generated from the assessment findings (e.g., "convert 3 accounts from caching_sha2_password", "rewrite 2 queries using JSON `->` operator")
4. **MariaDB Feature Opportunities** — what you gain by migrating. Based on the analyzed schema and workload, suggest MariaDB features that could improve the application (e.g., "your `audit_log` table tracks row changes manually — consider `WITH SYSTEM VERSIONING`", "your UUID primary keys use `CHAR(36)` — MariaDB has a native `UUID` type and `UUID_v7()` for time-ordered IDs"). This section reframes the migration from a compatibility chore into an upgrade opportunity.

---

## Implementation Status

Starting from scratch. The catalog below defines what to build.

| ID | Name | Status | Notes |
|---|---|---|---|
| — | — | — | All items are CANDIDATE until implementation begins |

---

## Assessment Catalog

Every compatibility check and analysis area is listed below. Each is marked as **IMPLEMENTED** or **CANDIDATE**.

The **Check Type** column classifies how the check works:

- **Automated** — SQL query against MySQL that definitively answers the question. Can produce a finding without human judgment.
- **Heuristic** — SQL query that produces data requiring interpretation (e.g., scanning query digests for MySQL-specific syntax). May have false positives.
- **Config** — Server variable or setting comparison. Straightforward to check.
- **Schema** — Requires scanning table definitions, column types, or indexes.
- **Code** — Requires analyzing application code or stored procedures. Out of scope for SQL-only collection but can be flagged for manual review.

### Category A: Authentication & Security

| # | Check | Check Type | Severity | Decision | Rationale |
|---|---|---|---|---|---|
| A1 | **`caching_sha2_password` accounts** — detect accounts using `caching_sha2_password` (MySQL 8.0 default). MariaDB supports this as opt-in plugin from 12.1; older versions need conversion to `mysql_native_password` or `ed25519` | **Automated** | Blocker (pre-12.1) / Review (12.1+) | CANDIDATE | Most common migration blocker. Simple query against `mysql.user`. |
| A2 | **Authentication plugin inventory** — list all auth plugins in use and their MariaDB compatibility | **Automated** | Varies | CANDIDATE | Beyond caching_sha2, check for `auth_socket` (→ `unix_socket`), `mysql_clear_password`, LDAP/PAM plugins. |
| A3 | **Password expiration and rotation policies** — detect `default_password_lifetime`, per-account expiration. MariaDB has `default_password_lifetime` from 10.4.3 but no password rotation history (`PASSWORD HISTORY N`) | **Config** + **Automated** | Action Required | CANDIDATE | Password rotation policies (`PASSWORD HISTORY`, `PASSWORD REUSE INTERVAL`) don't exist in MariaDB. |
| A4 | **Roles and role grants** — inventory MySQL 8.0 roles in use. MariaDB has roles since 10.0.5 but with syntax differences (`SET DEFAULT ROLE` vs `SET ROLE`) | **Automated** | Review | CANDIDATE | Roles exist in both but default-role behavior differs. |
| A5 | **TLS/SSL configuration** — compare TLS settings, cipher suites, certificate requirements | **Config** | Review | CANDIDATE | Generally compatible but cipher suite names and `require_secure_transport` behavior may differ. |

### Category B: SQL Syntax & Functions

| # | Check | Check Type | Severity | Decision | Rationale |
|---|---|---|---|---|---|
| B1 | **JSON `->` and `->>` operators** — scan query digests and stored procedures for MySQL JSON shorthand operators. Must be rewritten to `JSON_EXTRACT()` / `JSON_UNQUOTE(JSON_EXTRACT())` | **Heuristic** | Blocker | CANDIDATE | Most common SQL compatibility issue. Scannable in PS digests and routines. |
| B2 | **`JSON_TABLE()` usage** — detect usage; available in MariaDB from 10.6 only | **Heuristic** | Blocker (pre-10.6) / Compatible (10.6+) | CANDIDATE | Version-dependent. |
| B3 | **MySQL-specific functions** — scan for functions that differ or don't exist in MariaDB: `JSON_SCHEMA_VALIDATION_REPORT()`, `STATEMENT_DIGEST()`, `STATEMENT_DIGEST_TEXT()`, `PS_THREAD_ID()`, etc. | **Heuristic** | Action Required | CANDIDATE | Requires a known-function list to scan against. |
| B4 | **`utf8mb4_0900_ai_ci` collation** — detect usage in table/column definitions and connection defaults. Supported as alias from MariaDB 11.4.5; older versions need substitution | **Schema** + **Config** | Blocker (pre-11.4.5) / Compatible (11.4.5+) | CANDIDATE | Very common in MySQL 8.0 schemas. |
| B5 | **`CHANGE REPLICATION SOURCE TO` syntax** — detect usage in stored procedures or recorded commands. MariaDB uses `CHANGE MASTER TO` | **Heuristic** | Action Required | CANDIDATE | Affects replication setup scripts. |
| B6 | **`SET transaction_isolation`** — detect MySQL 8.0 style variable name. MariaDB uses `tx_isolation` before 11.1.1 | **Config** + **Heuristic** | Action Required (pre-11.1.1) / Compatible (11.1.1+) | CANDIDATE | Common in application connection setup code. |
| B7 | **Window functions and CTEs** — inventory usage; both are available in MariaDB 10.2+ but optimizer behavior may differ | **Heuristic** | Review | CANDIDATE | Syntax compatible but execution plans may change. |
| B8 | **`CREATE TABLE ... ENGINE=` usage** — detect MySQL-only engines (NDB, FEDERATED in MySQL's version) | **Schema** | Action Required | CANDIDATE | Rare but blocking if found. |

### Category C: Schema & Data Types

| # | Check | Check Type | Severity | Decision | Rationale |
|---|---|---|---|---|---|
| C1 | **Data dictionary dependency** — document that MySQL 8.0 InnoDB tablespaces are NOT portable to MariaDB. Migration must use logical dump/restore | **N/A** | Blocker | CANDIDATE | Always included in the report. Not a check — a mandatory migration step. |
| C2 | **Collation and character set inventory** — list all collations in use across tables, columns, and connections. Flag MySQL-specific collations | **Schema** + **Config** | Varies | CANDIDATE | Beyond B4 — comprehensive collation audit. |
| C3 | **Generated columns** — detect virtual and stored generated columns; syntax is compatible but expression evaluation may differ | **Schema** | Review | CANDIDATE | Generally compatible, but edge cases exist. |
| C4 | **CHECK constraints** — MySQL 8.0.16+ supports CHECK constraints; MariaDB has since 10.2.1, but enforcement behavior differs historically | **Schema** | Review | CANDIDATE | Both support them now but MariaDB enforced them earlier. |
| C5 | **Invisible columns** — MySQL 8.0.23+ has invisible columns; MariaDB has since 10.3.3 but with keyword difference (`INVISIBLE` vs MySQL's implicit syntax) | **Schema** | Review | CANDIDATE | Minor syntax difference. |
| C6 | **Spatial/GIS data types and functions** — inventory GIS usage. Several MySQL 8.0 spatial functions added to MariaDB only in 12.0 | **Schema** + **Heuristic** | Action Required (pre-12.0) | CANDIDATE | Version-dependent. |
| C7 | **Partitioning** — compare partition types and syntax between MySQL and MariaDB | **Schema** | Review | CANDIDATE | Mostly compatible but implementation details differ. |
| C8 | **Foreign key constraints inventory** — MariaDB handles FK differently in some edge cases (e.g., cross-engine FK) | **Schema** | Review | CANDIDATE | Rarely an issue but worth flagging. |

### Category D: Replication & High Availability

| # | Check | Check Type | Severity | Decision | Rationale |
|---|---|---|---|---|---|
| D1 | **GTID format incompatibility** — MySQL GTID (`server_uuid:transaction_id`) is completely incompatible with MariaDB GTID (`domain-server-sequence`). Document that replication between the two is not possible | **Config** | Blocker | CANDIDATE | Critical for anyone planning gradual migration with cross-replication. |
| D2 | **Replication topology** — document current replication setup (source/replica roles, multi-source, group replication) | **Automated** | Review | CANDIDATE | Affects migration strategy (big-bang vs rolling). |
| D3 | **MySQL Group Replication / InnoDB Cluster** — detect usage. No MariaDB equivalent exists; Galera Cluster is the HA alternative but works differently | **Config** + **Automated** | Blocker | CANDIDATE | Requires architecture redesign if in use. |
| D4 | **Parallel replication settings** — MySQL's `replica_parallel_type` (DATABASE/LOGICAL_CLOCK) maps to MariaDB's `slave_parallel_mode` (optimistic/conservative/etc.) | **Config** | Action Required | CANDIDATE | Settings don't port over; needs reconfiguration. |
| D5 | **Binary log format and row image** — compare settings; generally compatible but defaults may differ | **Config** | Review | CANDIDATE | Usually compatible. |

### Category E: Configuration & Server Settings

| # | Check | Check Type | Severity | Decision | Rationale |
|---|---|---|---|---|---|
| E1 | **Removed/renamed variables** — detect MySQL 8.0 variables that don't exist in MariaDB (e.g., `mysqlx_*` for X Protocol, `group_replication_*`, `clone_*`) | **Config** | Action Required | CANDIDATE | Config file will fail to load if unknown variables are present. |
| E2 | **Default value differences** — compare key defaults between MySQL 8.0 and target MariaDB version (e.g., `innodb_redo_log_capacity` vs `innodb_log_file_size`) | **Config** | Review | CANDIDATE | MariaDB and MySQL have diverged on some defaults. |
| E3 | **Plugins and components** — inventory installed plugins/components and check MariaDB equivalents | **Automated** | Varies | CANDIDATE | MySQL components system differs from MariaDB plugin system. |
| E4 | **X Protocol / MySQL Router** — detect if X Protocol (`mysqlx`) or MySQL Router is in use. No MariaDB equivalent | **Config** | Action Required | CANDIDATE | Applications using X DevAPI need rewriting. |
| E5 | **Performance Schema configuration** — compare PS instrument/consumer settings; MariaDB PS has fewer instruments | **Config** | Review | CANDIDATE | Monitoring queries against PS may need adjustment. |

### Category F: Application & Connector Layer

| # | Check | Check Type | Severity | Decision | Rationale |
|---|---|---|---|---|---|
| F1 | **Connector inventory** — flag that MySQL connectors should be replaced with MariaDB connectors (JDBC, Node.js, C, etc.) where available | **N/A** | Action Required | CANDIDATE | Always included in migration plan. Not detectable from SQL. |
| F2 | **Application connection strings** — document required changes (driver, auth plugin, connection parameters) | **N/A** | Action Required | CANDIDATE | Guidance section, not automated check. |
| F3 | **ORM compatibility** — document known ORM-specific issues (e.g., Django MySQL backend vs MariaDB backend, Hibernate dialect) | **N/A** | Review | CANDIDATE | Guidance section based on detected application patterns if identifiable from processlist user agents. |

### Category G: Migration Execution

| # | Step | Check Type | Decision | Rationale |
|---|---|---|---|---|
| G1 | **Standard migration steps** — dump with `mysqldump` (not `mariadb-dump`), restore into MariaDB, verify | **N/A** | CANDIDATE | Always included. Based on MariaDB's official migration guide. |
| G2 | **Schema pre-processing** — automated sed/awk/Python script to fix known incompatibilities in the dump file before import (collations, auth plugins, MySQL-specific syntax) | **N/A** | CANDIDATE | Reduces manual work. Can be generated from assessment findings. |
| G3 | **Post-migration verification checklist** — table counts, row counts, checksum comparison, index verification, user/grant verification | **N/A** | CANDIDATE | Standard verification. Can be partially automated. |
| G4 | **MariaDB feature opportunities** — based on the analyzed schema and workload, suggest MariaDB features the application could benefit from. Examples: tables with manual audit columns → `WITH SYSTEM VERSIONING`; UUID PKs stored as `CHAR(36)` → native `UUID` type + `UUID_v7()`; IP addresses in `VARCHAR` → `INET6`/`INET4`; INSERT-then-SELECT patterns → `RETURNING`; sequences emulated with single-row tables → `CREATE SEQUENCE`; embedding columns → native `VECTOR` type. Each suggestion references the specific tables/columns found | **Schema** + **Heuristic** | CANDIDATE | Reframes migration from a compatibility chore into an upgrade opportunity. The AI skill `mariadb-features` from [github.com/mariadb/skills](https://github.com/mariadb/skills) provides the feature knowledge base. |
| G5 | **Rollback plan** — document how to roll back if migration fails | **N/A** | CANDIDATE | Every migration plan needs this. |
| G6 | **Performance baseline comparison** — run key queries on both servers and compare execution plans and timing | **N/A** | CANDIDATE | Requires access to both servers. Could be a separate post-migration step. |

### Category H: Size & Complexity Estimation

| # | Check | Check Type | Decision | Rationale |
|---|---|---|---|---|
| H1 | **Database size inventory** — total data size, per-schema, per-table top-N. Estimates dump/restore time | **Automated** | CANDIDATE | Sets expectations for migration window. |
| H2 | **Object count inventory** — tables, views, stored procedures, functions, triggers, events, users. Quantifies the migration surface area | **Automated** | CANDIDATE | More objects = more things to verify. |
| H3 | **Stored procedure / function scan** — count and scan for MySQL-specific syntax in routine bodies | **Automated** + **Heuristic** | CANDIDATE | Stored procedures are the hardest to migrate; early sizing helps planning. |
| H4 | **Event scheduler usage** — detect MySQL events; MariaDB has EVENT support but syntax and behavior may differ in edge cases | **Automated** | CANDIDATE | Usually compatible but worth inventorying. |

---

## Data Sources

The collector queries these MySQL sources:

| Source | What it provides |
|---|---|
| `SELECT VERSION()` | MySQL version detection |
| `SHOW GLOBAL VARIABLES` | All configuration settings |
| `SHOW GLOBAL STATUS` | Server counters |
| `information_schema.TABLES` | Schema sizes, engines, collations |
| `information_schema.COLUMNS` | Column types, generated columns, collations |
| `information_schema.STATISTICS` | Indexes |
| `information_schema.TABLE_CONSTRAINTS` | Constraints including CHECK |
| `information_schema.ROUTINES` | Stored procedures and functions (bodies for syntax scanning) |
| `information_schema.TRIGGERS` | Trigger definitions |
| `information_schema.EVENTS` | Event scheduler |
| `information_schema.PLUGINS` | Installed plugins/components |
| `mysql.user` / `information_schema.USER_ATTRIBUTES` | Authentication plugins, account policies |
| `performance_schema.events_statements_summary_by_digest` | Query patterns for syntax scanning |
| `SHOW BINARY LOGS` | Replication/binlog state |
| `SHOW REPLICA STATUS` | Replication topology |

All queries are read-only. The collector connects to MySQL using the `mysql-connector-python` or `PyMySQL` package (not the MariaDB connector, since the source is MySQL).

---

## Additional Sources

- [MariaDB vs MySQL Compatibility](https://mariadb.com/docs/release-notes/community-server/about/compatibility-and-differences/mariadb-vs-mysql-compatibility) — official compatibility matrix between MariaDB and MySQL
- [Moving from MySQL to MariaDB](https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/migrating-to-mariadb/moving-from-mysql/) — MariaDB's official migration guide
- [Upgrading from MySQL to MariaDB](https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/migrating-to-mariadb/moving-from-mysql/mysql-to-mariadb-migration-the-master-guide/) — step-by-step master migration guide
- [MDEV-28906 — MySQL 8.0 desired compatibility](https://jira.mariadb.org/browse/MDEV-28906) — Jira epic tracking MySQL 8.0 compatibility work in MariaDB; check sub-task status before assuming an item is still missing
- [MariaDB AI Skills](https://github.com/mariadb/skills) — Claude Code skills for MariaDB, including `mysql-to-mariadb` (compatibility reference) and `mariadb-features` (MariaDB-specific feature knowledge)
- [MariaDB Connectors](https://mariadb.com/docs/clients/) — official MariaDB connectors for Java, Node.js, Python, C, C++, and ODBC
