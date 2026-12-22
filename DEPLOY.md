# Deploying to Vercel

The online version is the same app as the one on your Mac — Queue with tick boxes, Email,
Cover letter, Resume, Sent log, Setup — and every email goes out with your **resume and
cover letter attached as PDFs**. It runs as one Python function (`api/app.py`) plus the
page in `public/`. There is **no database**: your data lives in your own browser. Nothing else.

---

## 1. Get the code to GitHub

The repo already points at `https://github.com/ousaf66/job_applier.git`.

```bash
cd ~/personal_projects/job_apply_bot
git add -A
git commit -m "Online version: covers, resumes, per-row picks, select-to-send"
git push -u origin main
```

`jobs.csv` and resumes are git-ignored, and the seed queue (`api/assets/jobs.seed.csv`) is empty,
so the repo holds no addresses from your queue.
`config.json` (your Gmail app password) is excluded by `.gitignore` and `.vercelignore`
and never leaves this Mac.

## 2. Import it into Vercel

vercel.com → **Add New → Project → Import** `job_applier`. Take every default and deploy.
That's all: every push to `main` redeploys. No database, no environment variables.

## 3. Where your data lives

The page keeps everything — queue, emails, cover letters, resumes, settings (including the Gmail
app password) and the sent log — in **this browser's storage** for the site. It posts that data
with each request; the function works on it and sends the changes back, and nothing is stored on
the server. So:

- Use the **same browser** to come back to your queue. Another browser or device starts empty.
- **Clearing this site's browser data erases it** (queue, resume, password). Your emails and cover
  letter come back by themselves from `api/assets/`; the resume and app password you re-enter.
- Anyone else who opens the address gets their own empty app and can't see your data. **But** if
  `GMAIL_ADDRESS` / `GMAIL_APP_PASSWORD` are set in Vercel (Settings → Environment Variables), every
  visitor's app uses them, so anyone with the address can send from that Gmail. To close that, delete
  both there, redeploy, and type the app password on the Setup tab instead (it then stays in your
  browser only).
- Earlier versions used a Redis database (Upstash / Redis Cloud). The free Redis Cloud one was
  deleted for inactivity in December 2026, which is why the app stopped using a database. Any
  `REDIS_URL` / `KV_*` settings left in Vercel are ignored and can be deleted.

## 4. First run — in this order

1. **Setup** — type your name, **Gmail address and Google app password**, phone, LinkedIn,
   GitHub. Save. (The password box stays blank after saving; leave it blank later to keep it.)
2. **Resume** — **+ Add resume**, pick your PDF (up to 700 KB), Save. It becomes the Default.
3. **Cover letter** — open **Standard cover letter**, check the preview, press **Make
   default** so it's attached to every email. (Skip this to send without one.)
4. **Email** — your three emails are already there: two for rows *with* a company name, one
   for rows *without*. Edit them if you like.
5. **Queue** — starts empty: **+ Add company** for each application. **Send yourself a test first:** add a row with
   your own Gmail address, tick only that row, press **Send 1 selected**, and check the
   email arrives with both PDFs and that they open.
6. Then tick the real rows and send.

## How sending works here

- **Keep the tab open while sending.** A serverless function can't sleep 45 seconds between
  emails, so the page sends one email per request and does the waiting itself. Close the
  tab and it stops where it is; sent rows stay marked **sent**, the rest stay ticked-able.
  **Stop after this email** is there if you change your mind.
- A failed send leaves the row unsent, records the reason in the Sent log, and stops the
  batch so you can read it.
- The same address + company is never mailed twice.

## Your data

Everything you change online lives in your browser (see step 3), **not** in the repo. The files in
`api/assets/` (`jobs.seed.csv`, `templates/`, `covers/`) are only the starting data, copied in the
first time a browser opens the app. Changing them later does nothing to a browser that already has
data. The local app and the online app have **separate** data; they don't sync.

## Changing the code later

`public/index.html` is a copy of `web/index.html`, and `api/_cover_pdf.py` a copy of
`cover_pdf.py`. After editing either original:

```bash
cp web/index.html public/index.html
cp cover_pdf.py api/_cover_pdf.py
python3 test_parity.py        # must end with ALL IDENTICAL
```

`test_parity.py` also proves the online emails render exactly like the local ones.

## If sending fails with a connection error

Gmail SMTP on port 465 normally works from Vercel, but this is the one thing that can't be
checked without deploying. If every send times out, the platform is blocking outbound SMTP.
The code has a fallback that sends over HTTPS instead (with both attachments) — add two
environment variables and redeploy:

| Name | Value |
|---|---|
| `RESEND_API_KEY` | an API key from resend.com |
| `RESEND_FROM` | `you@yourdomain.com` |

Resend won't send *as* a gmail.com address — you need a domain you own and have verified
with them. Applications then arrive from that domain, with your Gmail as the reply-to.

## Limits worth knowing

- Resume PDFs are capped at 700 KB each, because every request carries your data and Vercel
  caps a request at 4.5 MB. Yours is about 150 KB. Keep to three or four resumes at most.
- Hobby-plan functions run up to 60 seconds; one email takes a few seconds.
- Gmail allows roughly 500 messages a day; 25–30, spaced out, is the safe pace. The page
  sends at most 25 per press.
- Browsers give a site about 5 MB of storage, which holds a few resumes plus a long queue.
