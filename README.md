# Achyls Wu

Independent builder focused on minimalist software, security-first infrastructure, and bespoke typography.  
Most active projects currently live in private repositories while in development.

## Current Work

- **Achyls Mail** — [mail.achyls.com](https://mail.achyls.com/) *(invite-only, private repo)*  
  A minimalist, security-first email platform built from scratch for speed, clarity, and privacy:
  - **Core engine (Go):** single-binary mail architecture covering SMTP/IMAP transport, native IPREV/SPF/DKIM/DMARC verification, dual-path outbound failover, Argon2id + TOTP 2FA, SQLite WAL + FTS5 instant search, and SHA-256 deduplicated `.eml` storage.
  - **Web client (React 19 · TypeScript · Vite · Tailwind CSS):** bilingual interface with real-time WebSocket sync, sandboxed reading with default tracker blocking, bulk triage workflows, and `Morning Mist` / `Nocturne Mist` paper themes.
- **Achyls Display** *(custom typeface)*  
  Original OpenType serif display font (`400` / `500` / `600`, CFF `.otf` & `.woff2`) compiled with Python (`fontTools` + `skia-pathops`), featuring boolean-welded cubic Bézier outlines, `GPOS` kerning, CFF hinting, and lining tabular figures.
- **Achyls** — [achyls.com](https://achyls.com/) *(under construction)*  
  Home site and index for upcoming projects.

## Links

- Web: [achyls.com](https://achyls.com/)
- Mail: [mail.achyls.com](https://mail.achyls.com/)
- X: [@AchylsWu](https://x.com/AchylsWu)
