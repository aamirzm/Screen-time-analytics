Screen Time Analytics: web app files

What's in this folder
- index.html: the whole app
- eng-traineddata-gz-base64.txt: the English text-reading data used for screenshots. Keep it in the same folder as index.html.

Putting it online with GitHub Pages (works from an iPhone in Safari)
1. Sign in at github.com and create a new public repository, e.g. "screen-time".
2. Tap "uploading an existing file" (or Add file > Upload files) and upload BOTH files. Tap Commit changes.
3. Open Settings > Pages. Under "Branch" choose "main" and "/ (root)", then Save.
4. After a minute or two, your app is at https://YOUR-USERNAME.github.io/screen-time/
5. In Safari, tap Share > Add to Home Screen so it opens like an app.

Notes
- Your records stay in the browser on your phone. GitHub only serves the app's files and never sees your data.
- A copy at a new address starts empty. To move records across, go to Backup and download a backup in the old copy, then use Restore in the new one.
- Download a backup regularly. If Safari's website data is cleared, records that aren't in a backup are lost.
- The text reader loads from cdn.jsdelivr.net the first time you add a screenshot, so you need an internet connection for that step.
