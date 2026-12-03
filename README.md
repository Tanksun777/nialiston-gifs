# NiaListon GIFs

A static GIF gallery for GitHub Pages. No build step needed.

## Deploy
1. Create a new GitHub repository (for example `niaListon-gifs`).
2. Upload everything in this folder (`index.html`, `about.html`, `style.css`, `.nojekyll`, `README.md` and the `gifs/` folder).
3. Go to **Settings -> Pages**, set **Source** to `Deploy from a branch`, pick `main` and `/ (root)`, then Save.
4. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Add or rename GIFs
Put the file in `gifs/` and add a line to the `GIFS` list near the bottom of `index.html`:

    {file:"15_NiaListon.gif", title:"My New GIF", tags:["solo","reaction"]},

Tags used by the filter buttons: `solo`, `group`, `reaction`, `scenery`.
