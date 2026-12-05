# NEAS website

Theme, plugin and content snapshots for [www.neas.org.br](https://www.neas.org.br), the website of
Núcleo Espírita Auta de Souza. The site runs on WordPress; this repository holds the code that is
deployed to it and a copy of the page content.

## Repository layout

| Path | Contents |
|---|---|
| `modules/neas-theme/` | Block theme (`theme.json` v3): templates, template parts, patterns, styles, local fonts |
| `modules/neas-site/` | Site plugin: lecture post type, dynamic blocks, Instagram integration, spreadsheet import, redirects |
| `content/pages/<slug>.html` | Block markup of each page, exported from WordPress (`content.raw`) |
| `content/old-pages/` | Pages of the previous site, kept for reference |
| `content/posts-archive.json` | Text of the old posts (2010–2018), deleted from the site |
| `content/lectures.json` | Lectures exported from the previous post type |
| `docs/` | Audits of the previous site's pages and posts |
| `build.sh` | Builds the deployable zips into `dist/` |
| `CLAUDE.md` | Detailed project notes: page IDs, pending work, history |

## Theme (`neas-theme`)

- **Templates** (`templates/`): `front-page`, `page`, `full-width` (no title header), `single`,
  `archive`, `index`, `search`, `404`. Inner pages render the `neas/breadcrumb` block and the post
  title above the content.
- **Parts:** `parts/header.html` and `parts/footer.html` only reference the `neas/header` and
  `neas/footer` patterns. The menu is a core Navigation block inside `patterns/header.php`, with
  hard-coded links, not a `wp_navigation` post.
- **Patterns** (`patterns/*.php`, slug `neas/<file>`): home sections and page starters. They are PHP,
  so links use `home_url()`. They only seed new content: pages already created are edited in
  WordPress, not regenerated from patterns.
- **Styles:** design tokens in `theme.json` (palette slugs `blue`, `purple`, `ink`, `light`…; font
  slugs `body`, `heading`, `quote`); component CSS in `style.css` with the `neas-` prefix.

## Plugin (`neas-site`)

Entry point: `neas-site.php`, which loads `includes/`:

| File | Responsibility |
|---|---|
| `lectures.php` | `neas_lecture` post type (REST base `lectures`, permalink `/palestra/…`). Meta: `neas_date` (Y-m-d), `neas_time` (H:i), `neas_speaker`, `neas_recording_url`. Classic-editor meta box, admin columns and list ordering (upcoming first), query helpers. |
| `blocks.php` | Dynamic blocks rendered in PHP and previewed in the editor with ServerSideRender (no build step): `neas/next-lecture`, `neas/upcoming-lectures`, `neas/lecture-schedule`, `neas/past-lectures`, `neas/pix`, `neas/map`, `neas/breadcrumb`. Editor registration is in `assets/blocks.js`. |
| `recordings.php` | Daily WP-Cron job (`neas_instagram_sync`, 22:30 site time) that fetches the account's reels from the Instagram Graph API and caches them in options. Reels are matched to lectures by manual link, by the date in the caption, or by the first reel within 36 h of the lecture start. Admin screen: Palestras → Instagram. |
| `stories.php` | Publishes the image attached to a lecture (`neas_story_image`) as an Instagram **story** 24 h before the lecture ends (start + 1 h). A WP-Cron job runs every 5 min (`neas_story_check`); the container is created with `media_type=STORIES` and then published. PNGs are converted to JPEG. Up to 3 attempts, then an e-mail to `admin_email`. |
| `import.php` | Palestras → Importar planilha: reads `.xlsx` (ZipArchive + DOM, no libraries), `.csv` or pasted rows. It detects the month from the tab title or name (`Nov26`), uses the first "DT / HR" · "EXPOSITORES" · "TÍTULO" block, shows an editable preview and upserts by date + time. The parsing functions do not depend on WordPress. |
| `redirects.php` | 301 redirects from addresses of the previous site to the new pages. |
| `instagram.php` | Fallback for the `[instagram-feed]` shortcode when Smash Balloon is not installed. |

The database uses the `utf8` charset (not `utf8mb4`), so it rejects 4-byte characters such as
emoji. Data that may contain them (Instagram captions) is stored as ASCII-only JSON.

## Deploy

There is no CI and no server access: themes and plugins are deployed through the WordPress admin.

1. Change the code under `modules/`.
2. Bump the version:
   - **Theme:** `Version` in `modules/neas-theme/style.css`.
   - **Plugin:** `Version` and `NEAS_SITE_VERSION` in `modules/neas-site/neas-site.php`. Asset URLs are versioned with this constant.
3. Run `./build.sh`. It writes `dist/neas-theme.zip` and `dist/neas-site.zip`; the folder inside
   each zip is the slug WordPress uses.
4. In wp-admin, upload the zip:
   - **Theme:** Appearance → Themes → Add New → Upload.
   - **Plugin:** Plugins → Add New → Upload.
5. Confirm **"Replace current with uploaded"**.
6. Check the installed version through the REST API (`/wp/v2/plugins`, `/wp/v2/themes`).

Requirements: WordPress 6.5+, PHP 7.4+ (production runs 7.4), with the `zip` and `dom` extensions.
Keep the code PHP 7.4 compatible. To lint, run `docker run --rm -v "$PWD":/app -w /app php:7.4-cli php -l <file>`.

## Content workflow

Page text is edited in WordPress, which is the source of truth. Before changing a page from code:

1. Download its current markup: `GET /wp/v2/pages/<id>?context=edit`, field `content.raw`.
2. Save it to `content/pages/<slug>.html` and commit it, so edits made in wp-admin are recorded.
3. Change only the part you need and push it back: `POST /wp/v2/pages/<id>` with `content`.
4. Before pushing, check that the page did not change on the site in the meantime.

## REST API access

Scripts authenticate with a WordPress application password.

1. Copy `.env.example` to `.env` (git-ignored) and fill it in.
2. Use the `?rest_route=` form of the endpoints.
3. Send a browser-like User-Agent. Without it, the host's mod_security answers 406.

```bash
set -a && . ./.env && set +a
curl -A "Mozilla/5.0 (X11; Linux x86_64) NEAS-site-setup" -H "Accept: application/json" \
  -u "$NEAS_WP_USER:$NEAS_WP_APP_PASSWORD" \
  "https://www.neas.org.br/?rest_route=/wp/v2/lectures&per_page=5"
```

Avoid sending `template` when updating pages unless the target template exists in the active theme.

## Scheduled jobs

The recordings sync and the stories run on WP-Cron, which only fires on page visits. For exact
timing, the host should call it every 5 minutes (cPanel → Cron Jobs, `*/5 * * * *`):

```
wget -q -O - "https://www.neas.org.br/wp-cron.php?doing_wp_cron" >/dev/null 2>&1
```

## Instagram

The Graph API integration (`graph.facebook.com/v25.0`) uses a system-user token from the Meta
Business portfolio that owns the Instagram business account. The token is pasted in Palestras →
Instagram and stored only in the WordPress database. It needs these permissions:

- `instagram_basic`: reading reels.
- `instagram_content_publish`: publishing stories.

## License

[MIT](LICENSE)
