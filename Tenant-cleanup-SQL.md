Below will clean tenant data. Note: linked providers will not be cleaned.

```sql
BEGIN;

DO $$
DECLARE
    v_tenant_id text := 'REPLACE_WITH_TENANT_ID';
BEGIN
    IF btrim(v_tenant_id) = '' THEN
        RAISE EXCEPTION 'tenant ID must not be empty';
    END IF;

    IF NOT EXISTS (
        SELECT 1
        FROM finance_tenants tenant
        WHERE tenant.id = v_tenant_id
    ) THEN
        RAISE EXCEPTION 'tenant % does not exist', v_tenant_id;
    END IF;

    -- Remove unfinished provider-link attempts, but preserve linked providers.
    DELETE FROM finance_pending_bank_link_starts pending
    WHERE pending.tenant_id = v_tenant_id;

    -- Remove current provider source data.
    DELETE FROM finance_provider_snapshots snapshot
    WHERE snapshot.tenant_id = v_tenant_id
       OR snapshot.connection_id IN (
            SELECT connection.id
            FROM finance_bank_connections connection
            WHERE connection.tenant_id = v_tenant_id
       );

    -- Remove provider transaction identity and sync history.
    DELETE FROM finance_provider_transaction_matches match
    WHERE match.connection_id IN (
        SELECT connection.id
        FROM finance_bank_connections connection
        WHERE connection.tenant_id = v_tenant_id
    );

    DELETE FROM finance_provider_sync_state_journal_records journal
    WHERE journal.connection_id IN (
        SELECT connection.id
        FROM finance_bank_connections connection
        WHERE connection.tenant_id = v_tenant_id
    );

    DELETE FROM finance_bank_connection_sync_runs run
    WHERE run.connection_id IN (
        SELECT connection.id
        FROM finance_bank_connections connection
        WHERE connection.tenant_id = v_tenant_id
    );

    DELETE FROM finance_balance_snapshots snapshot
    WHERE snapshot.connection_id IN (
        SELECT connection.id
        FROM finance_bank_connections connection
        WHERE connection.tenant_id = v_tenant_id
    );

    -- Remove provider-account mappings.
    DELETE FROM finance_connection_provider_accounts mapping
    WHERE mapping.connection_id IN (
        SELECT connection.id
        FROM finance_bank_connections connection
        WHERE connection.tenant_id = v_tenant_id
    );

    -- Remove CSV import history.
    DELETE FROM finance_csv_import_row_outcomes outcome
    WHERE outcome.import_id IN (
        SELECT import.id
        FROM finance_csv_imports import
        WHERE import.tenant_id = v_tenant_id
    );

    DELETE FROM finance_csv_imports import
    WHERE import.tenant_id = v_tenant_id;

    -- Remove transaction/tag relationships before their parent records.
    DELETE FROM finance_transaction_tags assignment
    WHERE assignment.transaction_id IN (
        SELECT transaction.id
        FROM finance_transactions transaction
        WHERE transaction.tenant_id = v_tenant_id
    )
    OR assignment.tag_id IN (
        SELECT tag.id
        FROM finance_tags tag
        WHERE tag.tenant_id = v_tenant_id
    );

    -- Remove the normalized ledger.
    DELETE FROM finance_transactions transaction
    WHERE transaction.tenant_id = v_tenant_id;

    DELETE FROM finance_accounts account
    WHERE account.tenant_id = v_tenant_id;

    DELETE FROM finance_categories category
    WHERE category.tenant_id = v_tenant_id;

    DELETE FROM finance_tags tag
    WHERE tag.tenant_id = v_tenant_id;

    -- Preserve linked providers and encrypted secrets, but force initial sync.
    UPDATE finance_bank_connections connection
    SET last_sync_job_id = '',
        last_sync_started_at = NULL,
        last_successful_sync_at = NULL,
        last_sync_error = '',
        updated_at = CURRENT_TIMESTAMP
    WHERE connection.tenant_id = v_tenant_id;

    RAISE NOTICE 'Finance data reset for tenant %', v_tenant_id;
END
$$;

COMMIT;
```