# Configure PostgreSQL and troubleshoot pgvector

For 1.0.0.193, **the database selected for vector search must have the `vector` extension enabled**. Installing pgvector on a PostgreSQL server makes the extension available. Databases on that server can have different extension states. Check the database name before the schema.

## Can setup continue past step 8?

| Situation | Action |
| --- | --- |
| Step 3 will create the database imported into step 8 | The database may not exist yet. If search is enabled, start with the local disk index or use a prepared vector database |
| Recording search is off | Valid settings allow setup to continue. Prepare the extension and schema and verify licensing before enabling search |
| Search is enabled with an external service | You can advance to later forms. Step 10 requires a successful vector check before creating the application database |
| The target has existing tables and is also the vector database | To retain vectors, choose a different application database in step 3. Reset covers user tables across schemas in the same database. Changing just the vector schema cannot protect them |
| Joining an existing HA group | Join checks the shared business database read-only. For shared search, use the same service, database, schema and collection prefix on every member |

![190 setup with sample data showing that the application database is still pending creation](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/v190-pending-database.png)

The read-only vector check does not create a database, install an extension, create a schema or clear tables. Steps 3 and 8 may use the same database. Review [first setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) before authorizing any reset. After installation, switch under **System management → AI configuration → Recording search → Search model and service settings**. Switching does not copy an existing local index to the remote service.

## Fill in the connection fields

1. Choose the existing HA vector service option and **PostgreSQL + pgvector**. With PostgreSQL selected in step 3, import its settings once. Reimport after editing step 3. This overwrites local edits and resets the TLS option to its default.
2. Enter the host and port separately. Example values are `vectors.example.org`, `5432` and database `video_search`. The wizard generates the connection string. Up to 16 comma-separated candidate hosts are supported. A writable primary is required.
3. Enter the application username and password. A retained server-side password is never returned to the browser. Enter it again if needed. Password dots only mask the display. TLS controls transport security and verifies certificates by default. Explicit plaintext mode requires all addresses to be trusted private IPv4 or loopback addresses and carries interception and tampering risks.
4. Select an existing target schema with `USAGE` and `CREATE` permissions. Use `public` if granted or prepare `akstream_vectors` before selecting it. The extension schema and vector table schema can differ.
5. Start with **Exact search** for a baseline. It compares all vectors in the filtered set. For frequent queries over large collections, test **HNSW approximate search**. It trades extra storage, memory and write work for speed and can miss similar items. A shortage of candidates triggers exact ranking. This choice does not change video size or storage location.

![190 form with example values edited after import and the default TLS setting](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/first-run/v190-pgvector-fields.png)

## Read-only checks for the database administrator

Connect to the **target vector database** as the application user from the application member’s network. Replace `public` in the last statement with the selected target schema. Keep passwords and connection strings out of logs.

```sql
SELECT current_database() AS database_name,
       current_user AS login_role,
       pg_is_in_recovery() AS standby,
       current_setting('transaction_read_only') AS read_only;

SELECT name, default_version, installed_version
FROM pg_catalog.pg_available_extensions
WHERE name = 'vector';

SELECT e.extversion, n.nspname AS extension_schema
FROM pg_catalog.pg_extension e
JOIN pg_catalog.pg_namespace n ON n.oid = e.extnamespace
WHERE e.extname = 'vector';

SELECT nspname AS target_schema,
       has_schema_privilege(current_user, oid, 'USAGE') AS can_use,
       has_schema_privilege(current_user, oid, 'CREATE') AS can_create
FROM pg_catalog.pg_namespace
WHERE nspname = 'public';
```

| Result | Next step |
| --- | --- |
| Unexpected database name or `3D000` | Check the name, capitalization, server address and whether setup has created the database |
| `standby` is true or `read_only` is `on` | Check whether you explicitly started a read-only transaction. If ordinary sessions are also read-only, verify the writable entry and candidate hosts |
| `default_version` exists, `installed_version` is null and query three returns no row | The extension is available on the server. Have an authorized administrator confirm the database and run `CREATE EXTENSION IF NOT EXISTS vector;` in that database |
| Neither the available nor the enabled extension is listed | Check the actual server and PostgreSQL version. Have the database team prepare the matching extension files on the relevant hosts |
| Query three returns a row but the final query returns no row or a false value | Prepare the target schema or fix grants. Keep the application database intact |
| `28000`, `28P01` or TLS handshake failure | Check access rules for each member’s source address, credentials or TLS support and certificate trust respectively. The application does not silently fall back to plaintext |

The application checks `pg_extension` in the connected database. The prompt to install pgvector means the lookup did not find its `vector` entry. The `pg_available_extensions` query above is an additional operator check.

## Verify the result

Repeat the read-only check. On a licensed installation verify the model, index an online source, run a text search and play a matching recording. For HA repeat the search after a standby takes over. Check connectivity, license, index data and playback separately. See [intelligent search](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--intelligent-search) and [HA readiness troubleshooting](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--ha-readiness).
