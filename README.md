# Personal site

A plain Jekyll site that GitHub Pages builds on every push. There's no theme and no build step on your machine.

## Writing a post

1. Add a file to `_posts/` named `YYYY-MM-DD-short-title.md`.
2. Start it with front matter:

   ```
   ---
   layout: post
   title: "Your title"
   description: "One line shown on the Writing page."
   ---
   ```

3. Write the post in Markdown below that. Put images in `assets/img/<post-name>/` and link to them as `/assets/img/<post-name>/file.png`.
4. Commit and push. The post goes live in about a minute.

Posts dated in the future don't publish until that date.

## Files

- `index.html`: the About page.
- `blog/index.html`: the list of posts.
- `_layouts/`: the page templates.
- `assets/css/style.css`: all the styling.
