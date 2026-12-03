# ARADHY CONVENT PUBLIC SCHOOL website

A static, responsive, multi-page school website inspired by the uploaded MergeSMP reference site's dark glass UI: near-black background, blue/cyan accents, blurred ambient lighting, translucent cards, sticky navigation and Chakra Petch / Manrope / Russo One typography.

## Edit school information
Open `js/config.js`. It contains the school name, board, leadership, student count, address, phone numbers, fees, classes, facilities, features, FAQs, announcements, email and social links. Save the file and refresh the website. All pages read from this single configuration.

- To change the logo, replace `assets/logo.svg` and update `logo` in config if the path changes.
- Student count is currently `0`.
- Fees only show the supplied figures: Pre-Nursery ₹800 and maximum listed fee ₹2,200 (Class XII). No payment frequency or other fee amounts are assumed.
- The contact form intentionally does not pretend to send messages. Set a valid `email` in config to make it open the visitor's default email app. Without that setting it explains that email is not configured; phone links remain available.
- The address map button opens a Google Maps search for the configured address.

## GitHub Pages deployment
1. Extract the ZIP.
2. Upload the *contents* of the `ARADHY-SCHOOL` folder to the root of your GitHub repository (so `index.html` is at repository root).
3. Commit to the `main` branch.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
6. Wait for the Pages deployment to finish and open the published site.

No Node.js, build step, database, or backend is required. Google Fonts are loaded from Google Fonts; system fallbacks are included.
