MONEY TRACKER - Mobile app (PWA) install kaise karein
=====================================================

Sabse aasaan (GitHub Pages - free, permanent, mobile pe bhi ho jaata hai):
1. github.com pe account banao / login karo.
2. New repository -> naam: money -> Public -> Create repository.
3. "uploading an existing file" pe tap -> is folder ki saari files upload karo:
   index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png
   -> Commit changes.
4. Settings -> Pages -> Branch: main, folder: / (root) -> Save.
5. 1-2 minute baad link milega: https://<username>.github.io/money/
6. Wo link Chrome me kholo -> menu (3 dot) -> "Add to Home screen" / "Install app".
   -> Ab home screen pe app icon aa jaayega. Tap karke app ki tarah khulega,
      offline chalega, aur data save rahega.

Alternative (computer ho to 30 sec):
- app.netlify.com/drop kholo -> ye "money-tracker" folder drag-drop karo -> link milega
  -> Chrome me kholo -> Add to Home screen.

Note: pehli baar link kholte waqt internet chahiye. Uske baad offline bhi chalega.
Data phone me hi save hota hai. Time-time pe app me "Backup (JSON)" le lena.
