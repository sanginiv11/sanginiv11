# Publishing your profile README

Do not upload this file to the profile repository, it is only for you.

## Files in this folder

    README.md                      the profile page
    assets/
      banner.svg, footer.svg       illustrated header and footer
      dividers/                    star and flower dividers
      headings/                    section headings (light + dark versions)
      cards/                       the five project cards (light + dark)
      panels/                      tools shelf, notebook page, milestones (light + dark)
    .github/workflows/snake.yml    optional contribution snake

## Steps

1. Open the existing repository github.com/sanginiv11/sanginiv11 (your profile README repo).
2. Replace its README.md with this one.
3. Upload the whole `assets` folder (drag the folder into the GitHub "Add file > Upload files" page, or use git).
4. Optional snake: also upload `.github/workflows/snake.yml`, then go to the Actions tab, open "Generate contribution snake" and click "Run workflow". When the `output` branch appears, open README.md and delete the `<!--` and `-->` lines around the snake block.
5. Open github.com/sanginiv11 and hard-refresh (Ctrl/Cmd + Shift + R). GitHub caches images, so the first load can take a minute.

With git:

    git clone https://github.com/sanginiv11/sanginiv11
    cd sanginiv11
    # copy README.md, assets/ and .github/ into this folder
    git add .
    git commit -m "Redesign profile README"
    git push

## Things worth knowing

- Light and dark mode: every card, panel and heading has a light and a dark file and switches with your GitHub theme. The banner, footer and dividers use one night-time palette that works in both.
- The three stats widgets in "A Little Activity" are the only external dependency (free community services hosted on Vercel). They are styled to match, but they can be slow or rate-limited. If one ever breaks, delete its `<picture>` block from README.md and nothing else is affected.
- Stats only fill in once the account has public activity. Private contributions need "Include private contributions on my profile" turned on in GitHub settings.
- Edit text: the project descriptions and milestones live inside the SVG files (open them in a text editor and change the `<text>` lines). Alt text in README.md should be updated to match.
- Email: the Say Hello section shows your Gmail address from your resume. Remove that link if you would rather not list it publicly.
