# FOCUSLY — Earn Your Screen Time

SEVA FIRST Innovation Challenge 2026 · School & Vocational · Team **The Problem Solvers**
Bal Bharati Public School

One Streamlit file that plans study work with AI, verifies homework, and turns verified
homework into earned entertainment minutes.

## Files

```
app.py            the whole app
requirements.txt  the packages it needs
README.md         this page
```

## Run it on your laptop

```
pip install -r requirements.txt
streamlit run app.py
```

It opens at http://localhost:8501.

Open the app and you land on one short form: **your name, your class, your school**.
Click **Start** and you are in. No account, no password, no email.

Coming back with the same three answers opens the same dashboard, so a student who closes
the tab does not lose their points.

## Put it online (public link, free)

1. Create a GitHub account and a new **public** repository called `focusly`.
2. Click **uploading an existing file** and drag in `app.py` and `requirements.txt`
   (the README too, if you want the repo to look complete).
3. Commit.
4. Go to https://share.streamlit.io, sign in with GitHub, click **New app**.
5. Pick your repository, branch `main`, main file path `app.py`, then **Deploy**.
6. Wait two minutes. You get a public URL like `https://focusly-xxxx.streamlit.app`.

Anyone — judges, teachers, your teammates — can open that link from a phone.

## Who the app thinks you are

There is no login. FOCUSLY stores one row per student — name, class, school — and matches on
those three answers, so the same student always gets the same dashboard.

That is right for a school prototype: nothing to remember, nothing to leak, and no email
addresses collected from children. It is **not** secure, and you should say so plainly:

* anyone who types your name, class and school sees your dashboard;
* there is no way to prove a student is who they say they are;
* a classmate could enter your details to see your points.

Before a pilot with real students, this needs proper accounts — a school email with
verification, or a teacher-issued login code — plus a privacy note for parents.

## Turn on the real AI (Sarvam AI)

The app works without a key: the study coach uses a built-in planner and the chat page
shows prepared tips. To switch on Sarvam AI:

1. Get a key from https://dashboard.sarvam.ai.
2. On Streamlit Cloud: your app → **Settings → Secrets**, paste:

```toml
SARVAM_API_KEY = "your-key-here"
```

3. Save. The app restarts and the sidebar shows "Sarvam AI connected".

Locally, either put the same line in `.streamlit/secrets.toml` or set the environment
variable `SARVAM_API_KEY`.

**Never put the key in `app.py` or in the GitHub repository.** A public repo means anyone
can read it.

## Using your school's syllabus

On the **Study coach** page there is an optional box: give it your school's website and press
**Fetch syllabus**. The app opens the page, follows links containing "syllabus", "curriculum"
or "academic", reads any PDFs it finds, and uses the chapters it extracts as the tasks in the
study plan instead of generic "one focused block" text.

Be realistic about this, because it usually fails:

* most school websites do not publish a machine-readable syllabus — they post a scanned PDF
  or nothing at all;
* a scanned PDF has no text to extract, so it comes back empty;
* Indian syllabi are set by the board (CBSE, ICSE, state), not by each school, so the school
  site is often the wrong place to look.

That is why the same box accepts **pasted syllabus text**, and that path always works. Copy
the chapter list from the board's PDF and paste it in.

**Without a Sarvam AI key**, topics are matched to blocks by a simple rule: lines that start
with "Chapter", "Unit", "Lesson" or "Topic" are taken in order and handed out one per block.
With a key, the model reads the syllabus properly and names the chapters itself.

## What is real and what is not — say this honestly to judges

| Feature | State |
|---|---|
| Sign up, log in, study plan, homework checking, rewards | Working, stored in a real database |
| Study planning with Sarvam AI | Working when a key is added; built-in planner otherwise |
| Homework photo | Uploaded and quality-checked (blur, brightness, resolution); handwriting is **not** read without a vision model |
| Screen time | Sample week loaded by a button on the Insights page, or numbers you type in. Real per-app data needs the Android build (`UsageStatsManager`) |
| App blocking | **Not implemented.** Blocking needs Android Accessibility/Device Admin permissions and Play Store approval |
| Database | SQLite. On Streamlit Cloud the file resets when the app reboots, so it is fine for a demo, not for a pilot |

## How homework is scored

Three signals: **coverage** (does the answer address the question), **effort** (is there
enough written work), and **arithmetic** (every sum is re-calculated, including stepped
ones like `1 + 2 + 1 = 4`).

**You earn screen time only at 50% or more.** Below that the work is still checked, scored
and saved, but it pays nothing — otherwise typing anything at all would unlock minutes. The
minutes for a passing submission are `10 + (score x 20) + streak bonus`. Scores in the uncertain 40–60% band are flagged for a teacher
who can override them. No `eval()` anywhere — sums are parsed with a regex and an
operator table, so a photo of code cannot run anything.

The AI assists; the teacher decides. That sentence is the safety story, and it is the
part judges remember.
