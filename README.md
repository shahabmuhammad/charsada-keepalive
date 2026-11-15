# charsada-keepalive

Pings `https://charsada-chappal.onrender.com/api/health` every 10 minutes so the
Render free backend doesn't go to sleep.

Setup:
1. Create a new **public** GitHub repo (e.g. `charsada-keepalive`) and push this folder.
2. Open the repo's **Actions** tab and enable workflows if asked.
3. Run "Keep backend awake" once with **Run workflow** to check it succeeds.

Notes:
- GitHub can delay scheduled runs by 10–20 minutes when busy. For exact timing,
  also add a free job at https://cron-job.org calling the same URL every 10 minutes.
- The backend must be deployed with the `/api/health` route first.
