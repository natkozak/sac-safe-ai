# sac-safe.ai

Website for SAC-SAI, a Sacramento hub for safe AI. Served by GitHub Pages at https://sacsafe.ai.

## Editing (no setup needed)


| To change... | Edit this file |
|---|---|
| Page text (sections, upcoming events) | `index.md` (Markdown: `## Heading`, `**bold**`, `- bullet`, `[link text](https://...)`) |
| Name, Luma / Signal / email links | `_config.yml` (a blank `""` link hides it) |
| Page structure and the CSS | `_layouts/default.html` |

## One-time setup

1. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`. Save.
2. **Settings → Pages → Custom domain**: should already show `sacsafe.ai` (from the `CNAME` file).
3. **DNS for sacsafe.ai** at the domain registrar:

   | Type | Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | AAAA | @ | 2606:50c0:8000::153 |
   | AAAA | @ | 2606:50c0:8001::153 |
   | AAAA | @ | 2606:50c0:8002::153 |
   | AAAA | @ | 2606:50c0:8003::153 |
   | CNAME | www | `<github-username-or-org>.github.io` |

   Delete any existing "parking" A/CNAME records on `@` and `www` first.
4. Once DNS has propagated (minutes to a few hours), go back to **Settings → Pages** and tick **Enforce HTTPS**.

## Preview locally (optional)

```
gem install bundler jekyll
jekyll serve
```
then open http://localhost:4000.
