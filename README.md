# Jellyfin Homelab

Self-hosted 16TB media platform with an automated ingest, screening, and delivery pipeline. Built and maintained end-to-end on Windows: hardware, configuration, network access, and automation.

**What this demonstrates**
- Hardware assembly, repair, and technical-debt management - full ground-up rebuild of the host (CPU, GPU, RAM, storage, PSU, cabling, airflow)
- Systems thinking - multi-stage pipeline with quality gates and metadata enrichment
- Secure remote access - Cloudflare Tunnel, no open ports on the host network
- Diagnosis under uncertainty - intermittent PSU failure isolated via controlled testing and history analysis (see [docs/reliability-log.md](docs/reliability-log.md))
- Documentation-first - every fix is written down so the next person can reproduce it

**Architecture (high level)**

```
[Wanted lists]  Radarr / Sonarr / Lidarr
       ->
[Index]         Prowlarr (aggregated sources)
       ->
[Acquire]       NZBGet / qBittorrent / slskd
       ->
[Screen]        Trusted release groups + resolution targets (fidelity vs. storage balance)
       ->
[Library]       Jellyfin (collation, metadata, playback)
       ->
[Access]        Cloudflare Tunnel (off-network, no open ports)
```

Metadata sources: TMDB, TVDB, MusicBrainz, AniDB (selected by content type).

**Library scale**
- 200+ feature-film folders, 60+ series, 50+ music artists, plus an ebook shelf that doubles as a study library

**Currently studying**
- CompTIA A+ (courseware in progress; Network+ and Security+ next)

**Docs**
- [Architecture](docs/architecture.md) | [Reliability log](docs/reliability-log.md) | [Remote access](docs/remote-access.md) | [Quality standards](docs/quality-standards.md)
