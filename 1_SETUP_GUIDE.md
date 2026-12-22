# Universal Job Search and Application Agent — Setup Guide

Use this kit with any AI assistant that can read the files. Features vary by platform, so the agent must report its actual capabilities and use a manual fallback when a tool is unavailable.

## What this kit can and cannot promise

This kit can guide intake, job and freelance research, resume tailoring, application preparation, and status tracking. It can submit an application only when the specific site, tool, and connection allow it and the user has authorized the action. No kit can guarantee that every website permits automation, that an application is delivered or reviewed, or that a person gets hired.

## Run it in this order

1. Start a new chat or project in the AI tool you want to use.
2. Upload this guide, `2_PROMPTS.md`, `3_KNOWLEDGE_BASE.md`, and your current resume. Add a portfolio only if useful.
3. Tell the assistant: **“Run Prompt 1, Recruitment Intake, from 2_PROMPTS.md.”**
4. Answer the intake questions. Ask the assistant to mark uncertain profile details for your confirmation, then approve your target titles and search rules.
5. Review the completed knowledge base. Save the confirmed copy in your own project or files. Keep a local backup and use the same copy when moving to another AI platform.
6. Choose manual, assisted, or authorized auto-apply mode. Then run Prompt 2 to build your resume and target list, Prompt 3 to research opportunities, and Prompt 4 to prepare or submit applications.

## Access and accounts

| Access or account | When it helps | How to provide access |
|---|---|---|
| AI assistant | Required for all steps | Use a tool that can read your uploaded files. Web search and file writing are helpful but not required. |
| Resume | Required for matching and tailoring | Upload a current PDF or Word file. The AI should not infer missing facts. |
| Job boards and employer career sites | Needed to view full listings or apply | You may browse without signing in on some sites. If sign-in is needed, sign in yourself in the official site or approved connection. |
| Freelance marketplaces | Needed only if you want freelance leads or applications | Add only the marketplaces you intend to use. Check each site's rules before permitting any automation. |
| Email | Optional for email applications and replies | Connect through the AI tool’s official integration if you want drafts or sending. Never paste a password or one-time code into chat. |
| Spreadsheet or cloud drive | Optional for persistent tracking | Connect only if you want the AI to write there. Otherwise ask it for a downloadable spreadsheet or CSV and keep your own copy. |

Do not share passwords, one-time codes, session cookies, access tokens, identity numbers, or bank details with the AI. Do not install a browser extension or give account access to a third party unless you have checked and trust its permissions. Use official OAuth/API connections or an authorized agent workflow where available. Log in yourself; do not ask the AI to defeat a login check.

## Application modes

- **Manual:** The AI researches roles and prepares materials. You open the application link and submit everything yourself.
- **Assisted:** The AI prepares answers or fills permitted fields. You review and click submit.
- **Authorized auto-apply:** Use only a site’s own apply feature, an official integration, or a workflow explicitly authorized by that site. Define the permitted sites, role types, minimum score, daily limit, and data the AI may send. Review a batch preview first. The AI must stop for unknown answers, legal declarations, sensitive demographic questions, or agreements.

Rules differ and change. Check the current policies for each site before enabling automation. For example, [LinkedIn’s automation guidance](https://www.linkedin.com/help/linkedin/answer/a1341543) directs users to official APIs, approved partner workflows, and authorized paths. [Indeed’s terms](https://www.indeed.com/legal?hl=en_US) prohibit automation of Indeed Apply outside official vendors and tooling. Do not generalize one platform’s permission to another.

## Safe operating defaults

- Default to **manual** mode until the user selects another mode and defines its limits.
- Do not bypass CAPTCHA, verification, rate limits, paywalls, or site controls.
- Do not scrape or bulk-copy personal data or listings when the source prohibits it.
- Do not send a resume, email, message, application, or form without the user’s authorized mode and scope.
- The user remains responsible for the truth and accuracy of every application.
- Mark a role **Applied** only after a reliable submission confirmation is visible. Otherwise use **Prepared**, **Submission attempted—unconfirmed**, or **Needs user action**.
- Do not promise application delivery, response, interview, earnings, or employment.

## Files in this kit

- `1_SETUP_GUIDE.md` — setup and access instructions.
- `2_PROMPTS.md` — reusable prompts for intake, resume work, search, application preparation, and ongoing runs.
- `3_KNOWLEDGE_BASE.md` — blank profile and preferences template to fill once and maintain.

