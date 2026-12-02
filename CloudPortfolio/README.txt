CLOUD PORTFOLIO – START HERE

1. Open this folder in Visual Studio Code.
2. Open index.html and replace:
   - Your Name / YOURNAME
   - Your City, college name and graduation year
   - Email address
   - LinkedIn and GitHub links
   - Sample project details and skills
3. Open 404.html and replace YOURNAME with your portfolio brand.
4. Save all files.
5. Preview index.html using the VS Code Live Server extension, or open index.html in a browser.
6. Test the 404 page by opening 404.html directly. This is only a local design check.
7. In Azure Portal, create a Storage Account (StorageV2, Standard, LRS).
8. In the Storage Account, open Data management > Static website.
9. Enable it. Set Index document name to index.html and Error document path to 404.html. Save.
10. Open Containers > $web and upload index.html, 404.html, style.css and script.js.
11. Copy the Primary endpoint from the Static website page and open it.
12. Test a missing URL, for example https://YOUR-ENDPOINT/example-missing-page.html

IMPORTANT:
- Upload the files directly into the root of $web, not inside an extra CloudPortfolio folder.
- If you change CSS or JavaScript, upload the updated file again.
- Replace all sample personal information before publishing.
- This is a static site. It does not have a backend, database, login or private content.
- Azure Storage static website hosting is publicly readable.
