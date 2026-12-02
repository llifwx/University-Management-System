# AI Usage Log — Backup, Restore & Benchmarking (`ops/backup/`)

This document records how AI assistance was used to design, implement, and verify the PostgreSQL backup, restore, and benchmarking tooling in `ops/backup/`.

## Scope of AI-Assisted Work

1. **Automated Backup & Retention (`ops/backup/smart_backup.sh`)**
   - Implemented custom-format PostgreSQL dumps (`pg_dump -Fc`) inside the `postgres` Docker Compose service.
   - Added immediate archive integrity verification (`pg_restore --list`) and 7-day local retention cleanup (`find ... -mtime +7 -delete`).

2. **Disaster Recovery & Verification (`ops/backup/restore.sh`, `ops/backup/counts.sql`, `ops/backup/demo.sh`)**
   - Built an interactive restore script with explicit `YES` confirmation, `createdb` fallback, `pg_restore --clean --if-exists --no-owner`, `backend` service restart, `/ready` health-check polling, and per-table row-count verification via `ops/backup/counts.sql`.
   - Created `ops/backup/demo.sh` for end-to-end disaster simulation (`drop` -> `restore` -> `diff` row counts).

3. **Performance & Compression Benchmarking (`ops/backup/measure.sh`, `ops/backup/bench.sh`, `ops/backup/bench_z.sh`)**
   - `measure.sh`: Repeated backup/drop/restore timing runs (`ops/backup/results/timings.csv`, ~0.2s backup, ~3.0–3.1s restore, 31 KB dump, `counts_match=YES`).
   - `bench.sh`: Synthetic scale benchmark across 10k–1M rows comparing `-Fc`, `-Fc -Z0`, and `-Fd -j 4` (`ops/backup/results/bench.csv`).
   - `bench_z.sh`: Compression level comparison (`-Z 0, 1, 3, 6, 9`) on 1M rows (`ops/backup/results/bench_z.csv`), showing `-Z 1` achieves 42 MB in 0.6s vs 41 MB in 1.7s at `-Z 6`.

## Human Review & Verification

- All scripts were executed and verified locally against the Docker Compose `postgres` and `backend` services by the author (`RR`).
- Benchmark CSV outputs (`ops/backup/results/*.csv`) and restore row-count checks were generated from actual local runs.
