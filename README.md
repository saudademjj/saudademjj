<p align="center">
  <a href="https://saudade.me/">
    <img src="https://img.shields.io/badge/Website-saudade.me-09090B?style=flat-square&labelColor=0066CC" alt="saudade.me" />
  </a>
</p>

Building small, fast open-source software in **Rust**, **TypeScript**, and **Go**: game AI agents, desktop apps, and developer tools.

## Open-Source Products

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/saudademjj/factorio-ai-commander-space-age">
        <img src="https://raw.githubusercontent.com/saudademjj/factorio-ai-commander-space-age/main/docs/assets/social-preview.png" width="100%" alt="Factorio AI Commander" />
      </a>
      <h3><a href="https://github.com/saudademjj/factorio-ai-commander-space-age">Factorio AI Commander</a></h3>
      <p>AI engineer teammate for <em>Factorio 2.1</em> and <em>Space Age</em>, rewritten in Rust (<code>fai</code> / <code>fai-mcp</code> + <code>factorio_ai_bridge</code> Lua mod). Solves recipe ratios with a linear program, routes belts 29× faster than the Python version, and builds in-game without cheats from chat or any MCP client.</p>
      <p>
        <a href="https://github.com/saudademjj/factorio-ai-commander-space-age/releases/latest"><img src="https://img.shields.io/github/v/release/saudademjj/factorio-ai-commander-space-age?style=flat-square&color=D97706&labelColor=09090B" alt="Factorio AI Commander Release" /></a>
        <img src="https://img.shields.io/badge/Rust-09090B?style=flat-square&logo=rust&logoColor=fff" alt="Rust" />
        <img src="https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=fff" alt="Lua" />
        <img src="https://img.shields.io/badge/MCP-09090B?style=flat-square" alt="MCP" />
      </p>
      <p><a href="https://github.com/saudademjj/factorio-ai-commander-space-age/releases/latest">Download</a> · <a href="https://github.com/saudademjj/factorio-ai-commander-space-age/blob/main/docs/BENCHMARKS.md">Benchmarks</a> · <a href="https://github.com/saudademjj/factorio-ai-commander-space-age/wiki">Wiki</a> · <a href="https://github.com/saudademjj/factorio-ai-commander-space-age">Repository</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/saudademjj/islet-launcher">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/saudademjj/islet-launcher/main/docs/images/en/home-dark.png" />
          <img src="https://raw.githubusercontent.com/saudademjj/islet-launcher/main/docs/images/en/home-light.png" width="100%" alt="Islet Launcher" />
        </picture>
      </a>
      <h3><a href="https://github.com/saudademjj/islet-launcher">Islet (草岛)</a></h3>
      <p>Small, fast, cross-platform launcher for Minecraft: Java Edition built with Rust and Tauri (5 MB Windows installer). Modrinth &amp; CurseForge mod management, encrypted Scaffolding (<code>U/</code>) peer-to-peer multiplayer, and automated crash diagnosis.</p>
      <p>
        <a href="https://github.com/saudademjj/islet-launcher/releases/latest"><img src="https://img.shields.io/github/v/release/saudademjj/islet-launcher?style=flat-square&color=0D6B4E&labelColor=09090B" alt="Islet Release" /></a>
        <img src="https://img.shields.io/badge/Rust-09090B?style=flat-square&logo=rust&logoColor=fff" alt="Rust" />
        <img src="https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=000" alt="Tauri" />
      </p>
      <p><a href="https://saudade.me/islet-launcher/?lang=en">Website</a> · <a href="https://github.com/saudademjj/islet-launcher/releases/latest">Download</a> · <a href="https://github.com/saudademjj/islet-launcher">Repository</a></p>
    </td>
  </tr>
</table>

## More Projects

| Project | Summary | Stack |
|---|---|---|
| [pingshui-gpt](https://github.com/saudademjj/pingshui-gpt) | Character-level Chinese classical poetry GPTs trained from scratch (29.4M to 185.1M parameters), with constrained decoding for strict Pingshui rhyme ([weights](https://huggingface.co/lixdj/pingshui-gpt)) | PyTorch · FastAPI |
| [message](https://github.com/saudademjj/message) | Zero-knowledge E2E encrypted chat relay using client-side X3DH, Double Ratchet (P-256), and AES-GCM | Go · WebSocket · React 19 · Web Crypto |
| [drizzle-migration-guard](https://github.com/saudademjj/drizzle-migration-guard) | GitHub Action that detects Drizzle ORM migration collisions and explains them directly in pull requests ([release](https://github.com/saudademjj/drizzle-migration-guard/releases/latest)) | TypeScript · GitHub Actions |
| [luopan](https://github.com/saudademjj/luopan) | Budget-first, source-verified travel itinerary planning skill for AI agents ([site](https://saudade.me/luopan/)) | Agent Skills · Markdown |
| [endless-puzzle-maze](https://github.com/saudademjj/endless-puzzle-maze) | Zero-dependency 16×16 pixel 2D logic maze with modular room generation ([live](https://saudade.me/endless-puzzle-maze/)) | JavaScript · Canvas |

## Selected Open-Source Contributions

- **[libarchive/libarchive](https://github.com/libarchive/libarchive)**: bounded 7zip `numPackStreams` against remaining header bytes before `calloc` ([#3943](https://github.com/libarchive/libarchive/pull/3943)) and included `name_pad` in cpio filename read-ahead ([#3940](https://github.com/libarchive/libarchive/pull/3940))
- **[c-ares/c-ares](https://github.com/c-ares/c-ares)**: fixed `ares_dns_parse` to accept valid 0-octet CAA record values per RFC 8659 ([#1454](https://github.com/c-ares/c-ares/pull/1454))
- **[lance-format/lance](https://github.com/lance-format/lance)**: computed per-version reach for fragment-reuse index cleanup ([#11600](https://github.com/lance-format/lance/pull/11600))
- **[nushell/nushell](https://github.com/nushell/nushell)**: replaced `Span::unknown()` with accurate source spans in `semver` bump errors ([#19675](https://github.com/nushell/nushell/pull/19675))
- **[markedjs/marked](https://github.com/markedjs/marked)**: preserved lexer state across quoted list continuations ([#4290](https://github.com/markedjs/marked/pull/4290)) and allowed zero-padded ordered lists starting at 1 to interrupt paragraphs ([#4291](https://github.com/markedjs/marked/pull/4291))
- **[super-productivity/super-productivity](https://github.com/super-productivity/super-productivity)**: persisted repaired archive snapshots after hydration ([#12198](https://github.com/super-productivity/super-productivity/pull/12198)), kept unparseable synced task rows ([#12199](https://github.com/super-productivity/super-productivity/pull/12199)), and added schedule drag timespan preview ([#6885](https://github.com/super-productivity/super-productivity/pull/6885))
- **[orhun/git-cliff](https://github.com/orhun/git-cliff)**: split environment path lists properly for `clap` argument parsing ([#1450](https://github.com/orhun/git-cliff/pull/1450))
