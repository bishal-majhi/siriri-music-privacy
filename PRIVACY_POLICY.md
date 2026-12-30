# Privacy Policy — Siriri Music

**Effective Date:** December 30, 2026  
**Package:** `app.siriri.music`  
**Developer:** Bishal Majhi  
**Contact:** siriricreative@gmail.com

Siriri Music is a local, privacy-first Android music player built so your audio library stays on your device. We do not operate user accounts, analytics servers, or cloud music storage, and the app does **not** include music downloading or BitTorrent/peer-to-peer features.

## 1. Local Audio & Storage Permissions
Siriri Music requests `READ_MEDIA_AUDIO` (Android 13+) or `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` (Android 8–12) solely to scan, index, display, and play audio files already stored on your device, and to save portable `.m3u` playlists. Library metadata, play counts, and preferences stay inside a local SQLite database and app-private storage (excluded from Android cloud backup).

## 2. Advertising & Consent (Google AdMob & UMP)
Siriri Music displays ads served by **Google AdMob** and uses Google's **User Messaging Platform (UMP)** to collect and respect consent where required by law (such as in the EEA, UK, and Switzerland).
- Google AdMob may collect device identifiers (including the Android Advertising ID), IP address, app interaction events, and diagnostic signals to serve, measure, and prevent fraud on ads.
- You can manage or revoke ad consent anytime under **Settings → Privacy → Ad privacy options** (when applicable in your region).
- Google Privacy Policy: https://policies.google.com/privacy
- How Google uses ads data: https://policies.google.com/technologies/ads

## 3. Optional Online Metadata Features (Opt-In Only)
Both online metadata features are **disabled by default** and never transmit audio files or file paths:
- **Album Artwork Lookup (Opt-In):** Only if you enable **Settings → Auto-download album art**, Siriri Music sends the cleaned artist, album, and/or track title over HTTPS to the **Apple iTunes Search API** (`https://itunes.apple.com`) and, as a fallback, **MusicBrainz / Cover Art Archive** (`https://musicbrainz.org`, `https://coverartarchive.org`) to download and cache missing cover images locally.
- **Synced Lyrics Lookup (Opt-In):** Only if you enable **Settings → Online lyrics lookup (LRCLIB)**, Siriri Music sends song title, artist, album, and duration over HTTPS to `https://lrclib.net` when no embedded or sidecar `.lrc` exists.
- Siriri Music does **not** upload audio files, download songs, host music, or support BitTorrent / `magnet:` links.

## 4. Data Retention & Deletion
All app-private data (library index, preferences, and cached artwork) is deleted immediately when you clear app storage or uninstall Siriri Music. You can also clear cached artwork anytime inside **Settings → Artwork cache → Clear**. Portable `.m3u` playlists saved in `Music/Siriri Music/Playlists/` remain on your device until you delete them.

## 5. Children's Privacy
Siriri Music is not directed to children under 13 and does not knowingly collect personal information from children.

## 6. Contact
For privacy questions or requests, email **siriricreative@gmail.com**.
