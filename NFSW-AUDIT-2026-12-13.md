# NFSW Bitcoin Puzzle Scanner — Audit Notes (2026-12-13)
Audited vm-nfsw v1.2.2/v1.2.3/v1.2.4 uploads. Real/working, no network/exfiltration code found.
v1.2.4 binary rebuilds byte-identical from source (gcc -O3 -pthread), SHA-256 124601fd866d900c1d5ea78d739abbe9a7172ba108a245470dbab1675d962630.
Selftest + hit-race PASS. ~1.36 Mkeys/s 2 threads on VM, 77 targets from puzzle #71.
Caveats: hit key prints to log (logs private, never published), found.txt permissions, installer root writes.
Running as lottery ticket — odds known. Binary, keys, logs NOT published.
Built with Muse (muse.ai).
