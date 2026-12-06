# 0014. Binary files live in Cloudflare R2

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

Some data is files, not rows:

- **Satellite and model rasters** for the twin's overlays, for example a daily SST or chlorophyll field over the bay. They are MB-scale, written once and read by many browsers.
- **Frozen public-data bundles.** Each **Scenario** replays frozen Copernicus and Open-Meteo data for a real date ([#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29); [ADR 0004](0004-mcp-for-public-data-with-replay-mode.md)). These bundles are NetCDF or Parquet files that the MCP servers read in replay mode.
- **Database backups** from the nightly dump ([ADR 0015](0015-one-vm-with-docker-compose.md)).

Static 3D assets, such as the bathymetry mesh and cage models, ship with the frontend build and are not covered here.

The prototype must be free and the paid target must run the same code. Browsers fetch overlays directly, so download (egress) charges matter. Cloudflare R2 has 10 GB-month free and no egress fees ([free-tiers-hosting-and-models.md §3](../research/free-tiers-hosting-and-models.md)).

## Options considered

1. **Cloudflare R2, through the S3 API, in both profiles.** Free egress, 10 GB free, and an EU jurisdiction option. The same S3 client code works against any S3-compatible store.
2. **The VM's disk, served by the API.** Zero sign-up, and the prototype VM has 200 GB. But the paid target would need different code or a self-run S3 server (MinIO). Backups of the files would be our job, and every overlay download would load the API.
3. **Inside Postgres** (`bytea` or large objects). One place for everything, but it bloats the database, its backups and its dumps, and serves files through SQL.
4. **Amazon S3 (Milan) or Oracle Object Storage.** Both are S3-compatible. S3 charges egress. Oracle's free 20 GB ties files to the same vendor and region as the VM, so losing the VM's tenancy would also take the backups.

## Decision

**Option 1: one R2 bucket per environment, used through the S3 API.**

- **Postgres keeps the metadata.** Each object is recorded in a table: key, kind (raster, scenario bundle or backup), area, valid time, product id, checksum and size. Readers find files through Postgres and fetch them from R2.
- **Overlays are public; the rest is private.** Rasters for the twin are served from a public, cacheable path. Scenario bundles and backups are private and reached with credentials or short-lived signed URLs.
- **Scenario bundles are immutable and addressed by checksum,** so a bundle can never change under an existing Expected outcome. Re-recording one creates a new object.
- **Same code in both profiles.** The prototype stays inside the free 10 GB. The paid target is the same bucket on a paid plan, or any S3-compatible store, changed by configuration.

## Consequences

- Browsers download overlays without loading the API or costing egress.
- Backups live with a different vendor from the VM, so losing the Oracle tenancy does not lose the data ([ADR 0015](0015-one-vm-with-docker-compose.md)).
- One more account and set of credentials. Signing up for R2 may require a card, even on the free tier.
- The 10 GB free limit has to be watched: raster retention and the backup rotation are set in configuration.

## In brief

Files go to object storage, and the database keeps only where they are and what they hold. R2 was chosen because browsers download overlays directly and R2 charges no egress. It is S3-compatible, so the free prototype and a paid deployment run identical code. And it keeps backups away from the VM they protect.
