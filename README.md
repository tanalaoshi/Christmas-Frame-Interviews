# Christmas Audio QR Player (private per-student links)

One website. Each student's QR code plays only that student's recording.
Students are identified by class and number, like 601-05 or TOS-07.

## Set up (once, about 10 minutes)

1. Create a new **public** GitHub repository (e.g. `audio-player`).
2. **Add file → Upload files**: upload `index.html`, `qr-generator.html` and the `audio` folder.
3. **Settings → Pages**: Deploy from a branch → `main` and `/ (root)` → Save.
4. Your site will be at `https://YOURNAME.github.io/audio-player/`.

## Step 1: QR codes

1. Open `https://YOURNAME.github.io/audio-player/qr-generator.html`.
2. Choose a **secret phrase**, type it twice, and write down the phrase and the 4-character
   **check code** shown. Never change the phrase.
3. Check the class list (default 601, 602, 603, 604, TOS with 27 students each; edit as needed).
4. Click **Generate QR codes**, then **Download all as ZIP** or **Print sheet** (one page group per class).
   Each code is labeled with its class and number, e.g. `601-05`.

TOS students are numbered by their order on your list. Keep your numbered name list safe.
It is the only link between a student and a number.

## Step 2: Recordings

1. Name each recording as you record: `601-05.wav`, `603-14.m4a`, `TOS-07.mp3` etc.
   (also accepted: `601_5`, `tos 7`, `601-05 (retake)`). Recording order doesn't matter.
2. On `qr-generator.html`, Step 2: re-enter the same secret phrase (check that the check code
   matches yours), and choose the files.
3. Fix anything in the table (wrong class or number, ▶ to listen, tick **skip** for bad takes).
   Two files for the same student show in red. Skip one.
4. Click **Convert and download ZIP**. Each recording becomes a small mono MP3 (64 kbps, about
   0.4 MB per minute) with a private filename.
5. Unzip, and upload the files into the `audio` folder on GitHub (up to 100 files per upload).
   Later batches simply add to it. A re-recorded student overwrites their old file.

The table also shows which students in each class still have no recording.

## Privacy note

A public GitHub repository can be browsed by anyone who finds it, including the `audio` folder.
The scrambled names stop guessing, but they don't hide files from someone who opens the repository page.
Don't share the repository link, and don't use names in any file or label.
Keep the original recordings and your name list somewhere safe, offline.
