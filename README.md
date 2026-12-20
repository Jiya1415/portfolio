# Akuri Jasritha | Portfolio

A one-page portfolio. Plain HTML, CSS and JavaScript. No build step.

```
index.html          the whole site
assets/             SAHAJ photos and the rotating-machine frames (assets/spin)
README.md           this file
```

## Run it in VS Code

1. Open this folder in VS Code (File > Open Folder).
2. Install the **Live Server** extension.
3. Right-click `index.html` and choose **Open with Live Server**.

## Put it online for free (GitHub Pages)

1. Create a new public repository on GitHub, for example `portfolio`.
2. In the VS Code terminal, inside this folder:
   ```
   git init
   git add .
   git commit -m "Portfolio"
   git branch -M main
   git remote add origin https://github.com/Jiya1415/portfolio.git
   git push -u origin main
   ```
3. On GitHub: Settings > Pages > Source: **Deploy from a branch** > Branch: `main` / `(root)` > Save.
4. After a minute the site is live at `https://jiya1415.github.io/portfolio/`.
5. Add that link to your LinkedIn (Contact info and Featured) and to your resume.

Faster option: drag this folder onto https://app.netlify.com/drop and you get a link straight away.

## Edit your content

Open `index.html` and search for:

| What | Search for |
| --- | --- |
| Project cards (names, text, links, tags) | `const PROJECTS` |
| Extra projects (CodeSense, Art in Seashores) | `const MORE` |
| SAHAJ gallery photos and captions | `const SHOTS` |
| Rotating machine frames | `const FRAMES` (and the `assets/spin` folder) |
| About paragraph | `const ABOUT` |
| Skills | `class="skills-list"` |
| Experience and education | `id="experience"` |
| Email and social links | `id="contact"` |

To add a photo: put the file in `assets/` and add a line to `SHOTS`.

## Notes

- The three Streamlit apps sleep when nobody uses them. The first visit can take about 30 seconds to wake them.
- The rotating SAHAJ machine in the project card is built from the AI-generated concept video (background removed) and is labelled "concept render". The 82 frames are in `assets/spin/`. Replace them with frames of your real machine whenever you have a turntable video.
- The page uses the Kanit font from Google Fonts, so it needs internet to look exactly right.
