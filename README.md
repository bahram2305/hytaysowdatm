# Hytaý Iş — Landing Page

Bu bir sany statik HTML sahypa (`index.html`). Hiç hili build gerek däl — göni GitHub Pages arkaly mugt deploý edip bolýar.

## GitHub Pages arkaly deploý etmek (ädimme-ädim)

### 1. Täze repository döret
1. GitHub-a gir → sag ýokarda **"+"** → **"New repository"**.
2. Ady ber, meselem: `hytay-is-landing`.
3. **Public** ediň (GitHub Pages mugt tarify üçin public bolmaly).
4. "Create repository" bas.

### 2. Faýllary ýükle
**Wariant A — brauzerden (iň aňsat):**
1. Täze repo sahypasynda **"uploading an existing file"** baglanyşygyna bas.
2. `index.html` faýlyny süýräp taşla (drag & drop).
3. Aşakda "Commit changes" bas.

**Wariant B — Git arkaly (terminaldan):**
```bash
git clone https://github.com/SENIN-ULANYJY-ADYN/hytay-is-landing.git
cd hytay-is-landing
# index.html faýlyny şu papka göçür
git add .
git commit -m "Landing page goşuldy"
git push
```

### 3. GitHub Pages-i açyk et
1. Repo-nyň içinde **Settings** bölümine gir.
2. Çep menýuda **Pages** tap.
3. "Build and deployment" → **Source**: `Deploy from a branch` saýla.
4. **Branch**: `main` (ýa-da `master`) we papka: `/ (root)` saýla → **Save** bas.
5. 1-2 minutdan soň sahypaň şu salgyda peýda bolar:
   ```
   https://SENIN-ULANYJY-ADYN.github.io/hytay-is-landing/
   ```

### 4. Öz domeniňi birikdirmek (islege görä)
Eger öz domeniň bar bolsa (meselem `hytayis.com`):
1. Domen üpjün edijiňde (Namecheap, GoDaddy we ş.m.) DNS-e `CNAME` ýazgy goş:
   - Host: `www` → Target: `SENIN-ULANYJY-ADYN.github.io`
2. GitHub-da **Settings → Pages → Custom domain** ýerine domeniňi ýaz we saklap.

## Täzeden üýtgetmek isleseň
`index.html` faýlyny göni GitHub-yň üstünde (repo içinde faýla basyp, galam ✏️ ikonjasy bilen) redaktirläp bolýar — üýtgeşme "commit" edilen dessine sahypa täzelener (birnäçe minutdan).

## Bellik
Habarlaşma formasy häzirki wagtda diňe brauzerde ýerli (frontend) tassyklama görkezýär — maglumatlar hiç ýere ugradylmaýar. Eger hakyky arzalary email/Telegram-a ýa-da bir bazA ugratmak isleseň (mysal üçin Formspree, Google Forms ýa-da Telegram Bot API arkaly), aýt — şoňa görä JavaScript-i täzeden guraryn.
