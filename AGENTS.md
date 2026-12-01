# AIM+ Premium wireframes

Maintain the clickable subscribe, trial, and account-creation prototype in `index.html` using HTML, inline CSS, and vanilla JavaScript.

Run commands from the repository root.

- Install and build steps are unnecessary. Vercel serves the checked-in static files directly.
- Preview on macOS with `open index.html`.
- Check the Vercel configuration with `python3 -m json.tool vercel.json > /dev/null`.
- Check inline JavaScript syntax with `sed -n '/^<script>$/,/^<\/script>$/p' index.html | sed '1d;$d' | node --check`.
- After UI changes, click through the affected flow in both desktop and mobile preview modes.
- Keep UI edits scoped and reproducible from a clean checkout. Never commit secrets. Confirm before pushing to main.

For AIM+ campaign copy, placement specs, or current status, read ../../aim-ops/01-Projects/aim-plus/STATE.md on demand—do not duplicate ops docs here.
