# Data with Thu — Version 2.1

A bilingual (English/Vietnamese) personal portfolio and research lab connecting Data Analytics, Education, Educational Management, EdTech, and Software Development.

## What's included
- `index.html` — single-page portfolio with About, Research Areas, Projects, Research Lab, Experience, and Contact.
- `styles.css` — responsive layout and visual design.
- `script.js` — EN/VI language switch, mobile navigation, and project filters.
- `hr-analytics.html` — bilingual HR Analytics case study with project-generated charts.
- `assets/hr-analytics/` — selected aggregate charts exported from the HR Analytics project.

## Run locally
No build tools or backend are required.

1. Extract the ZIP.
2. Open `index.html` in a browser, or use VS Code Live Server.
3. Edit the content in `index.html` and translations in `script.js`.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `data-with-thu`.
2. Upload the contents of this folder to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**.
5. Choose `main` and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site.

## Before publishing — personalisation checklist
- [ ] Add the actual LinkedIn profile URL in `index.html` (search for `id="linkedinLink"`).
- [ ] Confirm the public email address.
- [ ] Add direct GitHub repository URLs for Pic2Model and any other project if desired.
- [ ] Add project screenshots / Power BI report link for HR Analytics when ready.
- [ ] Review all project descriptions and dates for accuracy.
- [ ] Consider removing the phone number from the public website; the current website intentionally uses email and GitHub only.

## Accuracy notes
- The Tutor Management & Learning Analytics initiative is labelled **Concept Stage** and is not presented as a completed product.
- The Learning Needs research direction is labelled as ongoing / notes in progress.
- HR Analytics metrics shown in the visual preview are based on the IBM HR attrition project: 1,470 employees, 16.1% attrition, and 294 high-risk employees. The visual is a designed preview, not an embedded live Power BI report.
- IELTS 6.5 is included as stated in the supplied CV.
- Experience and education details are based on the supplied CV and personal statement.

## Tech
HTML5 · CSS3 · Vanilla JavaScript · GitHub Pages


## HR Analytics case study (v2.1)
- The featured HR Analytics card links to `hr-analytics.html`.
- The case study uses aggregate charts and findings from `HR_Analytics_Onsite_EN.zip`.
- The Power BI `.pbix` file is not embedded or published in this static site. Add a Power BI Service public/embed URL only after reviewing its sharing and data privacy settings.
- Employee-level scored exports and watchlists are intentionally excluded from the public website.
