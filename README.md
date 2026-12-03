Most of what I build starts as a script for my own setup, usually because something annoyed me twice. What holds up in daily use gets published here.

## Projects

### [dsh-unthrottle](https://github.com/koopmannleon19977-cmyk/dsh-unthrottle)

A plugin for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). It adds model routes from your API keys or from subscription plans you already pay for, plus a `pool` route that fails over to the next model when one is rate limited, out of quota or down.

<a href="https://github.com/koopmannleon19977-cmyk/dsh-unthrottle"><img src="https://raw.githubusercontent.com/koopmannleon19977-cmyk/dsh-unthrottle/main/docs/cockpit.png" alt="Unthrottle cockpit in DeepSeek Harness: one tile per provider with its route state, and a failover pool" width="720"></a>

```sh
dsh plugin --profile <profile> add dsh-unthrottle
```

JavaScript · MIT · [npm](https://www.npmjs.com/package/dsh-unthrottle) · [releases](https://github.com/koopmannleon19977-cmyk/dsh-unthrottle/releases)

## Latest releases

<!-- releases:start -->
- [dsh-unthrottle v1.5.0](https://github.com/koopmannleon19977-cmyk/dsh-unthrottle/releases/tag/v1.5.0) · 2026-12-03
- [dsh-unthrottle v1.4.1](https://github.com/koopmannleon19977-cmyk/dsh-unthrottle/releases/tag/v1.4.1) · 2026-12-02
- [dsh-unthrottle v1.4.0](https://github.com/koopmannleon19977-cmyk/dsh-unthrottle/releases/tag/v1.4.0) · 2026-12-02
- [dsh-unthrottle v1.3.1](https://github.com/koopmannleon19977-cmyk/dsh-unthrottle/releases/tag/v1.3.1) · 2026-12-01
- [dsh-unthrottle v1.3.0](https://github.com/koopmannleon19977-cmyk/dsh-unthrottle/releases/tag/v1.3.0) · 2026-11-30
<!-- releases:end -->

## Not public yet

- **searchd**: self-hosted search gateway for AI agents, with meta-search, reranking and caching.
- **deepgrep**: one search tool for web, docs and code, written in Rust.

## Contact

[@0x0racle_ on X](https://x.com/0x0racle_). Questions and bug reports about dsh-unthrottle go to its [issue tracker](https://github.com/koopmannleon19977-cmyk/dsh-unthrottle/issues).
