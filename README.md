# ARADHY CONVENT PUBLIC SCHOOL Website

A responsive, multi-page static school website using HTML, CSS and vanilla JavaScript.

## Pages
- Home
- About
- Features
- Academics
- Facilities
- Fee Structure
- Q&A
- Contact

## Edit school details
Open `js/config.js`. School name, founder, owner, board, student count, address, phone numbers, fee range, classes, facilities, FAQs, navigation and social links are configured there.

## Run locally
Open `index.html` in a browser, or use a local static server. No build step is required.

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload all files and folders while preserving the structure.
3. In repository Settings, open Pages.
4. Choose deployment from the `main` branch and `/ (root)`.
5. Save and wait for GitHub Pages to publish.

## Important notes
- Student count is initially set to `0` as requested.
- Fee range is shown as ₹800–₹2,200. The billing frequency and detailed class-wise breakdown were not provided, so the site asks visitors to contact the school.
- Facility and transport details should be confirmed with the school office.
- The enquiry form does not store data on a server. Add the school's email in `js/config.js` to let the form prepare an email through the visitor's email app.
- The school should verify all affiliation, admission, fee and facility information before publishing.
