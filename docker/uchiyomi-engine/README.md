# Uchiyomi engine image with Comix support

`ghcr.io/alekc/suwayomi-engine` is a drop-in replacement for `ghcr.io/angelosha/uchiyomi:engine-<pin>`:

- the server jar is built from this branch, which is
  [Suwayomi/Suwayomi-Server#2580](https://github.com/Suwayomi/Suwayomi-Server/pull/2580) on top of master r2512.
  It adds the Android classes the Comix extension's WebView needs.
- `CloudflareInterceptor` no longer treats a site's JSON 403/503 (no `cf-mitigated: challenge`) as a
  Cloudflare challenge. Comix answers `403 missing_token` and needs to see it to fetch its key.
- the runtime is the upstream preview image `v2.4.2512`, pinned by digest.
- `dex2jar/`, `Repack.java` and `guard.sha256` are copied unchanged from
  [AngeloSha/uchiyomi `engine/`](https://github.com/AngeloSha/uchiyomi/tree/db79ecc1/engine) (Apache-2.0, #501).
  They fix R8-built extensions such as the Keiyoushi runtime.

Built by `.github/workflows/uchiyomi-engine.yml` on every push to `comix`. Drop this image once a Suwayomi release
that contains #2580 is pinned by Uchiyomi.
