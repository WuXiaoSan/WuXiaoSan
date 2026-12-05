# Achyls Wu

Independent builder working on self-hosted software, web interfaces, and bespoke typography.  
Most active projects currently live in private repositories while in development.

## Current Work

- **AchylsMail** — [mail.achyls.com](https://mail.achyls.com/) *(invite-only, private repo)*  
  Self-hosted custom domain email platform written from scratch:
  - **Core engine (Go):** single static binary covering SMTP MX (`STARTTLS`), SMTPS, Submission, IMAPS (`IDLE` / `MOVE` / `UIDPLUS`), SPF/DKIM/DMARC verification, dual-relay outbound failover, Argon2id + TOTP 2FA, SQLite WAL + FTS5 search, and SHA-256 deduplicated blob storage.
  - **Webmail (React 19 · TypeScript · Vite · Tailwind CSS):** bilingual client with real-time WebSocket sync, bulk mailbox controls, and `Morning Mist` / `Nocturne Mist` themes.
- **Achyls Display** *(custom typeface)*  
  Original OpenType serif display font (`400` / `500` / `600`, CFF `.otf` & `.woff2`) generated with Python (`fontTools` + `skia-pathops`), featuring boolean-welded cubic Bézier outlines, `GPOS` kerning, CFF hinting, and lining tabular figures.
- **Achyls** — [achyls.com](https://achyls.com/) *(under construction)*  
  Home site and index for upcoming projects.

## Links

- Web: [achyls.com](https://achyls.com/)
- Mail: [mail.achyls.com](https://mail.achyls.com/)
- X: [@AchylsWu](https://x.com/AchylsWu)
