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

Edit the homepage copy and links for Return on Security, The Signal, and the weekly briefing in [layouts/index.html](layouts/index.html). The Writing section lists up to three posts and always shows the **All writing** link to `/writing/`, even when there are no published posts.

## Breadcrumb navigation

The terminal-style breadcrumb above the page heading marks the current page with `aria-current="page"`.

| Page | Breadcrumb | Link behavior |
| --- | --- | --- |
| Homepage | `~/ mike.privette` | The prompt links to the homepage at `/`. |
| Writing index | `~/ mike.privette/writing` | `mike.privette` links home, and `writing` links to the current index at `/writing/`. |
| Individual post | `~/ mike.privette/writing/Hello World` | `mike.privette` links home, and `writing` returns to the index. The final segment displays the post’s title as plain text. |

## Write and publish a post

1. **Choose a file.** From the repository root, run `git switch master`. To finish the existing draft, open [content/writing/hello-world.md](content/writing/hello-world.md). For a new post, run `hugo new writing/my-post.md`, replacing `my-post` with the name you want in the URL.

2. **Write and preview.** Set the title, date, and description between the file’s opening and closing `---` lines. Write the article below them. New posts start with `draft: true`. You can commit and push unfinished posts to `master` with this setting. Hugo excludes drafts from the published site. Run `hugo server -D` and open the post from the [local writing index](http://localhost:1313/writing/).

3. **Publish.** When the article is ready, save it with `draft: false` and a date that has already arrived. Commit the Markdown file and push it to `master`. For the existing Hello World draft, the commands are:

   ```sh
   git add -- content/writing/hello-world.md
   git commit -m "Publish Hello World"
   git push origin master
   ```

   For a different article, substitute its filename and title. If you work on a branch, merging the commit into `master` also triggers deployment.

4. **Check the live post.** Once **Deploy Hugo site to Pages** succeeds in GitHub Actions, open the [live writing index](https://mikeprivette.com/writing/) and follow the article link. For `hello-world.md`, the default post URL is `https://mikeprivette.com/writing/hello-world/`.

For a post with screenshots, keep the images alongside the post in a page bundle (for example, `content/writing/my-post/index.md` and `content/writing/my-post/ratings.jpg`). The [Thanksgiving post](content/writing/thanksgiving-wine/index.md) links each screenshot to the original and works the relevant scores and prices into the story. Follow the [desktop and mobile preview checks](AGENTS.md) before publishing.

To change how posts appear, edit the [writing index template](layouts/writing/list.html) for `/writing/` or the [article template](layouts/writing/single.html) for individual posts.

## Preview locally

Install Hugo Extended. The deployment workflow uses version `0.155.3`. From the repository root, start the live preview with drafts included.

```sh
hugo server -D
```

Open [localhost:1313](http://localhost:1313/). Hugo reloads the page as you save changes. To check the production build, run `hugo --gc --minify`. This writes the site to `public/` and excludes drafts.

## Deploy

Push or merge your changes to `master`. The [GitHub Actions workflow](.github/workflows/hugo.yml) builds the site with Hugo and deploys `public/` to GitHub Pages. To redeploy manually, open the repository’s **Actions** tab, select **Deploy Hugo site to Pages**, and choose **Run workflow** on `master`.
