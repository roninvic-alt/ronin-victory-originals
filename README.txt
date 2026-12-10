RONIN VICTORY ORIGINALS - static EPUB library

ADD A BOOK
1. Put the .epub in the books/ folder.
2. (Optional) put a cover .jpg/.png in a covers/ folder.
3. Add an entry to books.json (copy the existing one, change slug/title/file/etc).

HOST IT FREE (no server code needed)
- Cloudflare Pages / Netlify: drag this whole folder onto their dashboard.
- GitHub Pages: push the folder to a repo, enable Pages.
Do NOT just double-click index.html to test; browsers block loading files from disk.
Run a local test with:  python3 -m http.server 8000   then open http://localhost:8000

Make sure your host serves .epub as application/epub+zip (Netlify and Cloudflare do by default).
