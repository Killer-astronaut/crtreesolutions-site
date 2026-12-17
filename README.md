# C&R Tree Solutions LLC website

Static site for crtreesolutions.com. Plain HTML, no build step: edit a file, commit, push, and GitHub Pages publishes it in about a minute.

- `index.html`: the whole home page (services, team, FAQ, estimate form).
- `privacy.html`: privacy policy, linked from the form and the footer.
- `logo.png`: the C&R Tree Solutions logo (cut from a phone screenshot; swap in the original file when we have it, same name).
- `favicon.png`, `apple-touch-icon.png`, `icon-tree.png`: the tree from the logo.
- `share-image.png`: the picture shown when the link is shared.

## Estimate form

No prices or size questions on purpose: every tree job is quoted on site.
The form sends through C&R's existing Formspree form (`https://formspree.io/f/xgayedyr`, the same one the C&R Land Solutions site uses), so requests arrive in the company Gmail with "New tree estimate request" in the subject. Both sites share the free plan's 50 submissions a month.
If Formspree can't be reached, the form says so and offers a pre-filled email to the address in `ALERT_EMAILS` and a call button.

## Phone numbers

Carl's 304-377-8341 is the 24/7 emergency line everywhere (header, emergency band, mobile Call button). Search for `3043778341` to change it.

## Christmas theme

Lights over the headline, frost in the top section's corners and light snowfall. To turn it off after the holidays, change `<body class="holiday">` to `<body>` in `index.html` and push.
