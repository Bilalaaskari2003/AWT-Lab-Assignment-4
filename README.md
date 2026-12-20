# CSC337 • Advanced Web Technologies

[Download the project](assignment-source.zip) · [Word report](Lab_Assignment_4.docx)

Extract assignment-source.zip, open the extracted folder and follow the instructions below. GitHub Actions extracts the source on each run.

Graded work only, Labs 10–14. Open Lab_Assignment_4.docx for the task map, code excerpts and results. Evidence/Lab10 through Evidence/Lab14 contain the original screenshots and supporting results. The application source is at the root of this folder.

## Run locally
Use Node.js 22.14+ or 24 and npm. Open two terminals in the extracted project directory.

1. In terminal A run `npm ci`, then `npm run setup`, then `npm run api`. Leave it running on port 4000. Setup creates .env with a random signing secret.
2. In terminal B run `npm run build` while the API is running, then `npm start`. Open http://localhost:3000/login. For development, use `npm run dev` instead of the build/start pair.
3. Use ali@example.com or sara@example.com for a student, admin@example.com for the administrator. The local demo password is password123. Sign out before switching users. Sign in again after changing roles to refresh the token. The in-memory Express fixture resets when the API restarts. Use only sample data. Do not publicly expose these demo credentials.
4. For full and duplicate tests register CSC336, try MTH201 and retry CSC336 on the dashboard. Use the dashboard for optimistic changes and the detail page for the Server Action. Select Physics for an empty catalogue. Enter sara@example.com on Ali's profile to demonstrate the server error.

## Reproduce the checks
- After setup, run `npm test -- --ci --verbose` and `npm run test:api`. The latter generates the Postman collection and runs it against an isolated temporary API. The collection can also be imported into Postman. Run its folders in order against a fresh API.
- After building, stop both servers, run `npx playwright install chromium` once, then `npm run test:e2e`. Playwright starts fresh API and web servers.
- Use Chrome Lighthouse on the signed-in /profile page, with storage clearing off and Accessibility selected. Repeat after Toggle theme. HTML and JSON reports are included.
- For the failing assertion demonstration, temporarily change the expected badge text in tests/ui.test.jsx from 4 seats left to 5 seats left. Run npm test -- --ci, undo that edit, then rerun the tests. The included source contains the correct assertion.
- Browser checks used delayed and failed network responses for the loading and error views. Screenshots of command results show the saved local text logs in a browser.

## Hosted evidence
See Evidence/Lab13/Deployment.md for Vercel setup. Preview, production and rollback evidence require a hosted deployment. This project uses a self-contained Express fixture because no earlier CRS repository was supplied.

# GitHub Actions evidence

- [Run 1](https://github.com/Bilalaaskari2003/AWT-Lab-Assignment-4/actions/runs/50587473375) on lab14-ci-demo, aaee8bc. The runner changed the expected seat count from four to five. One test failed and 14 passed.
- [Run 2](https://github.com/Bilalaaskari2003/AWT-Lab-Assignment-4/actions/runs/50587560609) on main, 8e2afe1. All 15 Jest tests passed with the correct assertion. The API suite, type check and production build succeeded.

GitHub_Red.jpg and GitHub_Green.jpg show the hosted runs. The other red/green logs document local checks. The repository workflow extracts assignment-source.zip in its runner. The submission workflow works directly from the extracted project directory.
