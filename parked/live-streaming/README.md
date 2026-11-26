# Live streaming page (parked)

Taken off the site on 27 Nov 2026 until we have our own live streaming
gear and photos. The page is saved here as it was,
`live-streaming-christchurch.html`. This folder sits outside `docs/`, so
GitHub Pages does not publish it.

## Before bringing it back

The page's photos were borrowed from Gravity Events and have been
deleted. Shoot our own and add them to `docs/events/services/`:

- Top banner: the `<div class="bg">` under `hero-section_bg` was already
  removed. Add `<div class="bg" data-bg="events/services/YOUR-PHOTO.webp"></div>`
  back above `<div class="overlay"></div>`.
- Intro photo: replace `events/services/live-streaming-2.webp`.
- Lower photo: replace `events/services/live-streaming-3.webp`.

Check the copy still matches the gear we actually have.

## To restore

1. Move `live-streaming-christchurch.html` back into `docs/`.
2. Services menu on every page (`docs/*.html`, `docs/blog/*.html` with
   `../`, `docs/404.html` with `/`): put this straight after the
   Lighting link:
   `<li><a href="live-streaming-christchurch.html" class="ajax">Live Streaming &amp; Recording</a></li>`
3. About page services list (`docs/about.html`): add a card after Power
   Distribution and renumber the cards after it:
   ```html
   <div class="col-md-4">
       <div class="column-wrapper_text services-item fl-wrap">
           <span class="serv-number">25.</span>
           <h4><a href="live-streaming-christchurch.html" class="ajax" style="color:#fff;">Live Streaming</a></h4>
           <p>Live streams and recording.</p>
       </div>
   </div>
   ```
4. Re-link the mentions that were unlinked:
   - `docs/corporate-entertainment-hire-christchurch.html` ("The Rest of
     the Room" tile): live streaming
   - `docs/videography-christchurch.html`: "streamed on the day with our
     live streaming"
   Use `<a href="live-streaming-christchurch.html" class="ajax">live streaming</a>`.
5. `docs/sitemap.xml`: add
   ```xml
   <url>
     <loc>https://allears.nz/live-streaming-christchurch.html</loc>
     <lastmod>YYYY-MM-DD</lastmod>
     <priority>0.8</priority>
   </url>
   ```

The commit that removed it shows every line changed:
`git log --oneline -- docs/live-streaming-christchurch.html`
