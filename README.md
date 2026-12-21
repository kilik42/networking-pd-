# The Wi-Fi Is Down

A one-hour, beginner networking lesson hosted by TESSERA. Learners use real networking commands in a browser simulation, with a live network map, to find out why the library cannot reach the attendance site.

## Put it on GitHub Pages

1. Create a new public repository on GitHub (for example `wifi-is-down`).
2. Upload everything in this folder **with the git command line**, not the browser uploader (the browser uploader can drop files that start with a dot):
   ```
   git init
   git add .
   git commit -m "Wi-Fi Is Down lesson"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/wifi-is-down.git
   git push -u origin main
   ```
3. On GitHub: **Settings > Pages > Source: Deploy from a branch > main / (root) > Save**.
4. After a minute the lesson is live at `https://YOUR-USERNAME.github.io/wifi-is-down/`.

## What's inside

| File | What it is |
| --- | --- |
| `index.html` | The whole lesson: terminal, network map, missions, host mode, TESSERA briefing |
| `img/` | TESSERA's avatar and hologram still |
| `audio/` | 57 TESSERA voice clips, named by script ID (for example `m5_brief.mp3`) |

## Test before the session

Open the page, click **Watch TESSERA's briefing**, press **Play**, and make sure you hear her. Then click **Host mode** and try each phase button.

Note: some school web filters block `github.io` addresses. Open the page on the PD network ahead of time. If it's blocked, use the CodeHS version instead.
