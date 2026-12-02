> Hello, this is my bookmark/idea/blog, you can browse it at [https://yduf.github.io/](https://yduf.github.io/). I am using Jekyll for building it.

# Jekyll Now

**Jekyll** is a static site generator that's perfect for GitHub hosted blogs ([Jekyll Repository](https://github.com/jekyll/jekyll))

## Notes

Updating _Update last_ 

``` bash
$ git restore-mtime
$ ruby update_mtime.rb
```

if not installed
sudo apt install git-restore-mtime

Serving locally
``` bash
$ bundle exec jekyll serve --incremental
or
$ bundle exec jekyll serve
```

## Serving behind code-server's `/proxy/4000/`

Opening `http://localhost:8080/proxy/4000/` serves the site through code-server's
path proxy. That proxy strips `/proxy/4000` before forwarding to Jekyll, but it
does not rewrite the HTML. Because this site links its stylesheet as
`/style.css`, the browser requests `http://localhost:8080/style.css` instead of
`http://localhost:8080/proxy/4000/style.css`; that request never reaches Jekyll
and the page appears unstyled.

Start Jekyll with a matching `baseurl` when using the proxy:

``` bash
$ bundle exec jekyll serve --incremental --host 0.0.0.0 --baseurl /proxy/4000
```

When using `/absproxy/4000/`, use `--baseurl /absproxy/4000` instead. The cleanest
option is to avoid the path prefix entirely: open `http://<host>:4000/` directly,
use an SSH tunnel, or configure code-server's `--proxy-domain` so the site is
served from its own hostname (and keep `baseurl` empty).

## Local preview differs from GitHub Pages

The build output is the same as the one served by GitHub Pages, so the HTML and
`style.css` are not the cause. Differences are usually browser state attached to
the `localhost` origin:

- **Dark mode**: the sun/moon toggle is stored in `localStorage` (`darkMode`),
  and each origin has its own storage. Click the toggle, run
  `localStorage.removeItem('darkMode')` in the browser console, or open
  `http://localhost:4000/?theme=light` to force the same theme as GitHub.
- **Cache / service worker / zoom**: clear site data for `localhost:4000` and
  reset the zoom level. Jekyll's dev server sends `no-store`, but an old
  service worker or a proxy can still serve stale files.
- **Stale build**: with `--incremental`, stop the server and remove
  `.jekyll-metadata` and `_site` after changing `_config.yml` or when in doubt.
  A clean `bundle exec jekyll build` is the reference.

## Tags Graph

Tag relationship can be computed by (but not used?)
extract_tag_link.rb