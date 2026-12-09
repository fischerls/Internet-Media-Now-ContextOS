# Getting started with Internet Media Now ContextOS

Use this guide on a Mac to turn a fictional Realtor referral into a follow-up draft and a dated task. You need the starter folder and access to one AI assistant. Allow about ten minutes after your assistant is installed.

## 1. Get your working copy

Sign in to GitHub with the account Larry invited. Accept the invitation and open the [private starter repository](https://github.com/fischerls/Internet-Media-Now-ContextOS). If the link shows a 404, check which account is signed in or ask Larry for access. If Larry gave you a ZIP directly, start with that file.

On GitHub, choose **Code → Download ZIP**. In Finder, open Downloads and double-click the ZIP if it hasn’t already expanded. Move the extracted folder to a location you’ll remember. Open it and look for README.md, business.md, pipeline.md and delivery.md. Files ending in .md are plain text. Keep the whole folder together, including its hidden skill folders.

## 2. Open the folder with your assistant

Use the assistant you have access to. If you need to install one, follow the official [Claude Code quick start](https://code.claude.com/docs/en/quickstart) or [Codex CLI setup](https://developers.openai.com/codex/cli/). Sign in with your own account. For mortgage work, use fictional examples until you confirm which tools and data your company approves.

On your Mac, press **Command + Space**, type **Terminal** and press Return. Type **cd** followed by a space, drag the extracted folder from Finder into Terminal, then press Return. Type **claude** or **codex** and press Return. If you see “command not found,” finish the installation for the assistant you chose, open a new Terminal window and repeat this step.

**Check the folder.** In the assistant, type “Read business.md in this folder and tell me which fields are blank.” On a fresh copy, it should find fields for your business name, operator, audience, offer, goal and preferences.

## 3. Set up your business profile

**Paste into the assistant:** “Run imn-setup. Interview me to fill in business.md. Show me the profile before saving it.”

For a mortgage example, your audience could be homebuyers and referring Realtors. Your goal could be to keep every promised callback. For your preferences, try “Write short, friendly messages. Show me every draft before sending.” Review the proposed profile, ask for corrections, then tell the assistant to save it. Open business.md to check the result.

## 4. Try one referral from start to finish

**Create a practice record.** “Add a fictional opportunity to pipeline.md. Jordan, a Realtor, introduced Alex, a buyer. We had our first call. I promised Alex a callback yesterday about scheduling a consultation. I own the follow-up. Save yesterday’s actual date in the Due column.”

**Run the review.** “Run imn-pipeline. Which follow-up is overdue? Show me the date you used and draft a two-sentence message for my review.”

**Check the answer.** Open pipeline.md. Alex’s row should show the same date as the review. The draft should offer to schedule the consultation. If it mentions a loan approval or quotes a rate, ask it to remove that claim. When you actually complete a callback, tell the assistant what happened and ask it to save the agreed next action.

## 5. Track what you owe and return tomorrow

**Try a delivery review.** “Add a fictional commitment to delivery.md. I owe Alex an application link tomorrow. I need to verify the approved link before sending. Save it, then run imn-delivery and tell me what is due and what needs my approval.”

Tomorrow, reopen the same folder, start your assistant and ask “Run imn-pipeline and imn-delivery. What do I owe today?” Your saved files carry the work into the new session. Update them after calls and reviews. CRM updates, email delivery and scheduled reminders require their own connections and setup.

## If you prefer a chat project

Download the same folder. In a private chat project that supports instructions and file uploads, paste the contents of AGENTS.md into the project instructions. Upload business.md, pipeline.md and delivery.md. Ask for the profile interview, overdue review or delivery review in plain language. If the chat cannot edit the files directly, ask for the complete updated file, save it locally and replace the old upload before the next review. Keep your working records in your own approved workspace.
