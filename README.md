# Motion Portfolio

**Live at [aquib9911.github.io/motion-portfolio](https://aquib9911.github.io/motion-portfolio/).** Everything on the site can be changed from GitHub in the browser. No code, no software.

A one-page portfolio with Framer-style motion: a floating nav with red tooltips, hero words that rise in one by one, photo pills that flip through images, a "Read my story" bubble that opens an animated popup, opening service cards, a toolkit with sliding screens, a swipeable testimonial slider, and a footer heading that appears letter by letter.

## The files

| File or folder | What it is |
| --- | --- |
| `index.html` | The whole site: all the words, links and pictures. This is the file you edit. |
| `assets/` | Your own pictures (create it the first time you upload one, see below) |
| `README.md` | This guide |

After every change, the live site updates in 1 to 2 minutes. If you don't see it, refresh with **Ctrl + Shift + R** (Windows) or **Cmd + Shift + R** (Mac).

## Change text or links

1. Open [`index.html`](index.html) on GitHub and click the **pencil icon** (Edit).
2. Press **Ctrl + F** (Windows) or **Cmd + F** (Mac) and search for the words you see on the site, for example `Riya Kapoor` or `Turning ideas into`.
3. Change the words between the tags, for example `<b>Riya Kapoor</b>` → `<b>Your Name</b>`.
4. Click **Commit changes**.

Only change the words. Leave everything inside `< >` as it is. To add an item to a list (a testimonial, a service, a blog post), copy the whole line or block, paste it below, and change the words.

Each part of the page starts with a comment like `<!-- ============ HERO ============ -->`. Search for these names to jump to a section:

| Search for | What it changes |
| --- | --- |
| `NAV` | The floating menu at the top and the "Hire me" button |
| `HERO` | Your name, role, city, the big headline, the rating and the two buttons |
| `PROJECTS` | The project cards: name, year, client and category |
| `SERVICES` | The four opening service cards: title, text and tags |
| `TOOLS` | The toolkit icons (two letters each, like `Fg`) |
| `TESTIMONIALS` | The quotes, names and job titles, plus the scrolling client names |
| `PRICING` | The two plans, prices and what's included |
| `FAQ` | Questions and answers |
| `BLOG` | The three post titles, dates and read times |
| `CTA / FOOTER` | "Let's build something", your email, social links and the copyright line |
| `STORY POPUP` | The "Read my story" popup: bio, stats, journey and buttons |

### Things people change most

| What | Search for | Notes |
| --- | --- | --- |
| Your name | `Riya Kapoor` | It appears in 7 places, including the browser tab title. Change all of them. |
| Role and city | `Product designer` and `Mumbai` | In the hero and in the popup |
| Email for "Book a call" | `mailto:` | Change the address after `mailto:` |
| Social links | `aria-label="Behance"` (also `Dribbble`, `LinkedIn`) | Replace the `#` in `href="#"` with your profile link |
| Prices | `class="price"` | Change `₹75,000` and `/project` |
| Popup stats | `data-count` | `data-count="40"` is the number it counts up to. `data-suffix="+"` adds a + at the end. |
| "Open to new projects" badge | `Open to new projects` | Change the words, or delete the whole line to hide it |

## Add or change a picture

Every picture on the site is an `<img src="...">`. Right now they point to free sample photos online (`picsum.photos` and `randomuser.me`). To use your own:

1. On the repo's main page, click **Add file → Upload files**.
2. Drag your picture in. To put it in a folder, drag in a folder called `assets` that contains the picture.
3. Click **Commit changes**.
4. Open `index.html`, find the picture you want to replace (search for `<img src=`), and change the link to your file, for example:

   `<img src="https://picsum.photos/seed/proj-north/700/860" alt="">` → `<img src="assets/northwind.jpg" alt="Northwind app">`

Name pictures in lowercase with no spaces, for example `northwind.jpg`. JPG, PNG or WebP all work. Keep each picture under about 1 MB so the site stays fast.

| Picture | Search for | Best shape |
| --- | --- | --- |
| Your photo (hero, nav, popup) | `women/68.jpg` | Square, 400 × 400. Change all 3. |
| Hero photo pills (they flip through 3 pictures each) | `class="reel"` | Landscape, 320 × 240 |
| Project cards | `PROJECTS`, then `<img src=` | Tall, 700 × 860 |
| Service card thumbnails | `class="fan"` | Roughly square, 200 × 220 |
| Testimonial and rating faces | `randomuser.me` | Square, 200 × 200 |
| Blog thumbnails | `BLOG`, then `<img src=` | Wide, 400 × 180 |

To replace a picture you already uploaded, upload a new file with the same name. GitHub replaces the old one.

To delete a picture, open it in the repo, click the **⋯** menu, then **Delete file**.

## Change the colours

Near the top of `index.html`, search for `--accent`. The main colours are listed there:

| Setting | What it colours |
| --- | --- |
| `--accent` | The red: bubble, tooltips, stars, "Popular" badge |
| `--bg` | The light grey page background |
| `--surface` | The white cards |
| `--ink` | Headings and dark buttons |
| `--green` | The "Open to new projects" badge |

Colours are written as hex codes like `#eb495b`. Any colour picker gives you one.

## If the site looks broken after an edit

A deleted `<` or `>` or a missing quote can break the layout. Open `index.html`, click **History**, and compare with the last version that worked, or open that earlier version and copy it back.
