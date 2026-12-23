# Architecture

High-level pipeline (stages run on a single Windows host):

1. **Wanted lists** - Radarr (movies), Sonarr (TV), Lidarr (music) track desired library content.
2. **Indexing** - Prowlarr aggregates sources and feeds grabs to the download clients.
3. **Acquisition** - NZBGet (usenet), qBittorrent, slskd (peer-to-peer) pull releases.
4. **Screening** - quality gates enforce trusted release groups and resolution targets; fidelity is balanced against storage footprint.
5. **Library** - Jellyfin handles collation, metadata, and playback. Metadata is pulled from TMDB, TVDB, MusicBrainz, and AniDB depending on content type.
6. **Access** - Cloudflare Tunnel exposes the web interface to off-network users without opening ports on the host network.

**Design principles**
- Every stage is observable and recoverable; failed grabs are re-queued rather than lost.
- Documentation over tribal knowledge: every configuration decision is written down (this repo).
- Storage is a finite resource: quality standards cap resolution where the fidelity gain does not justify the footprint.
