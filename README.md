# Matloob · مطلوب — an internship hunter in n8n

**Live site:** https://omnyaatef22.github.io/OMNA-Matloob/

Every 12 hours n8n reads free job feeds (Remotive, We Work Remotely, Jobicy, Arbeitnow, RemoteOK) and keeps internship and junior posts. It reads each student's CV from Google Drive, Gemini scores every new post 0–100 with reasons and missing skills, and for posts scoring 80+ Gemini drafts a tailored cover letter. The student gets an email with a private review link where they can **edit, approve or skip** each letter. Nothing is final until they approve.

An n8n project by **OMNA Automation Studio**. No chat bot, no Meta. Free tools only.

## The two workflows

| File | What it does |
|---|---|
| `matloob-1-hunt-score-draft.json` | Schedule → Sheets → HTTP per source → Clean Jobs → Drive CV → Extract PDF → Gemini scores → Pipeline → Gemini letters → Gmail with review links. Error handler emails the teacher. |
| `matloob-2-review-approve.json` | Webhook GET shows the review page; webhook POST saves approve / skip and the edited letter, then emails the approved letter with an Apply button. |

## Set it up

1. Make a Google Sheet with 5 tabs:
   - **Settings** (`key`, `value`): `threshold` (80), `search_terms`, `days_back` (14), `max_jobs_per_student` (8), `review_url` (your n8n `/webhook/matloob-review` address), `teacher_email`
   - **Students**: `student_id`, `name`, `email`, `cv_file_id`, `focus`, `active`
   - **Sources**: `name`, `url`, `active`
   - **Pipeline**: `row_id`, `student_id`, `job_id`, `title`, `company`, `location`, `url`, `source`, `posted`, `score`, `reasons`, `missing`, `status`, `letter`, `token`, `found_at`, `decided_at`
   - **Errors**: `time`, `workflow`, `node`, `message`, `execution_url`
2. Upload a text PDF CV to Google Drive (try `sample-cv.pdf`) and put its file ID in Students.
3. Import both workflows, connect Google Drive, Sheets, Gmail and a Gemini API key, and replace `PASTE_YOUR_GOOGLE_SHEET_ID`.
4. Publish workflow 2 (the review page needs a public https address, e.g. ngrok), test workflow 1, then publish it.

The workflow files have no credentials or IDs; you connect your own.
