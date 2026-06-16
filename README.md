# AWS Orange Arrow — Website

Cloud concepts, explained in minutes. Static site for **awsorangearrow.cloud**, hosted on GitHub Pages.

## What's inside

```
.
├── index.html        # the entire website (single page)
├── assets/
│   └── logo.jpg       # brand logo
├── CNAME              # custom domain mapping (awsorangearrow.cloud)
├── .nojekyll          # tells GitHub Pages to skip Jekyll processing
└── README.md
```

## How to deploy (GitHub Pages)

1. Put these files in the **root** of your `awsorangearrow/portfolio` repo
   (or create a new repo, e.g. `website`). Keep the folder structure exactly as above.
2. Push to the `main` branch.
3. In the repo: **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main** · Folder: **/ (root)** · Save
4. Still in **Settings → Pages**, under *Custom domain*, enter `awsorangearrow.cloud` and Save.
   (The `CNAME` file already sets this, so it should auto-fill.)
5. Tick **Enforce HTTPS** once the certificate is issued (can take a few minutes).

## DNS setup on Hostinger

In Hostinger DNS for `awsorangearrow.cloud`, add these records:

**Apex domain (awsorangearrow.cloud)** — four A records pointing to GitHub:

| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

**www subdomain** — one CNAME:

| Type | Name | Value |
|------|------|-------|
| CNAME | www | awsorangearrow.github.io |

> Replace `awsorangearrow.github.io` with `<your-github-username>.github.io` if the
> repo lives under a different account. DNS propagation can take 30 min – a few hours.

## Updating content later

- **Add a topic / mark a video live** → edit the `topics` array in the `<script>` near the
  bottom of `index.html`. Each entry is `{tag, name, cat}`. You can later add a `url` field
  and turn the cards into links.
- **Change links** → search `index.html` for the platform name; all social URLs live in the
  nav, hubs section, connect section, and footer.
- **Logo** → replace `assets/logo.jpg` (keep the same filename, or update references).

## The "Ask" form

The contact form opens the visitor's email app pre-filled to `gpkfin474@gmail.com`
(no backend needed — works on static hosting).

To collect submissions automatically instead, swap the `sendBtn` handler for a
[Formspree](https://formspree.io) or [Google Forms](https://forms.google.com) endpoint later.
