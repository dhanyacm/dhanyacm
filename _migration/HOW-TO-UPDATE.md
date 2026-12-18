# How to update the site

Everything below is plain text. Edit the file on GitHub (pencil icon), write a short note, and commit. GitHub Pages republishes within a minute or two.

| To change | Edit | Notes |
|---|---|---|
| Things I'm Building (projects and client sites) | `_data/projects.yml` | Copy an entry. `show: false` hides it. Leave out any link that does not exist yet |
| Creations (paintings, crafts, embroidery) | `_data/creations.yml` | Put the picture in `images/creations/`, give it `alt` text, set `category: painting` to also show it on the Paintings page |
| Now page | `_data/now.yml` | Update the lists and the `updated` date. Empty lists are hidden |
| Homepage tiles and intro | `index.html` | Each tile is one `<article>` block. Keep the same markup |
| Menu | `_includes/header.html` | |
| Contact form | `_includes/footer.html` | Sends through formsubmit.co. The first message after publishing triggers an activation email to your inbox; click the link once |
| Page descriptions (search results, link previews) | `description:` at the top of each page | |

Pages with `noindex: true` at the top (Life Goals) are kept out of search engines and the sitemap, but anyone with the address can still open them.
