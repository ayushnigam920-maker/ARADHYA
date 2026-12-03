# ARADHY CONVENT PUBLIC SCHOOL Website

A static, multi-page website styled using the supplied MergeSMP reference design language: near-black background, blue/cyan accents, glass surfaces, sticky navigation and the Russo One / Chakra Petch / Manrope font pairing. School content has been adapted for an educational institution.

## Edit school details
Open `js/config.js`. The website reads the school name, board, leadership, address, phone numbers, student count, fees, classes, facilities, features, FAQs, announcements, email and social links from this file. Save and refresh the page after editing.

The contact form intentionally does not pretend to submit to a server. Add a valid school email to `email` in `js/config.js`; the form will then open the visitor's default email application using a `mailto:` link. If no email is configured, the form explains that and displays the school phone numbers.

## Run locally
Open `index.html` in a browser. All page links and assets use relative paths; no build step, Node.js, database or paid hosting is required.

## Publish with GitHub Pages
1. Extract the ZIP.
2. Upload the contents of this folder (not an extra enclosing folder) to the root of your GitHub repository.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then Save.

## Project structure
- `index.html`, `about.html`, `features.html`, `academics.html`, `facilities.html`, `fees.html`, `faq.html`, `contact.html`
- `404.html` and `.nojekyll`
- `css/style.css` shared responsive design system
- `js/config.js` editable school configuration
- `js/main.js` shared page renderer and interactions
- `assets/logo.svg`, `assets/favicon.svg` custom AN monogram

## Important accuracy note
The displayed fees, class list, facilities, leadership and contact information are only those provided for this project. The website does not claim unprovided affiliations, achievements, exam results, policies or admission availability. Confirm official details with the school before publishing.
