# AEIPCC – American-Europe International Piano Concerto Competition

Official website of AEIPCC 2027. It is a single-page site with no build step.

- `index.html`: the whole site. Photos and logos are embedded inside the file.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

## Deploy with GitHub Pages
1. Upload `index.html`, `.nojekyll`, and `README.md` to the root of a repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**. Select branch `main` and folder `/ (root)`, then click **Save**.
4. After 1–2 minutes the site is live at `https://<username>.github.io/<repository>/`.

## Editing common settings
Open `index.html` and search for `const CONFIG` near the bottom of the file. You can change these settings there:
- `heroVideoId`: the YouTube video shown on the main screen.
- `social.instagram` / `social.facebook`: links for the icons at the top right.
- `applyFormUrl`: the application form link. If it is empty, the button opens a pre-filled email.
- `dates`: the application, results, and concert dates used by the countdown.

Contact: aeipcc.official@gmail.com
