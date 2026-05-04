# ⚡ Blogger Code Highlighter

> A free, browser-based tool to generate **professionally styled, syntax-highlighted code blocks** ready to paste directly into Blogger's HTML editor — no plugins, no accounts, no hilite.me.

**🔗 Live tool: [batra-kapil.github.io/Code-Highlighter](https://batra-kapil.github.io/Code-Highlighter/)**

---

## What it does

Blogger doesn't support code blocks natively. The usual workaround — pasting into tools like hilite.me and copying back — is slow and inconsistent. This tool fixes that:

1. Paste your code
2. Pick your language and theme
3. Click **Generate**
4. Copy the HTML and paste it into Blogger's HTML view

Each generated block is fully self-contained — no external scripts needed in your blog post.

---

## Supported languages

| Language | Use case |
|---|---|
| JavaScript | LWC controllers, general JS |
| Apex | Salesforce Apex classes, triggers |
| HTML | LWC templates, markup |
| CSS | Stylesheets |
| SOQL / SQL | Salesforce queries |
| JSON | Custom Metadata, config files |
| XML | `.js-meta.xml`, package manifests |
| Bash | Salesforce CLI, terminal commands |

---

## Supported themes

| Theme | Style |
|---|---|
| One Dark | Dark — Atom-inspired (default) |
| GitHub Light | Light — clean and minimal |
| VS Code Dark | Dark — familiar VS Code palette |
| Monokai | Dark — classic Sublime Text look |
| Night Owl | Dark — easy on the eyes |

---

## How to use

### Generating a code block

1. Open the tool at **[batra-kapil.github.io/Code-Highlighter](https://batra-kapil.github.io/Code-Highlighter/)**
2. Select the **language** from the dropdown
3. Add an optional **file label** (e.g. `riskButton.js` or `HTML — template`) — this appears in the header bar of the code block
4. Paste your code into the text area
5. Choose a **theme**
6. Click **Generate highlight →**
7. Check the live **Preview** below
8. Click **Copy HTML** or **Download as .html snippet**

### Pasting into Blogger

1. In Blogger, open your post
2. Click the **HTML view** button (`< >`) in the editor toolbar
3. Place your cursor where you want the code block
4. Paste the copied HTML
5. Switch back to **Compose** view to confirm it looks right
6. Repeat for each code block in the post

> Each code block is independent — you can use different themes for different blocks in the same post.

---

## Self-hosting / forking

Want your own copy?

1. Fork this repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Save — your copy will be live at `https://YOUR-USERNAME.github.io/Code-Highlighter/`

No build step, no dependencies to install. It's a single `index.html` file.

---

## Built with

- [Prism.js](https://prismjs.com/) — syntax highlighting engine
- [JetBrains Mono](https://www.jetbrains.com/lp/mono/) — monospace font
- Vanilla HTML, CSS, JavaScript — zero frameworks

---

## About

Built for [SalesforceBolt.com](https://salesforcebolt.com) — a blog for Salesforce developers and admins.

If you find this useful, consider checking out the blog for tutorials on LWC, Apex, SOQL, Agentforce, and more.

---

*Contributions and theme suggestions welcome — open an issue or PR.*
