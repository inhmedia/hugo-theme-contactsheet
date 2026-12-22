# Contactsheet for Hugo

A free Hugo theme for photographers. Every series is shown as a strip of film with its
frame numbers on the edge, the photos you picked are circled in red, and any frame opens in
one large frame at the top of the page. Photos are never cropped: a portrait or square
picture sits whole on the black of the film. The text is set in Host Grotesk, and the film
edge in Sometype Mono.

This is the Hugo version of the [Astro theme of the same name](https://pixelraider.com/themes/contactsheet/).
It has the same pages, stylesheets, script and demo, and builds with Hugo alone: no Node, no npm.

The demo is the portfolio of **Juno Aldaine**, a fictional photographer. Replace it with
your own work.

Made by [PixelRaider](https://pixelraider.com/themes/contactsheet/).

![Contactsheet: Juno Aldaine's home page, with one enlarged photo of an arcade and a strip of film below it](images/screenshot.png)

## Features

- Home page with one enlarged frame and a strip for each series. A series with more than
  six photos shows the six frames in a row with the most circled ones, and links to the rest.
- Series pages with every frame, a caption for each photo, your text, and links to the
  previous and next series
- Previous and Next, the arrow keys, and an address for every frame, such as
  `/work/arcade/#arcade-9`, that you can send to someone
- Works without JavaScript: each frame links to its photo on the series page, which then
  shows every photo at a good size with its caption
- Add a series by adding a folder. Portrait, landscape and square photos mix freely, photos
  turned by a phone come out upright, and `IMG_2` comes before `IMG_10`.
- Your original photos stay private: the site gets resized copies without the place or the
  camera in them, and the build stops when it would publish an original (see "Your original
  photos" for what it checks)
- Pages for prints, about, contact and licensing, with a contact form if you want one
- Image data for Google Images on every photo on the film: creator, credit, copyright and
  license page
- SEO head on every page: title pattern, description fallback, canonical URL, Open Graph,
  Twitter card and a linked JSON-LD graph (WebSite, Person, ImageGallery, ImageObject,
  BreadcrumbList). Each series is shared with its first circled photo, uncropped.
- RSS with a picture for each series, sitemap, `robots.txt`, `llms.txt` and a 404 page
- Host Grotesk and Sometype Mono, self-hosted (their OFL licenses are in `static/fonts/`),
  and no requests to other sites
- One script of about 2 KB, only on the pages with an enlarged frame

## Requirements

Hugo 0.147.6 or newer, extended edition. The extended edition is needed for WebP images
before Hugo 0.153; from 0.153 the standard edition works too. The theme was built and
tested on Hugo 0.147.6 and 0.152.2.

## Install

The theme's repository is <https://github.com/inhmedia/hugo-theme-contactsheet>.

**As a theme folder:** make a site with `hugo new site my-site`, and from its folder run

```sh
git clone --depth 1 https://github.com/inhmedia/hugo-theme-contactsheet themes/contactsheet
cp themes/contactsheet/exampleSite/hugo.toml hugo.toml
cp themes/contactsheet/exampleSite/static/og-default.png static/
```

If your site is in Git itself, use `git submodule add` in place of `git clone --depth 1`, so
your host gets the theme too. Then edit `hugo.toml` (see "Configuration").

**As a Hugo module**, which needs Go installed: run `hugo mod init example.org/my-site` in
your site's folder. Copy the same `hugo.toml` from the repository, delete its `theme` line,
and add this at the end:

```toml
[[module.imports]]
  path = "github.com/inhmedia/hugo-theme-contactsheet"
```

To run the demo, clone the theme into a folder called `contactsheet`, the name the demo's
config looks for:

```sh
git clone --depth 1 https://github.com/inhmedia/hugo-theme-contactsheet contactsheet
cd contactsheet
hugo server --source exampleSite --themesDir ../..
```

The first build makes resized copies of all 38 demo photos. Hugo keeps them in
`resources/`, so later builds take well under a second. Don't commit that folder.

## Your original photos

Phones and cameras write the place a photo was taken, the camera's serial number and the
time into the file. The theme publishes resized copies of your photos, which have none of
that. This depends on two lines in your `hugo.toml`:

```toml
[cascade.build]
  publishResources = false
```

**Keep them.** Without them, Hugo publishes every photo you put beside a page as it is.

The theme checks every build, and stops with a message that names the file or folder, for
each way a photo can get into the built site:

- **Pages.** A page publishes its photos when those lines are missing, when its front matter
  has its own `build` or `_build` without `publishResources: false`, or when the `cascade`
  in its own front matter or in an `_index.md` above it has one. The message names the file
  to change. That includes pages Hugo doesn't list, a page's translation in a file of its
  own, such as `index.es.md`, and folders your settings mount as content. A photo is known
  by its name and by its first bytes, so a copy named `IMG_0001.JPG_original` counts too.
- **Render hooks.** Pictures and links in the text have to go through the theme. The build
  stops for `useEmbedded = "always"` for Hugo's own image or link render hook, and for a
  `render-image` or `render-link` template that doesn't call the theme's, in any `_markup`
  folder of your templates or of another theme you use, such as one for a single section.
  Your templates are in `layouts/`, or the folder `layoutDir` names, or the folders your
  settings mount as layouts. Another theme you use is any theme or module on Hugo's own
  list: one that `theme`, `[[module.imports]]`, `--theme` or `HUGO_THEME` names, or one that
  another theme or module imports in turn. The theme checks those in the site's folder: in
  `themes/` or the folder `themesDir` or `HUGO_THEMESDIR` names, in `_vendor/`, or where
  `module.replacements` points. When a copy of the theme's `text/image.html` or
  `text/link.html` leaves out its check, the message names that copy.
- **Addresses in the text.** Hugo publishes a photo as it is when a template asks for its
  address, so a shortcode of your own that prints the address of a photo beside a page or in
  `assets/` publishes the original. The build stops for each page whose text has such an
  address, from the site's root or from the page, and names the page and the photo. The
  theme can't tell a shortcode's address from one typed into HTML, so one typed in stops the
  build too, though it leads nowhere. Alt and title text don't count, and neither does an
  address that a file in `static/` has too, since that file is checked there.
- **Files published as they are.** Hugo publishes `static/` as it is, and also the folders
  `staticDir` names, those `staticDir0` to `staticDir10` add, the folders your settings
  mount as static, and symlinked folders in them. When one of those folders is outside the
  site's folder, the theme can't look in it, so the build stops for the folder, whatever is
  in it, and says to move it into the site's folder. Hugo also publishes the static files of
  the other themes and modules above as they are. For each, the theme checks the folders
  that Hugo copies. That is its `static/` folder, unless its own settings mount folders:
  then it's the folders they mount as static, and its `static/` only if they mount it. When
  your settings give mounts for it under `[[module.imports.mounts]]`, it's those instead. An
  import with `noMounts = true` publishes nothing, and one with `ignoreConfig = true` only
  its `static/`. On Hugo 0.147.6, a mount for a theme or module can take a folder from
  outside its own, with a source that starts with `../`; Hugo 0.152.2 refuses such a mount.
  The theme checks that folder when it's in the site's folder. When it isn't, the build
  stops for the folder, whatever is in it, and says to move it into the theme's or module's
  folder. The message names the file in its own folder, such as `themes/extra/pics/a.jpg`.
  The build stops for a picture there that is the same file as a photo beside a page or in
  `assets/`; that has the place, the camera's make or model, or the serial number of the
  camera or lens in its EXIF, XMP or IPTC; that is a raw camera file, such as `.dng`,
  `.cr3`, `.nef` or `.pef`; or whose metadata is packed where the theme can't read it. GIMP
  and ImageMagick write EXIF in hex into a PNG text chunk, and sharp and libvips compress
  the XMP in a PNG. A picture is known by its first bytes, whatever its name or folder, so
  `IMG_0001.jpg_original`, `a.jpg.bak`, `.THM`, `.MPO` and a file with no ending count. An
  XMP sidecar (`.xmp`) counts as its photo, and the message says to delete it, since the
  site doesn't use it. A file over 16 MB whose name isn't a picture's is read only when its
  first bytes are a JPEG, PNG, GIF, WebP or BMP, so a large video with another ending isn't
  read whole. A copyright, the photographer's name, the camera owner's name, the software
  and dates in the file are fine.
- **SVG files.** Hugo publishes an SVG as it is, from `static/`, and the theme does too when
  a page shows it or links to it, beside the page or in `assets/`. Illustrator can keep XMP
  metadata in an SVG, and Inkscape puts a photo you add into the file itself. The
  build stops for an SVG whose metadata has the place or the camera's make, model or serial
  number, or that holds a photo that does, or one the theme can't read, wherever the
  pictures above are checked. A compressed SVG (`.svgz`, or gzip bytes in a file named
  `.svg`) can't be read, so it stops too, and the message says to save it as a plain SVG.
- **Earlier builds and other templates.** Hugo adds to the folder it builds into and never
  empties it. When nothing else stops the build, it stops for a picture in that folder that
  has the place or the camera in it, that is raw or that the theme can't read, unless one of
  the folders above puts it there. Such a picture was left by an earlier build or published
  by a template of your own. A theme or module outside the site's folder can put one there
  too. A picture at the path of a file in its `static/` folder, or in a folder your settings
  mount for it, counts as its copy, and the build doesn't stop for it. Its own settings,
  which the theme can't read, can mount other folders, so the message for any other picture
  names it and says what to do when the picture is back after you delete the folder and
  build again. This theme isn't named, and neither is a module that your settings import
  with `[[module.imports.mounts]]`, `noMounts` or `ignoreConfig`. The folder is `publishDir`
  from your settings or `HUGO_PUBLISHDIR`, or `public/`, when it's inside the site's folder.
  A `.git` folder in it isn't read, since git compresses what it keeps, and neither are
  Hugo's resized copies, whose names have `_hu` and a hash: Hugo writes nothing about the
  camera into them, and a site with many photos has thousands.

Each of these stops ends by telling you to delete the folder Hugo builds into and build
again, because the original may be there already. The message names that folder when
`publishDir` in your settings or `HUGO_PUBLISHDIR` sets it. Without either, it says "the folder Hugo builds into (public/ unless you
changed it)", because the theme can't see a folder given with `hugo -d`. Building with
`hugo --cleanDestinationDir` also removes what earlier builds left there.

To link to a full-size photo, export a copy without the place and the camera, put it in
`static/` and link to that. A copy made with `sips` on a Mac keeps both, and the build stops.
For the share picture, `defaultImage`, the simplest way is to put the photo in `assets/`: the
theme makes a copy without any of that. The check reads the tags and metadata blocks of a
picture by their structure, so it takes little time: a build with 40 photos of 13 MB in
`static/` took 0.36 to 0.56 s here, against 0.04 to 0.05 s without them. One with 15 series
of 24 photos and 300 notes took 0.4 to 0.6 s, and one with 2,000 short notes 0.8 to 1.3 s.

What the theme can't do:

- **It can't see outside the site's folder.** A theme or module whose folder is outside the
  site's folder isn't checked: one Hugo downloads into its module cache, one that
  `module.replacements` points to outside it, and a theme in a themes folder outside it or
  in one given with `--themesDir`. Hugo publishes their static files as they are, and the
  build doesn't stop for those in their `static/` folders or in folders your settings mount
  for them. The build stops for a picture with the place or the camera in it that their own
  mounts put in the folder Hugo builds into, and names them, as "Earlier builds and other
  templates" above says. A first build into an empty folder can pass, since Hugo copies
  static files while the theme checks. The folder given with `hugo -d` or `--destination`
  isn't checked. Settings given with `--config`, on the command line or in environment
  variables aren't read, except `HUGO_PUBLISHDIR`, `HUGO_THEMESDIR`,
  `HUGO_MODULE_REPLACEMENTS` and the themes that `--theme` and `HUGO_THEME` give. So mounts,
  `staticDir` and `publishDir` set there aren't either. The theme reads the settings file
  Hugo reads at the site's root, `hugo.toml` or another, and those in `config/_default/` and
  `config/<environment>/`, and stops when it can't read one. The build still stops when the
  pictures or links of a page don't go through the theme, whatever template takes its place.
- **It can't see everything your other templates do.** A template of your own in `layouts/`
  that prints `.RelPermalink` or `.Permalink` of a photo outside the text of a page, or one
  that calls `.Publish`, publishes the original. A shortcode does the same when it calls
  `.Publish` or writes the address in parts, such as in a script. So do Hugo's own
  `opengraph.html`, `schema.html` and `twitter_cards.html`, for a photo named `feature`,
  `cover` or `thumbnail`; the theme writes those tags itself. For these, only the next build
  stops, for the photo in the folder Hugo builds into, and a build on a host that starts
  from a fresh copy of your repository doesn't stop at all. Pages that a content adapter
  (`_content.gotmpl`) adds are checked only when Hugo lists them. The checks run once for
  each language, from the theme's `layouts/baseof.html` as it builds the home page and the
  404 page, or, when neither uses it, with the first other page or file the theme builds: a
  page, the sitemap, the feed, `llms.txt` or `robots.txt`. So a site with a home page
  template of its own, or with `render: link` under `build` in the home page's front matter,
  is checked too. A site whose own templates take the place of all of those isn't. With
  `hugo server` or `hugo --watch`, the checks run again when the home page or the 404 page
  is built again, and when neither uses `baseof.html`, only with the first build. A photo
  you add to `static/` while Hugo watches for changes is copied into the built site at once,
  since a change there builds no page, and the stop comes when one of those pages is built
  again, such as after you change a page. Hugo's own `figure` shortcode publishes the
  original too, so the theme has one of its own in its place.
- **It checks pictures and SVG files only.** PDFs made from photos, videos and archives such
  as `.zip` can hold a phone's position or a whole photo, and the `.json` file Google
  Takeout puts beside each photo holds the place it was taken. Look at those before you put
  them in `static/`, beside a page or in `assets/`: Hugo publishes `static/` as it is, and a
  file beside a page or in `assets/` when a link names it. A HEIC, AVIF, TIFF or raw file
  over 16 MB whose name doesn't end like a picture's isn't read either.

## Adding a series

1. Make a folder in `content/work/`. Its name becomes the address: `night-ferry` is served
   at `/work/night-ferry/`.
2. Put your photos in it, as JPEG, PNG or WebP.
3. Add an `index.md` with a title, a description and a date:

```yaml
---
title: Night ferry
description: The last crossing of the day, photographed over one winter.
date: 2026-02-14
---
```

`hugo new content work/night-ferry/index.md` writes that file with the main fields, ready
to fill in.

That's enough to publish. Every photo in the folder is used, in the order of the file
names. The build then asks you for alt text, which you add with `photos`:

```yaml
---
title: Night ferry                 # required; title tag and H1
heading: The night ferry           # optional; when the H1 should differ from the title
description: The last crossing…    # required; shown on the page and in meta tags
date: 2026-02-14                   # required; newest series come first
years: 2025 to 2026                # optional; shown in place of the year of the date
roll: 412                          # optional; printed on the film edge
firstFrame: 7                      # optional; number of the first frame, 1 without it
edgeText: LUMEN 400                # optional; replaces params.film.edgeText
finals: [deck.jpg]                 # optional; the photos to circle
photos:                            # optional; which photos to show, in this order
  - file: deck.jpg
    alt: Two passengers asleep on a bench on the upper deck   # required for a listed photo
    caption: January 11, 11:40 p.m.                           # optional
  - file: ramp.jpg
    alt: Cars waiting on the ramp in the rain
noindex: false                     # optional; keeps it out of search engines and the sitemap
draft: false                       # optional; true shows it only with hugo server -D
---

Text about the series goes here. You can leave it out.
```

- An optional field with nothing after the colon counts as left out, and so does an empty
  list item.
- The build stops with the file's name when `finals` or `photos` lists a file that isn't in
  the folder, or when a listed photo has no `alt`.
- A series opens on its first circled photo, or on its first frame when nothing is circled.
  The same photo is used when someone shares the page.
- There are three drawings of the red circle, handed out in page order, so neighbors differ
  and a photo keeps its circle from one build to the next.
- iPhone photos in HEIC format can't be shown on the web. Export them as JPEG. A HEIC photo
  renamed to `.jpg` is still HEIC inside, and the build names it.
- The build log has a line for each photo in a series folder that's in a format the theme
  can't use, such as HEIC, AVIF, GIF, TIFF or raw. It also has one for a folder of photos in
  `content/work/` without an `index.md`, and for each photo put straight into
  `content/work/`.
- Series can sit in folders of their own, such as `content/work/2024/pier/`. An `_index.md`
  in `content/work/2024/` gives that folder a page that lists its series.

### Photo sizes

Save photos about 1,800 to 2,400 pixels on the long side. The theme makes WebP copies in
several sizes, up to 1,800 pixels wide, and never enlarges a small photo. The RSS feed and
share cards use smaller JPEG copies.

A photo you leave out of `photos`, or one in a draft, stays off the site unless a page shows
it. A link to a photo, such as `[Full size](./ferry.jpg)`, is left out of the page, and the
build names the page it's on. Other files beside a page, such as a PDF, are published when
the text links to them.

The enlarged frame keeps its place on the page. It's landscape when more than half of the
photos on the page are, and taller otherwise.

## Pages

Pages such as About are Markdown files at the top of `content/`, and are served at
`/<file-name>/`. A page in a folder of its own, `content/about/index.md`, can have its photo
beside it.

```yaml
---
title: Prints                       # required
heading: Prints and prices          # optional; when the H1 should differ from the title
description: Sizes, prices…         # optional; shown under the heading and in meta tags
image: /work/arcade/arcade-9.jpg    # optional; a photo above the text, never cropped
imageAlt: A row of arches…          # required with image
imageCaption: Arcade, frame 9       # optional
finals: true                        # optional; a strip of every circled photo above the text
contact: true                       # optional; the form and email address after the text
about: true                         # optional; marks the page as an AboutPage for search engines
noindex: false                      # optional
draft: false                        # optional
---
```

`image` takes a photo of a series (`/work/arcade/arcade-9.jpg`), a file beside the page, or
one in `assets/`. Pictures in the text work the same way, and are resized too. For a
caption, use the `figure` shortcode, which takes the same parameters as Hugo's own, apart
from `width`, `height`, `loading` and `align`:

```
{{< figure src="arcade-9.jpg" alt="A row of arches" caption="Arcade, frame 9" >}}
```

**`hugo new content` makes drafts.** A new site's `archetypes/default.md` writes
`draft = true`, and Hugo leaves drafts out of the site. Remove that line from a page you
want to publish. The build warns when a menu link, a note or the license link leads to a
page that's a draft.

A folder of pages of your own, such as `content/notes/` with an `_index.md`, gets a page
that lists them. `/work/` has no page, because the series are on the home page. Add a
`content/work/_index.md` with a title to get one.

## Configuration

Hugo only takes `[params]`, `[menus]` and `[outputFormats]` from a theme. These settings
have to be in your own site's config, and `exampleSite/hugo.toml` has all of them:

| Setting | Why the theme needs it |
| --- | --- |
| `[cascade.build] publishResources = false` | Keeps your original photos private (see above) |
| `enableRobotsTXT = true` | The theme writes `robots.txt` from its own template, with your sitemap address |
| `disableKinds = ["taxonomy", "term"]` | The theme has no pages for tags and categories |
| `[outputs]` | The feed at `/rss.xml` and `llms.txt`, both from the home page |
| `[imaging.exif]` | Keeps the place out of the notes Hugo stores about each photo in `resources/` |
| `buildFuture = true` | Shows a series whose date is still to come, as the Astro version does. Remove it to have Hugo wait for the date |

`title` is the large name on the home page, and `copyright` the footer line and the notice
on every photo. `{year}` in it becomes the current year. `baseURL` must be your production
address: canonical URLs, the sitemap, RSS and `robots.txt` all use it. For a site in a
subfolder, give the whole address, such as `https://example.com/photos/`.

Site-wide settings are in `[params]`:

| Param | Used for |
| --- | --- |
| `tagline` | The line under the name |
| `description` | Meta description for pages that have none of their own |
| `locale` | `<html lang>` and sharing cards, e.g. `en-GB` |
| `credit` | The footer theme credit (see below) |
| `author.name`, `author.roles` | Your name and roles. Search engines show the name as the creator of every photo |
| `film.edgeText` | The film name on the edge of every strip. Leave it empty for none |
| `film.key` | The line that explains the red circles. Hidden when nothing is circled |
| `home.lead` | One large sentence after the contact sheet. Leave it empty for none |
| `home.notes` | Short texts beside it (`title`, `text`, and an optional `href` or `contact = true`) |
| `contact.email` | Shown on the contact page and in notes. Leave it empty to hide it |
| `contact.form` | The address your form provider gives you. When set, the contact page has a form |
| `licensePage` | Your licensing terms (`label`, `href`), linked in the footer and from every photo's data |
| `social` | Footer links to your profiles (`label`, `href`), also used as `sameAs` |
| `defaultImage` | The picture for shared pages that have none of their own (`src`), and its `alt`. One in `assets/` or beside the home page gets a JPEG copy up to 1,200 pixels wide; one in `static/` is used as it is. Shared links show it best at 1200×630 |

The links under the name are Hugo's main menu: `[[menus.main]]` entries with a `name`, and
`pageRef` for a page of your site or `url` for anything else. The menu has one level. The
build warns about a link to a page that isn't there and about an entry with a `parent`.

A setting you delete counts as empty. The build warns when `title`, `copyright`,
`params.author.name`, `params.description` or `params.defaultImage` is missing, because
search engines and shared links use them. Without `title`, the site has your name. A note,
the license link or `defaultImage` that leads to a page or file that isn't there is left
out, with a warning. The sitemap, `robots.txt` and the 404 page count when your settings
make Hugo write them.

### Google Images and licensing

Each photo on the film, on the home page, a series page or a strip of finals, carries your
name, credit line, copyright notice and the address of your license page as structured data.
Google can show these next to the photo, with a "Licensable" badge. The photo at the top of
a page such as About has none, because someone else may have taken it.
`content/licensing.md` in the demo holds sample terms: write your own, or remove
`[params.licensePage]` and the page.

### Names in the Astro version

The fields of a series and a page have the same names in both versions. The settings move
from `src/site.config.ts` to `hugo.toml`:

| Astro | Hugo |
| --- | --- |
| `src/content/series/<name>/` | `content/work/<name>/` |
| `src/content/pages/<name>.md` | `content/<name>.md` |
| `image: ../series/arcade/arcade-9.jpg` | `image: /work/arcade/arcade-9.jpg` |
| `title`, `copyright` | `title`, `copyright` |
| `url` | `baseURL` |
| `tagline`, `description`, `locale`, `credit` | `params.tagline`, `params.description`, `params.locale`, `params.credit` |
| `author`, `film`, `home`, `contact`, `licensePage`, `social`, `defaultImage` | the same names under `params` |
| `nav` (`label`, `href`) | `[[menus.main]]` (`name`, `pageRef` or `url`, `weight`) |
| `public/` | `static/` |
| `src/styles/` | `assets/css/` |

## What differs from the Astro version

- **AVIF photos** can't be used, because Hugo can't read them. The build names them.
- **Display P3 photos** from recent phones aren't converted to sRGB, so their copies look a
  little duller. Export them as sRGB.
- **WebP photos turned by a note in the file** come out the way they were stored. JPEG
  photos turned that way come out upright.
- A missing setting that every site needs gives a warning here. Astro stops. A site with
  neither `title` nor `params.author.name` stops here too.
- A roll or first frame with a zero in front, such as `roll: 0412`, is printed as typed.
  Astro prints 412.
- The share picture can be in `assets/` or beside the home page, where the theme makes a
  copy. In Astro it's in `public/`.
- Without `credit` in your `hugo.toml`, the credit stays, because the theme's own setting is
  `true`. Astro leaves it out.
- Drafts show with `hugo server -D`, where Astro shows them with `npm run dev`.
- Hugo's menus, the `figure` shortcode, folders of pages of your own and
  `hugo new content` are extra.

## Customizing tokens

Every color, font, size and space is a token in `assets/css/tokens.css`. Colors are OKLCH:

```css
--color-table: oklch(96.5% 0.004 220);  /* the page */
--color-film: oklch(15.5% 0.008 70);    /* the film and the enlarged frame */
--color-marker: oklch(60% 0.225 28);    /* the circles */
```

- Keep `--color-ink` and `--color-muted` at 4.5:1 or more against `--color-table`, and
  `--color-edge` at 4.5:1 against `--color-film`.
- To change fonts, put the new `.woff2` files in your site's `static/fonts/` and copy
  `assets/css/fonts.css` to your site's `assets/css/`. Load the new files there, and set
  `--font-host-grotesk` and `--font-sometype-mono` to the new families. The theme then
  stops preloading its own text font.
- Share cards have the black of the film around the photo. If you change `--color-film`,
  copy `layouts/_partials/photos/card.html` to your site and change the color at its top.
- Long names and titles are set smaller when their longest word wouldn't fit the column.

To override a stylesheet, put a file with the same path in your site's `assets/css/`.
Components only use tokens. There are no color values in the other style sheets.

## Deployment

The build is fully static, so `public/` runs on any static host. Set `baseURL` first.

Build command `hugo`, output directory `public`. Cloudflare Pages, Netlify and Vercel each
read a `HUGO_VERSION` environment variable: set it to `0.152.2`, the version the theme is
tested with. If your host installs the standard edition rather than the extended one, use
0.153 or newer, which writes WebP without it.

All three serve `public/404.html` for missing pages. Don't commit `public/`: the host builds
it from your repository each time.

## Removing the credit

Set `credit = false` under `[params]` to remove the "Theme: Contactsheet by PixelRaider"
footer link completely.

## License

MIT © 2026 PixelRaider (Ian Howells). See [LICENSE](./LICENSE). The fonts are under the SIL
Open Font License (see `static/fonts/`). The demo copy and demo photos are yours to replace.
Juno Aldaine and everyone else named in the demo are fictional.
