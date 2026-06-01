# Aggrego — Digital Business Card

A single self-contained page (`index.html`) for your business-card QR code.
The Aggrego logo is embedded inside the file, so the page works on its own.

## Files
- `index.html` — the card page (logo embedded; this is all you really need)
- `logo.png` — transparent navy wordmark (extra, for other uses)
- `vercel.json` — clean-URL + caching config for Vercel
- `.gitignore` — keeps junk out of the repo

---

## Publish — choose ONE path

### PATH A · Vercel by drag-and-drop (no GitHub, ~2 min)
1. Unzip this folder.
2. Go to https://vercel.com and sign in (free).
3. Click **Add New… → Project**.
4. Drag the whole `aggrego-card` folder onto the upload area (or "deploy a template / import"). Vercel detects it's a static site — no build settings needed.
5. Click **Deploy**. You get a URL like `https://aggrego-card.vercel.app`.
6. Open it on your phone to test the buttons.

### PATH B · GitHub + Vercel (recommended — easy updates)
**1) Put it on GitHub**
   - Go to https://github.com/new → name it `aggrego-card` → Create repository.
   - On the new repo page click **uploading an existing file**.
   - Drag in `index.html`, `logo.png`, `vercel.json`, `.gitignore`.
   - Click **Commit changes**.

**2) Connect to Vercel**
   - Go to https://vercel.com → **Add New… → Project**.
   - Click **Import** next to your `aggrego-card` repo (authorize GitHub if asked).
   - Framework Preset: **Other** · Build command: *(leave empty)* · Output dir: *(leave empty)*.
   - Click **Deploy**. URL: `https://aggrego-card.vercel.app`.
   - Future edits: change the file on GitHub → Vercel redeploys automatically.

### PATH C · GitHub Pages only (no Vercel)
1. Create the repo and upload the files (as in Path B step 1).
2. Repo → **Settings → Pages**.
3. Source: **Deploy from a branch** → Branch: `main`, Folder: `/ (root)` → **Save**.
4. URL appears after ~1 min: `https://<your-username>.github.io/aggrego-card/`.

---

## Use your own domain (optional, looks best on a card)
You own **aggrego-consulting.com**, so point a subdomain at the page:
1. In Vercel: Project → **Settings → Domains** → add `card.aggrego-consulting.com`.
2. Vercel shows a CNAME record. In **GoDaddy → DNS**, add that CNAME
   (Name: `card`, Value: the target Vercel gives you).
3. Wait a few minutes — your card lives at `https://card.aggrego-consulting.com`.

---

## Make the QR code (do this AFTER deploying)
The QR must encode your FINAL live URL.
- Use any generator (e.g. https://www.qr-code-generator.com), paste the URL, download as PNG/SVG.
- Or send me the final URL and I'll generate a crisp branded navy QR for print.
- Print at **≥ 2 cm**, dark QR on a light background, with quiet space around it.

## Editing the card later
Open `index.html` in any text editor. Near the top you'll find the name and the
line under it ("Strategic Sourcing & Agricultural Export") — change those freely.
Phone, email, and links are plain text in the file too.
