# Aarush Construction – Business Suite

Contents
- index.html            Public website + staff login (sign-in link is hidden for visitors; owner opens  YOUR-SITE/#admin )
- demo/index.html       Animated client presentation with Hindi narration  (YOUR-SITE/demo/)
- local/BusinessSuite.html  Same application for private use on one PC (double-click to open in Chrome/Edge)
- .nojekyll             Needed for GitHub Pages

IMPORTANT – how data works
- All business data is stored inside the browser of the device where you sign in (localStorage). Nothing is sent to a server.
- Visitors of the public website never see your data. They only see Home, About Us and Contact Us.
- Use ONE browser/device for daily work, and download Excel backups often (Backups page). To move to another PC or domain: Download Excel there, then Settings > Users & data > Restore from Excel.
- The login is a browser-side check. It keeps staff apart on a shared PC, but it is not bank-grade security. Do not store anything you would not keep on that PC.
- Enquiries from the Contact page are sent by WhatsApp / email links (the visitor presses Send). They are not stored on a server.

Before going live
1. Open YOUR-SITE/#admin and create the owner login.
2. Settings > Business: correct mobile number (the sample has 9 digits), GSTIN, PAN, bank details, Gmail address.
3. Settings > Users & data > "Start fresh (remove sample data)", after downloading an Excel backup if you want to keep the samples.
4. Replace sample photos: Settings > Business > Website photos.
5. Settings > Roles & permissions: review what staff can do.

Free public hosting (pick one)

A) Netlify Drop (easiest, 2 minutes)
   1. Go to https://app.netlify.com/drop and sign up free.
   2. Drag this whole folder onto the page. You get https://random-name.netlify.app
   3. Site settings > Change site name to something like aarush-construction.

B) GitHub Pages
   1. Create a free account at https://github.com and a new public repository, e.g. aarush-construction.
   2. Upload all files from this folder (Add file > Upload files), commit.
   3. Settings > Pages > Source: Deploy from a branch > main / (root) > Save.
   4. After about a minute: https://YOUR-USERNAME.github.io/aarush-construction/

C) Cloudflare Pages
   1. https://dash.cloudflare.com > Workers & Pages > Create > Pages > Upload assets.
   2. Upload this folder. You get https://your-name.pages.dev

Custom domain (optional, paid ~Rs 800/year): buy a domain, then add it in Netlify / GitHub Pages / Cloudflare Pages > Domains. HTTPS is free and automatic.

Needs internet on first load for: Excel (SheetJS), PDF (jsPDF, html2canvas) and fonts, all loaded from cdnjs / Google Fonts.
