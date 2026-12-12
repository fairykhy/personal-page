# Personal page editing guide

This is an English academic homepage built on the existing Academic Pages / Jekyll template.

## Content

| Change | File |
| --- | --- |
| Name, email, profile links, portrait, site address | `_config.yml` |
| Biography and research interests | `_pages/about.md` |
| Education and CV | `_pages/cv.md` |
| Publications | `_publications/*.md` |
| Menu | `_data/navigation.yml` |
| Layout | `_layouts/single.html` (original template) |
| Colors, spacing, mobile layout | `_sass/` (original template) |

Publication entries appear on Publications; CV links to that page. Add a Markdown file in `_publications/` using the existing KSC paper as an example. Use `status: published` for publications and `status: under-review` for manuscripts. Only provide a year, authors, venue, or public link once confirmed. The under-review section appears first.

For a portrait, put the image in `images/` and set `author.avatar` in `_config.yml` to its filename. The supplied portrait is displayed at a 1:1 aspect ratio using CSS in `_includes/head/custom.html`; the image file is unmodified. Add Google Scholar using `author.googlescholar` when you have the correct profile URL.

## Items to complete

- B.S. start and graduation dates.
- Threeval full title, author order, submission date, and any public links. It is intentionally labeled as a working title and under review, without an invented venue or citation.
- Optional PDF CV and Google Scholar profile.

## Sources and editorial decisions

- Biography, degree information, research interests, and Threeval status were provided by the owner in chat on December 12, 2026.
- The lab profile confirms the M.S. affiliation and public contact email: https://ami.kaist.ac.kr/2dafdae6-c854-80b5-9524-cbf3cc1f4827
- KSC paper title, author order, and pages: https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12041983
- English author spellings cross-checked with the matching RISS bibliographic record: Hyeyeon Kim, Junmyeong Lee, Eui Jun Hwang, Jong C. Park.
- December 19, 2024 is the publication date supplied by the owner; DBpia lists December 2024.
- The English paper title is the title in DBpia. The BibTeX is a manually prepared citation based on those metadata, not a publisher-exported record.
- The publication list follows the owner's explicitly requested two entries. Other search results are not included.

## Preview locally

With Ruby development headers, Bundler, and build tools available:

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --host 127.0.0.1 --port 4000
```

Open http://127.0.0.1:4000/personal-page/ on the machine running the server. If running on a remote server, forward port 4000 in your editor or with SSH first. Run `npm install` and `npm run build:js` before serving locally to build the original template navigation JavaScript.

## Publish using the existing repository name

1. Review the biography and the temporary Threeval entry.
2. Commit the changes and push to the repository's `master` branch:

   ```bash
   git add -A
   git commit -m "Build Hyeyeon Kim academic homepage"
   git push origin master
   ```

3. Open https://github.com/fairykhy/personal-page/settings/pages and set **Build and deployment → Source → GitHub Actions**.
4. In **Actions**, run the existing **Deploy Academic Pages template site to Pages** workflow if the push happened before Pages was configured. Wait for the deployment job to succeed.
5. The expected public URL is https://fairykhy.github.io/personal-page/ . It is not live until GitHub reports a successful deployment.

The workflow targets `master`, the current default branch. If you change the default branch, update `.github/workflows/jekyll.yml` too.

Official GitHub instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Optional shorter address

To use https://fairykhy.github.io/ instead, rename the repository to `fairykhy.github.io`, change `repository` in `_config.yml` to `fairykhy/fairykhy.github.io`, and change `baseurl` to `""`. Leave `url` as `https://fairykhy.github.io`. The current draft keeps the original repository name.
