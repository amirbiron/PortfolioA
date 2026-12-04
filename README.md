# פורטפוליו אמיר בירון — אנימציות — entire project

## פרסום האתר

האתר מתפרסם אוטומטית ב-GitHub Pages בכל דחיפה ל-`main`, דרך הקובץ `.github/workflows/pages.yml`. אפשר להריץ אותו גם ידנית מלשונית Actions.

- **העמוד הראשי** הוא `Main.dc.html`, והוא טוען לבד את כל שאר קבצי ה-`.dc.html` מאותה תיקייה. אין צורך לחבר ביניהם ידנית.
- **`index.html` לא נשמר בריפו.** הפרסום יוצר אותו מ-`Main.dc.html` בכל ריצה, כדי שלא יהיה עותק שני שמתיישן. אם יתווסף לריפו `index.html`, הפרסום ייעצר עם הודעה.
- **למה לא "Deploy from a branch":** בשיטה הזו GitHub מעביר את הקבצים דרך Jekyll, שמשמיט כל תיקייה שמתחילה בקו תחתון, ובפרט את `_runtime`. בלעדיה העמוד עולה בלי אף רכיב.
- **הפעלה חד-פעמית:** Settings ← Pages ← Source ← **GitHub Actions**.

This project’s pages, files, and uploads as this browser tab had them at export.
Anything left out is listed below.

## Contents

- `Main.dc.html` — העמוד הראשי, שמרכיב את כל השאר
- `ChatDemo.dc.html` — שיחת בוט לדוגמה בראש הדף
- `Projects.dc.html` — כרטיסי הפרויקטים, הסינון והחלון של פרויקט
- `ServiceCards.dc.html` — כרטיסי השירות ב"מה אני בונה"
- `ProcessTimeline.dc.html` — ציר תהליך העבודה
- `ContactChat.dc.html` — טופס יצירת הקשר בסגנון צ'אט. שולח ל-`https://amirbiron.com/api/contact`, שמעביר את הפנייה לטלגרם
- `ScrambleHeading.dc.html`, `CtaButton.dc.html`, `EyeSwitch.dc.html`, `Odometer.dc.html` — רכיבים קטנים שהעמוד משתמש בהם
- `canvas.json` — the canvas: its pages, where each artboard sits, its notes and shapes
- `assets/` — files uploaded to the design (images, fonts, media). `assets/projects/` holds a screenshot per project
- `_runtime/` — what runs the pages in a browser; not part of the design

## Uploaded files

Images, fonts and media uploaded to the design are written once each under
`assets/`, and the exported files refer to them there. A
reference a script puts together while the page runs (for example
`"/_blob/" + id`) is not rewritten and does not load from this folder.

A page in a subfolder may not show an upload that reaches it through a script, a data
file or an imported component, because those files link to `assets/` from a different folder.

## Viewing

To view a page, start a local web server in this folder (for example `python3 -I -m http.server`), then open an artboard’s `.dc.html` file through it. Opening the file directly may not work, because some browsers block its scripts.

## Left out of this export

The export never includes hidden files (files whose names start with a dot) or
files the editor keeps for its own use.
