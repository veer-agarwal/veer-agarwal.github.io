# Veer Agarwal portfolio site

One file (`index.html`) plus a `media/` folder. No build step.

## Put it on GitHub Pages

1. On GitHub, make a new public repository named `veer-agarwal.github.io`.
   (That exact name makes the site live at https://veer-agarwal.github.io/.
   Any other name works too, and the site lands at https://veer-agarwal.github.io/REPO-NAME/.)
2. Click **Add file > Upload files**, drag in `index.html` and the `media` folder, and commit.
3. Go to **Settings > Pages**. Under "Build and deployment", pick **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. Wait a minute or two, then open the address Pages shows at the top.

## Fill in your links and media

Open `index.html` and find the `SITE` block near the top of the script:

```
const SITE = {
  linkedin: "https://www.linkedin.com/in/veeragarwal/",
  github: "https://github.com/veer-agarwal",
  email: "",
  resume: "",
  media: { turret: "", arc: "", arm: "", glove: "", droid: "", stats: "" },
  code:  { turret: "", arc: "", arm: "", glove: "", droid: "", stats: "" }
};
```

- `email`: the address you want recruiters to use. Leave it empty to hide the email button.
- `resume`: put your resume PDF in the repo (for example `resume.pdf`) and write `"resume.pdf"`.
- `media`: put each video or photo in `media/` and write its path, for example
  `turret: "media/turret.mp4"`. `.mp4`, `.webm` and `.mov` play as videos; anything else shows as an image.
  An empty slot shows a drawing instead, so the page never looks broken.
- `code`: a GitHub repo link for a project adds a "See the code" button to it. The turret and arm already point to your robotarm repo.

The turret demo at the top ports the Kalman filter and 30 ms lead from `turret_predict.py` and the fire rule from `turret_hud.py` in that repo.

Keep each video under about 25 MB (GitHub refuses files over 100 MB). An `.mp4` from your phone usually plays fine.

## Adding the PCB later

Ask Claude to add a PCB project card, or copy one entry in the `P` list in the script and change its text.
