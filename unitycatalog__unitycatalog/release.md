tag: v0.8.0
name: UnityCatalog 0.8.0
published_at: 2026-12-10T21:26:58Z
prerelease: False

We are thrilled to announce **Unity Catalog 0.8.0** release, which includes exciting new features, many bug fixes, and improvements. A huge thank you to the awesome community who made this release possible!

## Artifacts in this release

* Maven artifacts:
  * [unitycatalog-server](https://central.sonatype.com/artifact/io.unitycatalog/unitycatalog-server/versions), [unitycatalog-client](https://central.sonatype.com/artifact/io.unitycatalog/unitycatalog-client/versions), [unitycatalog-hadoop](https://central.sonatype.com/artifact/io.unitycatalog/unitycatalog-hadoop/versions)
  * [unitycatalog-spark_4.0_2.13](https://central.sonatype.com/artifact/io.unitycatalog/unitycatalog-spark_4.0_2.13/versions) for Apache Spark 4.0.x
  * [unitycatalog-spark_4.1_2.13](https://central.sonatype.com/artifact/io.unitycatalog/unitycatalog-spark_4.1_2.13/versions) for Apache Spark 4.1.x
  * [unitycatalog-spark_4.2_2.13](https://central.sonatype.com/artifact/io.unitycatalog/unitycatalog-spark_4.2_2.13/versions) for Apache Spark 4.2.x
  * [unitycatalog-spark_4.3_2.13](https://central.sonatype.com/artifact/io.unitycatalog/unitycatalog-spark_4.3_2.13/versions) for Apache Spark 4.3.x, **new in 0.8.0**
* PyPI: [unitycatalog-client](https://pypi.org/project/unitycatalog-client/); AI packages: [unitycatalog-ai](https://pypi.org/project/unitycatalog-ai/), [unitycatalog-langchain](https://pypi.org/project/unitycatalog-langchain/), [unitycatalog-openai](https://pypi.org/project/unitycatalog-openai/)
* Docker: [unitycatalog](https://hub.docker.com/r/unitycatalog/unitycatalog/tags) (v0.8.0)
* Helm chart: [unitycatalog-chart](https://hub.docker.com/r/unitycatalog/unitycatalog-chart/tags) (0.8.0)

## Highlights

### UC Server: S3-Compatible Storage

Tables, volumes, and other data can now live on S3-compatible object storage such as MinIO, Vast, Ceph, and RustFS. Unity Catalog can give engines short-lived credentials scoped to the requested path through the storage's STS, or let engines use their own keys when the storage has no STS. See the [S3-compatible storage guide](https://github.com/unitycatalog/unitycatalog/blob/main/docs/server/s3-compatible.md) to set it up.

### UC Server: GCS Service Account Key Credentials

Google Cloud Storage (`gs://`) paths can now be governed with a stored service account key, kept encrypted on the server. Unity Catalog gives engines short-lived tokens scoped to the requested path and to read or write access. See the [setup guide](https://github.com/unitycatalog/unitycatalog/blob/main/docs/usage/cli.md#create-a-credential) to get started.

### UC Server: Database Upgrades

Versioned database schema changes can be checked and applied explicitly. The test suite also runs against PostgreSQL 18 and MySQL 8.4. See the migration notes below.

### UC Server: Pluggable Authorization with Open Policy Agent

Unity Catalog's access decisions can now come from an external policy service instead of its built-in grants. This release supports Open Policy Agent (OPA), an open-source policy engine: you write access rules as OPA policies, which can use your own data, such as group membership from your identity provider, and can be shared with other systems. For each check, Unity Catalog asks the policy service whether the user may use a privilege on an object; while it is selected, Unity Catalog grants do not decide access. Set `server.authorization=enable`, `server.authorization.provider=opa`, and `server.authorization.opa.decision-url` to enable it. See the [OPA authorization guide](https://github.com/unitycatalog/unitycatalog/blob/main/docs/server/auth.md#opa-authorization).

### UC Server: Permissions and Ownership

Five new privileges give administrators finer control without handing out ownership: `BROWSE` and `READ METADATA` to discover objects and read their metadata without data access, `MANAGE` to manage an object's grants, metadata, and ownership, `WRITE VOLUME` to write a volume's files, and `CREATE MODEL VERSION` to publish versions of a registered model. Ownership can now be transferred through the API. See the [privileges reference](https://github.com/unitycatalog/unitycatalog/blob/main/docs/server/auth.md#valid-privilege-grants) and the permission-check migration note below.

### UC Spark Connector: Spark 4.3 Support

The connector adds support for Apache Spark 4.3. For Delta tables on Spark 4.3, use Delta Lake 4.5.0 once it is released.

### UC Delta API: Safer Column Renames

Column renames on column-mapped Delta tables through the UC Delta API now keep partition columns attached even when no partition-column update is sent. The API rejects column updates that omit required column-mapping identities; on managed tables, it also validates renames with Delta Kernel.

### Geometry and Geography Columns

The catalog, UC Delta API, Iceberg REST catalog, CLI, and Spark connector support spatial types. Spark support starts with 4.1; writing spatial values to Parquet requires Spark 4.2 or later. See the [spatial types guide](https://github.com/unitycatalog/unitycatalog/blob/main/docs/usage/cli.md#geospatial-types).

### Python Client and AI Packages

The Python client includes Delta APIs and S3-compatible models. The AI packages jump from 0.4 to 0.8.0 so their version now follows Unity Catalog's; there are no 0.5 to 0.7 releases, and they include tool and client fixes. See the behavior-change notice below for sandbox memory limits.

### Helm Chart

The Helm chart now follows the Unity Catalog release version and supports MySQL, an optional observability port and `/readyz` readiness probe, and server pod `lifecycle` and `terminationGracePeriodSeconds` settings. The UI is optional and off by default; set `ui.enabled: true` to deploy it. An init container upgrades the database schema; see the [Helm deployment guide](https://github.com/unitycatalog/unitycatalog/blob/main/docs/server/helm.md).

### Security and Production Hardening

This release strengthens authentication, authorization, secret handling, and auditing.

* **Authentication.** Cookie-authenticated writes require `X-Requested-With: XMLHttpRequest` when authorization is enabled. Signing keys must use the issuer's origin or an explicitly allowed URL (`server.allowed-jwks-uris`); logout revokes the presented access token.
* **Stricter permission checks by default.** See the permission-check migration note below.
* **Secrets and configuration.** Settings and secrets, including the database password, can come from `UC_` environment variables instead of properties files; operators can supply the token signing key in a file. Secrets in S3-compatible and GCS service-account credentials are stored encrypted.
* **Audit records.** Audit records are off by default. Set `server.audit.sink` to record issued storage credentials, permission changes, and queued storage cleanup; see [audit records](https://github.com/unitycatalog/unitycatalog/blob/main/docs/server/configuration.md#audit-records).

## Breaking Changes and Migration Notes

These changes require action before or during the upgrade.

**Upgrade the database schema before starting the new server.**

* Stop all servers, back up the database, and run `bin/start-uc-server --check-schema` followed by `bin/start-uc-server --upgrade-schema` with the new release. Helm runs the upgrade in an init container. In-memory databases are set up automatically.
* A database from before 0.7.0 must first be started on 0.7.0 and may need repair. Do not run 0.7.0 and 0.8.0 servers together; restore the pre-upgrade backup when returning to 0.7.0. See the [upgrade guide](https://github.com/unitycatalog/unitycatalog/blob/main/docs/server/upgrades.md).

**Some existing file-based H2 databases need repair.**

* The server refuses databases with nullable `name` columns, including an old quickstart `etc/db/h2db.mv.db` or a database first created by 0.1.0. The build keeps an existing `h2db.mv.db`, so it must be repaired. See [repairing the name columns of an older H2 database](https://g