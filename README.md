# Brain Teaser Cards — how to install

This page has English word brain teaser cards for phones, tablets, laptops and PCs.

Content: 6 rounds × 10 cards = 60 cards.

Pick **Round 1** to **Round 6** from the buttons at the top. If the round buttons do not fit, scroll the button bar sideways. Swipe the card left for the next card, or right to go back. You can also use the **‹ Back** and **Next ›** buttons. On a computer, the left and right arrow keys move between cards. After students guess, tap **Reveal answer** to show only the answer.

On wide screens, the layout widens automatically (wide view) for laptops and PCs. On a phone turned sideways (landscape), the card splits in two columns so the Reveal and Back/Next buttons fit on one screen. Progress and score are saved on the device (localStorage). Reset asks for confirmation before it clears progress in all rounds. After install, the page opens without internet.

## Install to GitHub Pages (one time only)

1. Create a new repo on GitHub, for example: `kartu-brain-teaser`. Choose **Public**.
2. Click **Add file → Upload files**. Upload all files in this folder:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `logo.webp`
   - `README.md` (optional)
3. Click **Commit changes**.
4. Open **Settings → Pages**. Under **Branch**, pick `main` and the `/ (root)` folder. Click **Save**.
5. Wait 1–2 minutes. The address shows on that page:

   `https://YOUR-USERNAME.github.io/kartu-brain-teaser/`

6. Open that address in Chrome on your phone. Wait until the page loads fully.
7. Chrome → three-dot menu → **Add to Home screen**.

   On iPhone: Safari → Share icon → **Add to Home Screen**.

After step 6, the page is stored on the phone and opens without internet.

## If the address opens but shows code text

The file `index.html` must be in the top level of the repo, not inside a subfolder.

## Changing the content

All cards are in `index.html`, in the `const SETS = [...]` part inside the `<script>` tag. Each card has `html` (the picture), `answer` (the text shown on Reveal), and `accept` (lowercase phrases accepted as correct answers). Note: the `accept` lists are stored but no code checks typed answers yet.

After you change content, raise the cache version in `sw.js`: `kartu-brain-teaser-v20` to `kartu-brain-teaser-v21` (and so on).

If you do not, the phone keeps using the old version.
