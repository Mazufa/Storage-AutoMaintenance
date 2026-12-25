# Targeted source audit — 2026-12-25

Status: partial static review, not exhaustive; no runtime tests. All six repository roots inspected. Primary GPL v3 license, DiskMaster and Scrutiny MIT, smartmontools COPYING GPL v2, openSeaChest MPL 2.0 plus additional terms verified. DiskScan LGPL 2.1 declared in README; full license text pending.

## Findings
- DiskMaster requirements.txt: PySide6>=6.5 and psutil>=5.9; pin versions. core/surface.py (51918706e011dc420f606241f4383283551cfe31) contains cancellation and block classification; core/rawio.py (c6a23636c424815985e983dde34c84353b5b4de7) raw reader; core/collector.py routes tests; core/smartctl.py has timeouts and JSON; core/history.py SQLite with cross-thread connection; core/models.py device UID; ui/worker.py Qt threads. Review identity, locking, cancellation latency and error propagation before reuse. core/notify.py supports command execution and network delivery: exclude arbitrary command hooks from privileged service. Repair modules excluded from automation.
- DiskScan diskscan.py (781496dbd1b04cbcad7222248a4d86f9dae4f843): binary read mode, continuous loop, idle throttling, fixed 512-byte error skip. Validate 4Kn alignment, bounded jobs, error handling, checkpoints and cancellation. Do not deploy unchanged.
- smartmontools src and src/os_win32 inventoried; Windows daemon and installer source present. Use separate pinned executable and parse structured output; verify bitmask exit codes and device routing. File-level license and full source audit pending.
- openSeaChest .gitmodules (ffbef0c9bfe85bd5bc3990b9f200fba79fb15251): four dependencies opensea-common, opensea-transport, opensea-operations, opensea-jsonformat. Audit pinned submodules and additional licenses. Restrict adapter to read-only diagnostics.
- Scrutiny go.mod (2404b8a1d1f8751f0f28e4a0758de63d5d4950ea): Go 1.27.2 declared, InfluxDB, SQLite, Gin, notification dependencies. Verify toolchain availability and dependency advisories. Collector and webapp directories inventoried. Optional separate service, not core dependency.

## Release blockers
Full pinned tree review, dependency/SBOM and vulnerability audit, license obligations, mock tests, Windows hardware tests and Storage Spaces topology verification remain open. No production deployment. Sources are the corresponding files in the Mazufa forks; blob hashes above identify selected inspected files, not complete repository revisions.
