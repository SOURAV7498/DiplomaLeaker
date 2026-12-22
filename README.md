# RooMODS Mechanical Semester 3 Lectures

Static lecture portal (single HTML file).

## GitHub Pages

1. GitHub par naya **public** repository banao (e.g. `mech-lectures`).
2. Is folder ko push karo:
   ```
   git init
   git add index.html README.md
   git commit -m "Add lecture portal"
   git branch -M main
   git remote add origin https://github.com/<username>/mech-lectures.git
   git push -u origin main
   ```
3. Repository -> Settings -> Pages -> Source: **Deploy from a branch**
   -> Branch: **main**, Folder: **/ (root)** -> Save.
4. 1-2 minute baad: https://<username>.github.io/mech-lectures/

`index.html` ki wajah se root URL se hi portal khul jayega.
