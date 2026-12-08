# Argus database restore drill

Proves that the barman backups of `postgres-argus` can be restored. It rebuilds the database as
`postgres-argus-restore-test` (1 instance, 5Gi) from the `argus` ObjectStore. It only reads from the
backups: the test cluster has no WAL archiver, so it can never write into the real backup path. A
NetworkPolicy lets only the CloudNativePG operator connect to it.

Run it monthly, and after any change to the backup setup.

## Start

In `kubernetes/apps/argus/kustomization.yaml` add the line below, merge it, and wait for the
Kustomization to turn Ready:

    - ./argus-db-restore-drill/ks.yaml

    flux get ks argus-db-restore-drill -n argus
    kubectl -n argus get cluster postgres-argus-restore-test

Ready means the base backup and the archived WAL were restored and Postgres started. If it stays in
`Setting up primary` or a `-full-recovery` pod fails, read that pod's logs: that is a failed drill.

## Verify

The restored copy ends at the last archived WAL, so it may trail the live database by a few minutes
and counts a little lower are expected. Compare against the read-only replica, never the primary.

    R=$(kubectl -n argus get pod -l cnpg.io/cluster=postgres-argus,cnpg.io/instanceRole=replica -o name)
    T=pod/postgres-argus-restore-test-1

    # Row counts of the biggest tables, restored vs live
    Q="SELECT relname, n_live_tup FROM pg_stat_user_tables ORDER BY n_live_tup DESC LIMIT 15"
    kubectl -n argus exec $T -c postgres -- psql -d argus -c "$Q"
    kubectl -n argus exec $R -c postgres -- psql -d argus -c "$Q"

    # Exact counts and newest row for the key tables: products, holdings, price history,
    # portfolio history and the scraper's page log.
    Q="SELECT 'cm_products', count(*), max(updated_at)::text FROM cm_products
       UNION ALL SELECT 'holdings', count(*), max(updated_at)::text FROM holdings
       UNION ALL SELECT 'cm_price_guide_history', count(*), max(date)::text FROM cm_price_guide_history
       UNION ALL SELECT 'portfolio_snapshots', count(*), max(date)::text FROM portfolio_snapshots
       UNION ALL SELECT 'scrape_page_log', count(*), max(at)::text FROM scrape_page_log"
    kubectl -n argus exec $T -c postgres -- psql -d argus -c "$Q"
    kubectl -n argus exec $R -c postgres -- psql -d argus -c "$Q"

The drill passes when the counts are close, the newest `cm_price_guide_history` date is the same
day as (or one day behind) the live one, and the app role owns its tables:

    kubectl -n argus exec $T -c postgres -- psql -d argus -c "\dt"

## Stop

Remove the line again from `kubernetes/apps/argus/kustomization.yaml` and merge. The parent
prunes the Kustomization, which deletes the test cluster and its PVC. Check:

    kubectl -n argus get cluster,pvc | grep restore-test

Nothing should be left. Leaving it running costs a volume and a pod, and nothing else.
