# this page has moved

A web-artwork about link rot, made for MA1800 Introduction to Digital Media Practice (Web-Art Project, Term 1). It is written in HTML and CSS only, with no JavaScript.

Live site on GitHub Pages: https://davidsonmax2006-star.github.io/this-page-has-moved/

## The idea

Web pages disappear all the time, usually without anyone deciding that they should. In 2024 the Pew Research Center found that 38% of the web pages that existed in 2013 could no longer be reached ten years later, and that 54% of Wikipedia articles cite at least one link that no longer works (Pew Research Center, 2024).

*this page has moved* is built around one invented person, marigold, who made a homepage in 1998 when they were fourteen. They wrote poems, posted photos of their cat Pixel, kept a guestbook and joined a webring. The visitor arrives at a copy of that homepage saved the night before its host was switched off in 2009, and the copy is still falling apart.

Marigold and freehomes.net are fictional. What happens to them is borrowed from real events:

- GeoCities closed in the United States on 26 October 2009, taking around 38 million user-made pages with it. In my work, freehomes.net closes on the same date.
- Archive Team rescued part of GeoCities and released it as a torrent of close to a terabyte in 2010. In my work, volunteers save the HTML of marigold's site but lose most of the images.
- In 2019 Myspace admitted it had lost the music uploaded between 2003 and 2015, around 50 million songs by 14 million artists. Marigold's band's songs are lost the same way.

I wanted the site to be about loss, and also to perform it: the visitor watches the page decay, and their own browsing helps destroy it.

## How it works (functionality)

The site has fifteen pages in three voices. Marigold's homepage is the first voice: purple starfield, Comic Sans, under-construction tape. The server's error pages are the second, in plain Times on white. The archive is the third, which comments on both.

- Most blocks of text slowly lose colour, blur and fade over a few minutes (CSS animations, `.rot` in `css/base.css`). Each block starts at a different time and rots at a different speed, so the page falls apart unevenly.
- Hovering over a block, or tabbing into it with the keyboard, pauses its decay (`animation-play-state: paused`). Attention preserves, but the decay never reverses. Looking slows the loss down but can't undo it.
- Links you have followed turn the same colour as the panel behind them and disappear. The more you explore, the emptier the navigation gets, until only the bullet points are left. Clearing your browser history brings everything back.
- Hovering a link shows, at the bottom of the window, the address marigold originally linked to and what happened to it (for example `http://www.kimshtmlhelp.com/tables.html (404 Not Found)`). Old browsers had this grey bar; this one is made with `attr()` and `position: fixed`.
- Every exit is a different absence. Links lead to a 404 page, a 410 Gone page, a 301 redirect that loops forever between three pages, or a parked domain covered in adverts whose keywords are scraped from marigold's own content (cat insurance, poetry competitions, cheap watches from the guestbook spam).
- The cat page has six `<img>` tags pointing to files that do not exist. The browser shows the alt text marigold wrote for people who couldn't see the pictures, and that text is all that is left of them.
- Each poem has a "keep a copy" checkbox. Ticking it freezes that poem's decay exactly where it is, damage included, and a CSS counter adds up how many you kept. Reloading the page loses them.
- On the about page, hovering or tabbing to each answer swaps what marigold wrote in 1998 for what the archive knows today ("age: 14" becomes "42").
- In the archive, a timeline of nine saved copies from 1998 to 2026, switched with radio buttons, ends with a message from marigold in 2026 written in invisible ink. You have to select the text, or tab to it, to read it.
- An annotated copy of marigold's original 1998-style HTML marks the 8 out of 12 addresses in it that now lead nowhere. It also contains a hidden ASCII drawing of the cat.

The navigation is not linear. Most pages can be reached from several others, some routes only appear by hovering, the webring's "random" button really is random (see below), and the order you explore in changes what is left of the navigation afterwards.

## Seminar case studies and influences

### Olia Lialina, *My Boyfriend Came Back from the War* (1996)

A story told through HTML frames that split into smaller and smaller panes as you click. The hyperlinks and the browser window are the material of the piece. This gave me the idea that the way a visitor moves through my site, and what that movement leaves behind, could carry the meaning. That led to the ghost links, where clicking a link is also what destroys it.

### JODI, *wwwwwwwww.jodi.org* (1995)

The page looks like broken green text, but the HTML source contains ASCII diagrams that only appear in view-source. JODI treat the code as a second, hidden layer of the work. I used this twice. `source.html` makes the source code into a page, and marigold's original HTML ends with an ASCII cat hidden in a comment. My own files also carry comments meant for whoever reads the source.

### Heath Bunting, *_readme.html* (1998)

A newspaper article about Bunting in which every word is linked to the .com domain of that word. The links point at whatever happens to be at those addresses now, so the work changes as domains are bought and sold. This made me think of a link as a promise that can be broken by someone else, which became `parked.html`.

### Olia Lialina and Dragan Espenschied, *One Terabyte of Kilobyte Age* (2010 onwards)

Built from Archive Team's rescued copy of GeoCities, it posts screenshots of old pages rendered as they would have looked in period browsers. It treats amateur homepages as cultural history worth keeping. My cached-copy banner, the archive timeline and the idea of a page surviving as an incomplete copy all come from this project.

### Olia Lialina, *A Vernacular Web* (2005)

An essay cataloguing the visual language of amateur homepages: under-construction signs, starry backgrounds, MIDI music, guestbooks, webrings, counters. I used it as a checklist for marigold's homepage, but rebuilt every element in CSS instead of copying old GIFs (see "Assets").

### Tim Berners-Lee, *Cool URIs don't change* (1998)

A W3C note arguing that addresses on the web should be permanent. My whole site is about what happens when they are not.

## Design decisions

- Marigold's pages use only the 216 "web-safe" colours (every channel is 00, 33, 66, 99, CC or FF), because in 1998 many screens could only show 256 colours. The night purple `#330066`, marigold yellow `#FFCC00` and paper `#FFFFCC` all come from that palette.
- Marigold's colour follows them. The yellow `#FFCC00` appears on the 404 page, the archive's selected year and the parked page's caption. It is the only trace of a person on pages that otherwise belong to machines.
- There are three typographic voices. Marigold uses Comic Sans, Times and Verdana. The servers use the browser's default Times, because a real Apache error page has no design at all. The archive uses Georgia and Verdana, drawn by Matthew Carter for Microsoft's Core fonts for the Web in 1996. They were on marigold's computer, and they are still installed almost everywhere, so the archive speaks in the fonts that survived.
- The site loads nothing from any other server. There are no web fonts, remote images or libraries. A site about link rot shouldn't depend on links that can rot.
- Marigold's pages sit in a 780px column, the width of the screens they were made for. On a phone, the "best viewed at 800x600" badge text changes to a joke about the screen in your hand.

## Technical research

Techniques beyond the basics covered in class, and where to find them in the code:

| Technique | What it does here | Where |
| --- | --- | --- |
| CSS animations with `forwards` and `animation-play-state` | decay that holds its final state; hover and focus pause it | `css/base.css` section 3 |
| `:visited` styling | visited links vanish; only colour properties are allowed for privacy, and transparency is ignored, so the link is painted the exact panel colour | `css/base.css` section 4 |
| `attr()` in `content` + `position: fixed` | a browser-style status bar showing each link's `data-status` | `css/base.css` section 5 |
| `box-shadow` pixel art | the cat is one 1em element with about 200 shadows; `font-size` scales it; a second layer blinks | `css/homepage.css` section 7 |
| CSS counters | guestbook numbering; "you have kept 2 of 4 poems"; line numbers in the source listing | `homepage.css` 10 and 13, `archive.css` 6 |
| Checkbox and radio hacks with `~` | "keep a copy" on poems; the archive timeline | `homepage.css` 10, `archive.css` 2 |
| `:target` | parked-page replies; highlighted source lines | `status.css` 4, `archive.css` 6 |
| `:placeholder-shown` | the guestbook warning appears only once you start typing | `homepage.css` 13 |
| Animated `z-index` with `steps()` | a random button with no JavaScript: four stacked links take turns on top, and the moment you click decides where you go | `homepage.css` 14 |
| `<meta http-equiv="refresh">` | the endless 301 loop; HTML only, no script | `moved-1.html` to `moved-3.html` |
| Broken `<img>` with alt text | photos that exist only as descriptions | `cat.html` |
| `<details>` / `<summary>` | the guestbook spam is folded away; opening it changes the entry numbers after it | `guestbook.html` |
| `::selection` | the invisible-ink message appears when selected | `archive.css` 4 |
| CSS subgrid | lines, code and notes in the source listing stay aligned | `archive.css` 6 |
| GitHub Pages `404.html` | any address that doesn't exist on the site shows my 404 page | `404.html` |

## File structure

```
index.html        marigold's homepage (the front door)
poems.html        four poems, decaying, with "keep a copy"
cat.html          six photos that survive only as alt text
links.html        links to dead sites
guestbook.html    2001 to 2009: friends, strangers, spam, goodbye
webring.html      the meadow ring and its CSS-only random button
about.html        then and now
source.html       marigold's original HTML, annotated
archive.html      timeline of saved copies, the 2026 message, statement, sources
404.html          Not Found (styles inline, see below)
gone.html         410 Gone
moved-1/2/3.html  301 Moved Permanently, in a loop
parked.html       the domain after it was sold
css/base.css      shared systems: decay, ghost links, status bar, accessibility
css/homepage.css  marigold's pages
css/status.css    410, 301 and parked pages
css/archive.css   archive and view-source pages
```

The banner, navigation and footer are repeated in every one of marigold's pages, because static HTML has no way to include one file in another. Each file opens with a comment explaining what the page does, and each CSS file has a numbered table of contents.

## Testing

- Every page was checked in Chromium at desktop width (1000px) and on an emulated iPhone 13 (390px). No page scrolls sideways on a phone.
- The interactions were tested over a local web server: hover status bar, poem counter, about-page swap, guestbook warning and form, archive timeline and invisible ink, the 301 loop (moved-3 forwards back to moved-1), parked-page `:target` replies, and the random button (12 clicks went to all four destinations).
- HTML checked with html-validate and CSS with csstree-validator. The CSS has no errors. The only HTML errors are the three 6-second meta refreshes, which I kept on purpose (see "Accessibility").
- Not yet tested in Firefox or Safari. Firefox shows broken images differently (alt text without the broken-image icon), so the cat page will look slightly different there.

## Challenges

- Ghost links didn't work in testing at first. Headless Chromium doesn't paint `:visited` styles at all. In a full browser they still didn't appear when I opened pages by typing their address. I found out that since Chrome 136 (2025), a link only counts as visited if you reached it by clicking from the same site ("partitioned" visited links, a privacy change). Clicking through the site works as intended. I changed my code comments to say this accurately.
- `position: fixed` breaks inside filters. The status bar is a fixed `::after` on each link, but any ancestor with `filter` or `transform` turns "fixed" into "relative to that ancestor". Because decay uses `filter`, I had to restructure the HTML so that links with a status are never inside a decaying block. On the links page, each description decays on its own instead of the whole list item.
- Transparency doesn't work with `:visited`. Browsers ignore the alpha channel of visited colours, so a link can't fade to transparent. The workaround is to give every panel a `--panel` custom property and paint visited links in that exact colour.
- GitHub Pages serves `404.html` at whatever address was requested, so a relative stylesheet link would break for nested addresses. I put the 404 page's CSS inside the page and left a commented-out `<base href>` with instructions for project sites.
- The under-construction tape needed to loop seamlessly. It loops by moving its background by one repeat. For a stripe at -45 degrees with a 28px period, that is 28 x the square root of 2 = 39.6px horizontally.
- In the annotated source, each line of the listing is its own grid, so the note column wandered from line to line. CSS subgrid makes every line share the listing's columns.

## Accessibility

- Visitors whose system asks for reduced motion get a still version: blocks shown half-decayed, no marquee, blink, loading screen or countdown.
- Decay can be paused from the keyboard as well as the mouse (`:focus-within`), and the about-page swaps and the invisible ink also open with Tab.
- Phones and tablets can't hover, so on touch screens visited links stay faintly visible instead of disappearing completely.
- Lost poem lines are drawn as empty boxes for sighted visitors and read as "line lost" by screen readers. The pixel cat has a text description, and decorative parts (badges, marquee, loading screen) are hidden from screen readers.
- Two deliberate tensions. The 301 pages redirect after 6 seconds, which WCAG advises against. Each has a visible countdown and a "stop following" link, but the loop is the point of the piece. The invisible ink fails contrast on purpose. Screen readers read it straight away, and keyboard focus shows it.

## Further development

With more time I would:

- Make the decay persistent. With CSS alone, every reload restores the page. A small server-side counter (or, if JavaScript were allowed, local storage) could make the site decay across all visitors over months, so that later visitors find less than earlier ones. That would make the work itself subject to link rot.
- Turn the 2026 message into a real exchange. I would like to invite real people who lost a homepage or Myspace profile to contribute their own then-and-now answers, so that marigold becomes many people.
- Test properly in Firefox and Safari, and adjust the broken-image styling for each.
- Add sound without autoplay, for example a dial-up modem recording, behind a play control, as `BGSOUND` would have done.
- Archive the work itself. Net art is especially vulnerable to the problem this piece is about. I would like to submit a capture of it to the Internet Archive and look at how Rhizome preserves net art in its ArtBase.

## Assets and sources

All visual elements are made in CSS, with no image files: the starfield background, the under-construction stripes, the pixel art cat, the 88x31 badges, the hit counter, the archive thumbnails and the parked-page layout. All text is original: the homepage, poems, guestbook entries, alt texts, links page, webring members and the 2026 message. Marigold, freehomes.net, the meadow ring, its members and every website named on the links page are invented. Their addresses appear as text only and are not real links.

Fonts: System fonts only (Comic Sans MS, Times New Roman, Verdana, Georgia, Arial, Courier New, with fallbacks). Nothing is downloaded.

No images, sounds, video or code were taken from elsewhere. The error-page wording on `404.html`, `gone.html` and the moved pages copies the standard text of the Apache web server's default error pages.

Factual sources:

- Pew Research Center (2024) *When Online Content Disappears*. https://www.pewresearch.org/data-labs/2024/05/17/when-online-content-disappears/
- Archive Team wiki, *GeoCities*. https://wiki.archiveteam.org/index.php/Geocities
- Lialina, O. and Espenschied, D. *One Terabyte of Kilobyte Age* (2010 onwards). https://blog.geocities.institute/
- Lialina, O. (2005) *A Vernacular Web*. http://art.teleportacia.org/observation/vernacular/
- Berners-Lee, T. (1998) *Cool URIs don't change*. https://www.w3.org/Provider/Style/URI
- Rolling Stone (2019) *Myspace Lost All Music Uploaded to Site Prior to 2015*. https://www.rollingstone.com/music/music-news/Myspace-lost-music-809455/
- TechCrunch (2019) on the Internet Archive's rescued Myspace songs. https://techcrunch.com/2019/04/03/the-internet-archive-has-uploaded-450000-songs-collected-before-myspaces-massive-data-loss/
- Chromium blink-dev, *Intent to Ship: Partitioning :visited links history*. https://groups.google.com/a/chromium.org/g/blink-dev/c/8dZqt8JuLdc

## Use of AI

This practice version of the project was made with Claude, an AI assistant by Anthropic, working from the assessment brief, where AI use was permitted. The code, text and this README came out of that process.
