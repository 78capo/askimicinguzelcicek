# The language of love — a cinematic 3D typographic flower

A peony-rose drawn entirely with sentences that mean "I love you" in 117 languages, each in its native script. About 23,000 sentences gather out of the dark. They form a tiny closed bud, which rises on a growing stem and opens layer by layer into a full bloom above a glossy black mirror. The whole sequence takes about 30 seconds.

There is no flower mesh anywhere. Every petal, sepal, leaf, the stem and the spiral centre are sentence quads. The parametric surfaces in `src/utils/petalCoordinates.js` only tell sentences where to stand and are never rendered. Remove the text and nothing remains.

## Run locally

```bash
npm start              # installs, then starts Vite and opens the browser
npm run dev            # dev server only
npm run build:single   # one self-contained HTML file in dist-single/
```

There's no on-screen UI. After the 30-second sequence you can drag to orbit and scroll to zoom. Press **R** to replay. Dev-only URL helpers: `?seek=18&pause` freezes a moment, and `&view=radius,azimuth,elevation,targetY` sets the camera.

## Deploy to GitHub Pages

This project is configured to deploy to GitHub Pages automatically via GitHub Actions. Follow these steps to publish it on GitHub's own website:

### 1. Create a GitHub repository

1. Go to https://github.com/new and create a new repository named `love-words-flower` (public or private).
2. Do **not** initialize with README, .gitignore, or license (this folder already has them).
3. Copy the remote URL (e.g. `https://github.com/<your-username>/love-words-flower.git`).

### 2. Push this project to GitHub

```bash
git init
git add .
git commit -m "Initial commit: love-words-flower"
git branch -M main
git remote add origin https://github.com/<your-username>/love-words-flower.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. In your repository on GitHub, go to **Settings** › **Pages**.
2. Under **Build and deployment** › **Source**, select **GitHub Actions**.
3. Push to `main` again (or trigger the workflow manually from the **Actions** tab).
4. Your site will be live at: `https://<your-username>.github.io/love-words-flower/`

### 4. (Optional) Open as a single HTML file

If you just want to open the flower directly in any browser without GitHub Pages:

```bash
npm run build:single
```

This produces `dist-single/love-words-flower.html` — one self-contained file. You can:
- Open it directly in your browser: `dist-single/love-words-flower.html`
- Upload it to GitHub as a repository file and open it from github.com
- Share it as a standalone HTML file

### 5. Update the site URL

Edit `package.json` and replace `<your-username>` with your actual GitHub username:

```json
"homepage": "https://<your-username>.github.io/love-words-flower"
```

## Türkçe — GitHub Sayfasýna Yayýnlama

Bu projeyi GitHub'ýn kendi sitesinde açabileceðiniz þekilde GitHub Pages üzerinden yayýnlayabilirsiniz.

### 1. GitHub deposu oluþturun

1. https://github.com/new adresine gidin ve `love-words-flower` adýyla yeni bir depo oluþturun (genel veya özel olabilir).
2. Depoyu **ilk sayfaya README, .gitignore veya lisans ile baþlatmayýn** (bu klasörde zaten mevcut).
3. Uzak depoyu kopyalayýn (örn. `https://github.com/<kullanici-adiniz>/love-words-flower.git`).

### 2. Projeyi GitHub'a yükleyin

```bash
git init
git add .
git commit -m "Ýlk iþlem: love-words-flower"
git branch -M main
git remote add origin https://github.com/<kullanici-adiniz>/love-words-flower.git
git push -u origin main
```

### 3. GitHub Pages'i etkinleþtirin

1. GitHub deposunuzda **Settings** › **Pages** bölümüne gidin.
2. **Build and deployment** › **Source** bölümünden **GitHub Actions** seçeneðini seçin.
3. `main` dalýna tekrar pushlayýn ya da **Actions** sekmesinden iþ akýþýný el ile tetikleyin.
4. Siteniz þu adreste yayýnlanacak: `https://<kullanici-adiniz>.github.io/love-words-flower/`

### 4. (Ýsteðe baðlý) Tek dosyalý HTML olarak açýn

GitHub Pages olmadan çiçeði doðrudan tarayýcýda açmak isterseniz:

```bash
npm run build:single
```

Bu komut `dist-single/love-words-flower.html` — tek ve kendi içinde bütün bir dosya üretir. Bunu þu þekilde kullanabilirsiniz:
- Tarayýcýda doðrudan açýn: `dist-single/love-words-flower.html`
- GitHub deposuna bir dosya olarak yükleyip github.com'dan açýn
- Baðýmsýz bir HTML dosyasý olarak paylaþýn

### 5. Site URL'sini güncelleyin

`package.json` dosyasýný düzenleyin ve `<your-username>` yerine kendi GitHub kullanýcý adýnýzý yazýn:

```json
"homepage": "https://<kullanici-adiniz>.github.io/love-words-flower"
```

## Structure

```
src/
  App.jsx                         fonts -> atlas -> flower guides -> <Experience>
  components/
    Experience.jsx                scene, lights, fog, post-processing, master timeline
    TypographyFlower.jsx          all sentences: one instanced geometry, 2 draw calls
    ReflectiveFloor.jsx           real planar reflection (drei MeshReflectorMaterial) + contact shadows
    ParticleSystem.jsx            fine floating light motes
    CameraController.jsx          scripted cinematography, then OrbitControls
  animations/growthTimeline.js    the 30 s GSAP timeline (flower + camera in one)
  shaders/wordShaders.js          flight, assembly, unfolding, bending, growth, sway, lighting
  utils/
    languageData.json             117 verified translations
    petalCoordinates.js           invisible guides: stem, leaves, sepals, 72 phyllotaxis petals, spiral centre
    typographyPlacement.js        lays sentences end-to-end along guide lines, packs GPU attributes
    textAtlas.js / fonts.js       shaped multilingual glyph atlas from subsetted Noto fonts
tools/build_fonts.py              re-subsets fonts after editing languageData.json
```

### Timeline

| s | What happens |
|---|---|
| 0–5 | A tiny closed bud of sentences appears on a short stem |
| 5–10 | The bud grows and rises, sepals and leaves form, the camera follows |
| 10–16 | Outer petals unfold one at a time |
| 16–23 | Inner petals assemble and bloom, and the spiral centre closes in |
| 23–27 | Full bloom settles and starts a gentle sway |
| 27–30 | The camera pulls back to reveal the flower and its reflection, then hands over to free orbit |

### Why not troika-three-text for the sentences

troika doesn't apply full OpenType shaping to Indic and Southeast Asian scripts, so Hindi, Bengali, Tamil, Telugu, Khmer, Burmese and others would render incorrectly. Each sentence is shaped once by the browser into a texture atlas. It is then drawn as a real 3D quad, bent onto its guide surface, which keeps every script correct and the whole flower to two draw calls.

## Tuning

- Petal count, shape and opening: the `NP` loop in `petalCoordinates.js` (`phi` / `bend` are bud›bloom angles)
- Density: `buildFlower(..., { density })` in `App.jsx` (phones use 0.6 automatically)
- Timing and camera: `growthTimeline.js`
- Mirror: `ReflectiveFloor.jsx` (`mixStrength`, `blur`, `mixBlur`)
