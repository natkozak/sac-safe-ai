# sac-safe.ai

Website for SAC-SAI, a Sacramento hub for safe AI. Served by GitHub Pages at https://sac-safe.ai.

## Editing (no setup needed)

Everything can be edited in the GitHub web interface: open a file, click the pencil icon, edit, then **Commit changes**. The live site updates about a minute later.

| To change... | Edit this file |
|---|---|
| Page text (sections, upcoming events) | `index.md` (Markdown: `## Heading`, `**bold**`, `- bullet`, `[link text](https://...)`) |
| Name, tagline, Luma / Discord / Signal / email links | `_config.yml` (a blank `""` link hides its button) |
| Colors and fonts | `assets/style.css` |
| Page structure (header, buttons, footer) | `_layouts/default.html` |

## One-time setup

1. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`. Save.
2. **Settings → Pages → Custom domain**: should already show `sac-safe.ai` (from the `CNAME` file).
3. **DNS for sac-safe.ai** at the domain registrar:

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
5. **sacramento-safe.ai**: GitHub Pages serves one custom domain per repo, so set this one up as a **301 URL redirect / forwarding** to `https://sac-safe.ai` in the registrar's dashboard.

## Preview locally (optional)

```
gem install bundler jekyll
jekyll serve
```
then open http://localhost:4000.
