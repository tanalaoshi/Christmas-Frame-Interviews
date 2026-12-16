# Christmas Audio QR Player (private per-student links)

One website. Each student's QR code plays only that student's recording.
The player shows no number and no Prev/Next buttons.

## Set up (about 10 minutes)

1. Create a new **public** GitHub repository (e.g. `audio-player`).
2. **Add file → Upload files**: upload `index.html`, `qr-generator.html` and the `audio` folder.
3. **Settings → Pages**: Deploy from a branch → `main` and `/ (root)` → Save.
4. Your site will be at `https://YOURNAME.github.io/audio-player/`.
5. Open `.../qr-generator.html`, enter a **secret phrase**, and click **Generate**.
   Download or print the codes. The number under each code is for you only.
6. Write your secret phrase down somewhere safe. Never change it.

## Adding recordings

1. Name each recording by student number: `001.mp3`, `002.mp3` ...
2. On `qr-generator.html`, Step 2: choose the files, click **Make renamed ZIP**
   (same secret phrase as before).
3. Unzip, and upload the renamed files into the `audio` folder on GitHub (100 files per upload).

Each QR link looks like `https://YOURNAME.github.io/audio-player/?id=3fa91c0d77b2`.
The audio file is `audio/3fa91c0d77b2.mp3`. Nobody can guess another student's link.

## Privacy note

A public GitHub repository can be browsed by anyone who finds it, including the `audio` folder.
The scrambled names stop casual guessing, but they don't hide files from someone who opens the repository page.
Don't share the repository link, and don't use real names in any file.
For stronger protection, use a private repository with a host that supports password or private links.
