# Ascend Nexus Circle (ANC) - community.pentaminds.in
Public site for the Penta Minds Research Council's student community. Flask + MySQL, static pages in `static/`.
Run: `pip install -r requirements.txt`, copy `.env.example` to `.env`, `python init_db.py`, `python app.py` (http://localhost:5000). Production: `gunicorn -w 3 app:app`.
Existing database: run `database/migrations/001_anc_update.sql` once.
- Pages: static/*.html. Chapter pages: /anc-<slug> (served by chapter.html from the chapters table).
- Forms: only the launch "notify me" form is live (POST /api/notify, table notify_signups). Applications stay closed until launch.
- Content settings (links, emails, policy URL, hiring form): the `C` object at the top of static/js/main.js. Instagram handle for the banner: static/js/banner.js.
- To remove the launch banner: delete its two lines (css/banner.css, js/banner.js) from each page.
- Not in this release: member portal, President console, admin panel. The unused `users` table can be dropped.
See docs/DEPLOYMENT.md and docs/CONTENT-GUIDE.md.
