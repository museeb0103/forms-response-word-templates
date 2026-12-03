# Word templates for form responses

Free Word (`.docx`) templates that turn each response in a **Microsoft Forms** Excel export into its own document:
one job application record per candidate, one incident report per incident, one results sheet per student.

They use plain `{field}` tags, so any mail-merge tool that understands curly-brace tags can fill them. They are made
for [ResponseBinder](https://tools.museeb.tech/responses-pdf), a browser tool that reads the Forms export and makes
one document per response without uploading anything. Plain per-response PDFs are free up to 25 per run; filling a
Word template is a Pro feature ($9/month), and you can test one response with it for free. The templates themselves
are free either way.

| Template | For | Fields |
|---|---|---|
| [`templates/job-application.docx`](templates/job-application.docx) | Job or volunteer applications | `{name}`, `{email}`, `{id}`, `{completion}`, then one per question: `{Position applied for}`, `{Phone number}`, `{Earliest start date}`, `{Right to work}`, `{Relevant experience}`, `{Why this role}`, `{Skills}`, `{Referees}`, `{CV}` |
| [`templates/incident-report.docx`](templates/incident-report.docx) | Incident, accident and near-miss reports | `{name}`, `{email}`, `{id}`, `{completion}`, `{Date of incident}`, `{Location}`, `{Type of incident}`, `{What happened}`, `{People involved}`, `{Was anyone injured}`, `{Injury details}`, `{Immediate action taken}`, `{Photos}` |
| [`templates/student-quiz-result.docx`](templates/student-quiz-result.docx) | Forms quizzes, one sheet per student | `{name}`, `{email}`, `{completion}`, `{total_points}`, `{quiz_feedback}`, and per question `{q1}`, `{q1_points}`, `{q1_feedback}` … `{q5_…}` |

Each one has a page with a preview and notes: [job application](https://tools.museeb.tech/responses-pdf/templates/job-application),
[incident report](https://tools.museeb.tech/responses-pdf/templates/incident-report),
[student quiz result](https://tools.museeb.tech/responses-pdf/templates/student-quiz-result).

## The tag convention

A tag is a field name in curly braces. Case, extra spaces and accents don't matter (`{ Name }` = `{name}`).

| Tag | Holds |
|---|---|
| `{name}` | The respondent's name; if the form doesn't collect names, the part of the email before `@`, else `Response <ID>` |
| `{email}`, `{id}`, `{start}`, `{completion}` | The Forms metadata columns: email, response ID, start time, completion time (submitted) |
| `{last_modified}` | "Last modified time", when the form lets people edit responses |
| `{q1}` … `{qN}` | Question 1 … N, in column order (metadata columns don't count) |
| `{Exact question text}` | The same question by its column header, for example `{Location}` |
| `{total_points}` | Quiz total points (or the sum of the per-question points when the export has no total) |
| `{quiz_feedback}`, `{grade_posted}` | Quiz feedback and grade posted time |
| `{q3_points}`, `{q3_feedback}` | Points and feedback for question 3 of a quiz |

Multiple-choice answers with several options become one line each, with a bullet. File-upload answers become the
file name and its link (the export contains links, not files). Blank answers stay blank.

If your question is worded differently from a template's tag, change the tag to your exact question text or to its
number (`{q4}`). Unknown tags are reported before merging and left empty.

## What a Microsoft Forms export looks like

From Microsoft's help pages (checked 2026-11-29):

- "Each question is a column and each response is a row." The first five columns are the respondent **ID**, **start
  time**, **completion time**, **name** and **email**. Names and emails are empty or `anonymous` for forms that
  don't record them. ([Check and share your form results](https://support.microsoft.com/en-us/office/check-and-share-your-form-results-02859424-341d-406f-b32a-9a0fbaf357af))
- Quizzes add **total points**, **quiz feedback** and **grade posted time**, then for each question its **points** and
  **feedback** columns. ([Check and share your quiz results](https://support.microsoft.com/en-us/office/check-and-share-your-quiz-results-c4a9b45c-d62f-4eb7-b5db-ad81892c7c07))
- Community reports (not Microsoft documentation): the Total points column can be blank or missing
  ([Q&A](https://learn.microsoft.com/en-us/answers/questions/5026834/forms-column-missing)); question headers sometimes
  show a number instead of the question text
  ([Q&A](https://learn.microsoft.com/en-us/answers/questions/3e90bea4-0bc9-4149-9940-aff6547640e9/issue-with-microsoft-forms-when-exporting-to-excel?forum=msoffice-all));
  a "Last modified time" column appears when respondents can edit their answers.
- **Not documented anywhere we could find:** the exact header labels of the per-question quiz columns (commonly seen as
  `Points - <question>` and `Feedback - <question>`) and the labels in other languages. ResponseBinder therefore
  matches those columns by the question text they repeat, not by the word "Points".

Other value formats seen in exports: multi-select answers as `Option A;Option B;` (semicolon-separated, trailing
`;`), dates as Excel dates, file uploads as one or more `https://` links to OneDrive or SharePoint.

## Using the templates

1. In Microsoft Forms open the form's **Responses** tab → **Open results in Excel**, then in Excel for the web
   **File → Save As → Download a copy** (or **Download a copy** where Forms offers it).
2. Download a template from this repo and restyle it in Word (letterhead, logo, fonts). Keep the purple `{fields}`
   where the answers go.
3. Open [tools.museeb.tech/responses-pdf/responses-to-word-template](https://tools.museeb.tech/responses-pdf/responses-to-word-template),
   drop the export, then drop the template in the Word template box. It checks every tag first, then fills one copy
   per response (test one response free; all of them with Pro). Everything runs in the browser.

The output is Word files. To get PDFs, open them in Word and use **File → Save as → PDF**.

## Licence

The templates and this README are MIT licensed (see [LICENSE](LICENSE)): use them, change them, ship them.

Microsoft and Microsoft Forms are trademarks of the Microsoft group of companies. These templates and ResponseBinder
are independent and not affiliated with or endorsed by Microsoft.
