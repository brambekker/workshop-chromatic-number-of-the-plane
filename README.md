# Workshop website: GitHub Pages + LimeSurvey

The page (`index.html`) is a static site on GitHub Pages. Applications are collected in the University of Cologne's LimeSurvey (survey.uni-koeln.de). Applicants' CVs and letters never touch GitHub.

Files:

- `index.html`: the one-page site. It loads nothing from outside servers (no web fonts, CDNs or trackers).
- `logos/`: put the official DFG and SPP 2458 logo files here (names and DFG logo rules in `logos/README.txt`).

## 1. Set up the application form in LimeSurvey

Log in at https://survey.uni-koeln.de with your university account and create a new survey. Create these questions:

| # | Question | LimeSurvey question type | Settings |
|---|---|---|---|
| 1 | First name | Short free text | Mandatory |
| 2 | Last name | Short free text | Mandatory |
| 3 | Email | Short free text | Mandatory; validation: email |
| 4 | Institution | Short free text | Mandatory |
| 5 | Career stage | List (radio) | Master's student / PhD student / Postdoc / Faculty or senior researcher / Other; mandatory |
| 6 | PhD advisor or mentor | Short free text | Optional |
| 7 | Gender | List (dropdown) | Woman / Man / Non-binary / Self-described / Prefer not to say; optional; help text: "Used only to aim for gender balance in the selection." |
| 8 | CV | File upload | Mandatory; allowed file types: `pdf`; max. 1 file; max. size 5120 KB |
| 9 | Motivation letter | Long free text | Mandatory; min. 150 and max. 250 words (word limits are under the question's input settings) |

Survey settings:

- **Data policy:** turn on "Show privacy policy" and require the checkbox. Text: "I have read the privacy notice at [link to your page]#privacy and agree that my data is processed for the selection of participants as described there."
- **Anonymized responses:** off (you need to know who applied).
- **Save IP address / referrer URL / timings:** off. You don't need them.
- **Expiry date:** January 10, 2027, 23:59.
- **End message:** "Thank you for your application. We will let you know our decision by January 18, 2027."
- Activate the survey, copy its link, and put it into `index.html` in place of `https://survey.uni-koeln.de/index.php/SURVEY-ID` (search for `SURVEY-ID`).

Send a test application, then delete the test response.

## 2. Publish the page on GitHub Pages

1. Create a repository (public, as GitHub Pages on a free account requires that), e.g. `math20-workshop`.
2. Upload `index.html` and the `logos/` folder with the two logo files.
3. In the repository's **Settings → Pages**, choose "Deploy from a branch", branch `main`, folder `/ (root)`. The site appears at `https://<account>.github.io/math20-workshop/`.
4. Never put applications, CVs, exported responses or the participant list in this repository. Everything in a git repository stays in its history.

Before going live:

- Replace everything shown in red brackets (lead contributors, contact email, your institute's address in the site notice and privacy notice).
- Add the two logo files. The DFG asks that third-party websites agree the use of its logo with its press office (presse@dfg.de) before publishing.
- Tell the university's data protection officers (dsb@verw.uni-koeln.de) that the page is hosted on GitHub and applications go through LimeSurvey, and ask them to check the privacy notice. Because the page is hosted outside the university, it carries its own site notice and privacy notice rather than relying on the university's general ones.

## 3. Data-protection duties (University of Cologne)

1. **Inform applicants:** the privacy notice on the page.
2. **Add an entry to the processing register** (*Verzeichnis von Verarbeitungstätigkeiten*, Art. 30 GDPR) for "selection of workshop participants".
3. **Report data breaches**, e.g. if responses become accessible to others.

## 4. Keeping the records

1. **During the call:** responses stay in LimeSurvey. Only the two organizers should have permission on the survey.
2. **After the deadline:** export the responses (Responses → Export, e.g. as Excel/CSV) and the uploaded CVs (Responses → "Download files" as a zip) to a university network drive or institute folder that only the organizers can open. Not to GitHub, email attachments, Dropbox or Google Drive, and not to sciebo (the university allows personal data there only with consent, and files are not encrypted on its servers).
3. **Then delete the responses in LimeSurvey**, or the whole survey once you no longer need it.
4. **Delete on schedule:** all CVs and motivation letters by July 18, 2027 (six months after the selection, as the privacy notice says). For participants, keep only name, affiliation and dates of attendance, as long as accounting and funding rules require. Put the date in your calendar now.
5. **Requests from applicants:** if someone asks for their data or wants it deleted, find their response by name or email in the export.
