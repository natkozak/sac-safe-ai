# sacsafe.ai

Website for SAC-SAI, a Sacramento hub for safe AI. Served by GitHub Pages at https://sacsafe.ai.

## Editing (no setup needed)


| To change... | Edit this file |
|---|---|
| Page text (sections, upcoming events) | `index.md` (Markdown: `## Heading`, `**bold**`, `- bullet`, `[link text](https://...)`) |
| Name, Luma / Signal / email links, mailing list form endpoint | `_config.yml` (a blank `""` link hides it) |
| Page structure and the CSS | `_layouts/default.html` |

## Mailing list form

The signup form (name, email, zip code) only appears once `mailing_list_action` in `_config.yml` is set. Since this is a static site, submissions go to an outside form service: for example, create a form at [Formspree](https://formspree.io), copy its endpoint URL (`https://formspree.io/f/...`), and paste it in. Signups then show up in that service's dashboard, where they can be exported.

## Preview locally (optional)

```
gem install bundler jekyll
jekyll serve
```
then open http://localhost:4000.
