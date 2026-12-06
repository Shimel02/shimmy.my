# Editing shimmy.my

The whole site is one file, `index.html`, plus picture and video folders. Every change saved to the `main` branch goes live on https://shimmy.my about a minute later (GitHub Pages).

## Two ways to edit

- **In the browser:** open https://github.com/Shimel02/shimmy.my. Press `.` to open the web editor, or use **Add file > Upload files** to add pictures and videos. Browser uploads are limited to **25 MB per file**.
- **With git:** `git clone https://github.com/Shimel02/shimmy.my`, edit, then `git pull` before `git push`. Shimmy's online/offline switch also pushes to this repo, so pull first. Files pushed with git can be up to **100 MB**.

Don't edit `status.json`, the `const SITE = {...}` block or `CNAME`. Shimmy's status tool and the domain use them.

## How the page is built

- Tabs: `home`, `maps`, `models`, `animations`, `ask`. Each is a `<section class="page" id="p-<tab>">`, and its nav link is `<a href="#<tab>" data-tab="<tab>">`.
- A tab's examples live in one `<section class="packs">` inside that tab. It holds a grid of **folders** (`.folders`), and each folder opens a **pack** (`.pack`) with the pictures or video.
- A folder links to `#<tab>/<id>`, and its pack has `data-pack="<id>"`. The id must be unique within the tab. That's all the routing needs; no JavaScript changes.
- Clicking any `<a class="zoom">` opens the picture full size in the viewer.

## Files

Put each folder's files in `<tab>/<id>/`, for example `animations/sword-combo/`.

- Pictures: a JPG about **1600 px wide** for the full view, plus a small copy about **720 px wide** named `<name>-sm.jpg` for the page.
- Videos: **MP4 (H.264 + AAC)**, ideally under 25 MB. Add a still frame as `poster.jpg`, plus `poster-sm.jpg` for the folder card.

## Adding a picture folder (copy, then change the bold parts)

Inside the tab's `<div class="folders">`, add a card:

```html
<a class="folder" href="#maps/castle">
  <span class="fimg"><img src="maps/castle/01-sm.jpg" alt="" width="720" height="405" loading="lazy" decoding="async"></span>
  <span class="fnum">Folder 3</span><span class="fname">Castle build</span>
  <span class="fstat">6 screenshots</span>
</a>
```

After the `.folders` div (still inside the `.packs` section), add the pack:

```html
<div class="pack" data-pack="castle" hidden>
  <a class="back" href="#maps">← All examples</a>
  <h3 class="pname"><span>Folder 3</span>Castle build</h3>
  <p class="pmeta">One sentence about what this shows.</p>
  <div class="scenes">
    <figure><a class="zoom" href="maps/castle/01.jpg" data-cap="Front gate"><img src="maps/castle/01-sm.jpg" alt="Front gate" width="720" height="405" loading="lazy" decoding="async"></a><figcaption>Front gate</figcaption></figure>
    <!-- one <figure> per picture -->
  </div>
</div>
```

Set `width` and `height` to the small image's real size. The page still works if they're off, but it may jump a little while loading.

## Adding a video folder

Card:

```html
<a class="folder" href="#animations/sword-combo">
  <span class="fimg"><img src="animations/sword-combo/poster-sm.jpg" alt="" width="720" height="405" loading="lazy" decoding="async"></span>
  <span class="fnum">Folder 1</span><span class="fname">Sword combo</span>
  <span class="fstat">Video, 0 min 20 s</span>
</a>
```

Pack:

```html
<div class="pack" data-pack="sword-combo" hidden>
  <a class="back" href="#animations">← All examples</a>
  <h3 class="pname"><span>Folder 1</span>Sword combo</h3>
  <p class="pmeta">One sentence about the clip.</p>
  <video class="clip" controls preload="metadata" playsinline poster="animations/sword-combo/poster.jpg" width="1280" height="720">
    <source src="animations/sword-combo/clip.mp4" type="video/mp4">
  </video>
  <h4 class="shown">Shown in the clip</h4>
  <ul class="list cols">
    <li>First thing shown</li>
    <li>Second thing shown</li>
  </ul>
</div>
```

## A tab with no examples yet (Animations right now)

Paste this right after the tab's `<div class="svc-head">...</div>`, then add folders and packs inside it as above:

```html
<section class="packs" aria-labelledby="animExH">
  <h2 id="animExH">Examples</h2>
  <p class="lead">Open a folder to watch.</p>
  <div class="folders">
    <!-- folder cards go here -->
  </div>
  <!-- packs go here -->
</section>
```

## Check before saving

- Open `index.html` in a browser (or run `python -m http.server` in the folder and go to http://localhost:8000). Click the new folder, then "All examples", and check it at phone width (DevTools device toolbar).
- Keep claims true: only list what the picture or clip actually shows.
