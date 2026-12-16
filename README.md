# mikeprivette.com

Mike Privette’s personal site and writing on cybersecurity markets. Hugo renders the site from Markdown and custom HTML templates. GitHub Pages hosts it at [mikeprivette.com](https://mikeprivette.com/).

## Repository structure

| Path | Purpose |
| --- | --- |
| [hugo.toml](hugo.toml) | Site settings, including the base URL, title, default description, and RSS feeds. |
| [content/](content/) | Markdown articles and page metadata. Each `_index.md` holds metadata for the homepage or a section. |
| [archetypes/writing.md](archetypes/writing.md) | Starting front matter for new articles. |
| [layouts/](layouts/) | Page templates for the homepage, writing, and 404 page. The [base template](layouts/_default/baseof.html) loads [shared partials](layouts/partials/) for metadata, CSS, analytics, and the theme toggle. |
| [static/](static/) | Files copied directly into the published site, including the custom-domain `CNAME` and social preview image. |
| [\_archive/](_archive/) | Files from the previous Jekyll site. |
| `public/` | Generated site output. Git ignores this directory. |

## Edit the homepage

Edit the copy and links for About, Work, Now, Previously, Subscribe, and Elsewhere in [layouts/index.html](layouts/index.html). The Writing section in that template pulls in up to three posts automatically.

## Write an article

Edit an existing Markdown file in [content/writing/](content/writing/), or run this command from the repository root to create one.

```sh
hugo new writing/my-post.md
```

Open `content/writing/my-post.md`. Set the title, date, and description in the front matter, then write the article below the closing `---`. New posts default to `draft: false`. Set `draft: true` while working and switch it back to `false` when ready to publish.

To change how posts appear, edit the [writing index template](layouts/writing/list.html) for `/writing/` or the [article template](layouts/writing/single.html) for individual posts.

## Preview locally

Install Hugo Extended. The deployment workflow uses version `0.155.3`. From the repository root, start the live preview with drafts included.

```sh
hugo server -D
```

Open [localhost:1313](http://localhost:1313/). Hugo reloads the page as you save changes. To check the production build, run `hugo --gc --minify`. This writes the site to `public/` and excludes drafts.

## Deploy

Push or merge your changes to `master`. The [GitHub Actions workflow](.github/workflows/hugo.yml) builds the site with Hugo and deploys `public/` to GitHub Pages. To redeploy manually, open the repository’s **Actions** tab, select **Deploy Hugo site to Pages**, and choose **Run workflow** on `master`.
