# Your portfolio site

One file: `index.html`. No build tools, no installs.

## Editing content

Open `index.html` in any text editor and find the block near the bottom
that starts with:

```
/* EDIT-ME */
const data = { ... }
```

Everything you'd want to change — your tagline, experience, skills, projects,
LinkedIn link — lives in that object. Change the values, save the file,
refresh your browser. That's the entire workflow. You never need to touch
the HTML, CSS, or the code below the EDIT-ME block.

To add a project, copy this shape into the `projects` array:

```js
{
  title: "Manual Reporting → Automated Dashboard",
  tag: "Process Automation",
  summary: "What was broken, what you changed, what the result was."
}
```

## Previewing locally

Just double-click `index.html` — it opens in your default browser. No server needed.

## Putting it online (free)

**GitHub Pages** (simplest, ties to your existing GitHub account):
1. Create a new repo, e.g. `portfolio`.
2. Upload `index.html` to it.
3. Repo Settings → Pages → set source to the `main` branch.
4. Your site is live at `https://<your-username>.github.io/portfolio/` within a minute or two.

**Netlify / Vercel** (also free, and gives you a nicer URL):
1. Drag the folder containing `index.html` onto netlify.com/drop — done, instantly live.

## A note on the design

The "periodic table" treatment for your skills and the chemical-equation
header are deliberate — they lean into "Corporate Alchemist" literally.
The dark navy nav and footer bookend a warm paper-toned body, like the
covers of a notebook. Typeface is IBM Plex (serif/sans/mono) — picked
because it's literally IBM's typeface, which felt right given your background.
