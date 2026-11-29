# Aurora Store for Ultranet

This is [Aurora Store](https://gitlab.com/AuroraOSS/AuroraStore) 4.8.4, licensed under the
GNU General Public License v3.0 or later (see LICENSE). It was modified by Ultranet on 2026-11-29.

Changes from the original:

1. **No certificate pinning** (`app/src/main/java/com/aurora/store/data/network/OkHttpClientModule.kt`).
   Filtered networks such as NetFree inspect HTTPS with their own root certificate, which is
   installed in the device's trusted store. Pinning rejected it, so downloads from
   play.googleapis.com failed. Connections are still verified against the trusted certificates.
2. A refused download is logged with its HTTP code and server
   (`app/src/main/java/com/aurora/store/data/work/DownloadWorker.kt`, `ULTRANET-DOWNLOAD`).
3. When a filter refuses Google Play's file server, the same download is fetched through
   Ultranet's relay (https://ultranet-relay.a0556773669.workers.dev), which only streams
   play.googleapis.com/download/by-token and stores nothing.
4. The version name is `4.8.4-ultranet3`, and the build is signed with Ultranet's key
   (`.github/workflows/build.yml`).

The complete source of every published APK is this repository at the matching release tag.
