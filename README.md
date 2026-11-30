# SNISPF-HJ-Configurator

A single-file, browser-based config builder for the `snispf-hj` DPI-bypass tool. `index.html` is a self-contained dark-themed UI with Persian labels; it emits a JSON config plus the command line to run it (`snispf-hj --config config.json`, optionally `--verbose` / `--quiet`). The `snispf-hj` binary itself is not in this repo.

## Stack and use

Static HTML + CSS + vanilla JavaScript, with no build step or package manifest. Open `index.html` in a browser (or serve the directory statically). JetBrains Mono from Google Fonts and the Tabler icons webfont are loaded from CDNs.

## What it configures

- **Network**: listen host/port (defaults `0.0.0.0:40443`), connect port (443) and a legacy single IP/SNI pair mode.
- **Pool**: `CONNECT_IPS` / `FAKE_SNIS` lists with Cloudflare IP and suggested-SNI presets, bulk import, active slots, health-check interval/timeout/probe count, loss/dead thresholds, draining and eviction.
- **Discovery / recycle**: dynamic IP discovery from Cloudflare CIDRs (batch, interval, probes, timeout, minimum success rate, max IPs) and quarantine/recycling of evicted IPs.
- **Bypass**: fragment strategies (`sni_split`, `half`, `multi`, `tls_record_frag`), fake-SNI methods (`prefix_fake`, `postfix_fake`, `custom`), TTL trick and a raw-socket toggle.
- **Output**: syntax-highlighted JSON with optional comments, plus copy/download config and copy-command buttons.

## Status

One HTML file, no tests, no CI and no license file before this backfill; MIT added.
