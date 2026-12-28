PHS Calendar Whiteboard
=======================

Open index.html to display the school calendar, weather and news reader.
Use Back to return to the feed list on narrow screens.

Data and maintenance
--------------------
- PHS Calendar.ics is the default calendar. Check .github/workflows/update-calendar.yml before editing the generated calendar.
- rss-feeds.json controls news sources. standards-watch.json lists NZQA standards to follow.
- updates.json supplies official updates. Check update_official_updates.py and .github/workflows/update-official-updates.yml if the feed stops refreshing.
- README_FIRST.txt describes the reader layout. REPOSITORY_LAYOUT.txt covers the file structure.

After changing a feed, reload the page, open a story and check both narrow and wide layouts. Verify the event date against the source calendar.

Open index.html through a local web server or a hosted site for live calendar and live weather updates.

Recommended local setup
1. Open a terminal/command prompt in this folder.
2. Run:
   python3 -m http.server 8080 --bind 127.0.0.1
3. Open:
   http://localhost:8080

On Windows, if python3 is not recognised, try:
   py -m http.server 8080 --bind 127.0.0.1

Earlier release notes (v4):
- Service worker install is more fault-tolerant, so one missing icon will not break the whole offline install.
- Service worker registration errors now show as a visible notice instead of being silently hidden.
- Calendar and weather requests now use a timeout so weak Wi-Fi does not leave refreshes hanging.
- Notices and errors use ARIA live regions for better accessibility.
- The header now shows a simple last-updated status for calendar and weather.
- Settings saving is wrapped in a safe try/catch to avoid crashing if browser storage is full.
- The parser explicitly recognises Pacific/Auckland calendar times from the PHS feed and keeps them as school wall-clock times.

Existing v3 improvements kept:
- Teacher-friendly wording: online calendar, imported calendar file, saved backup, linked calendar file.
- Weather chips show plain labels such as Fine, Rain likely, Showers possible, Windy, or Cold.
- Weather chips hide automatically when a date is outside the available forecast range.
- School timetable uses simple editable rows instead of visible JSON.
- Advanced troubleshooting keeps backup timetable data hidden under More calendar options.

If opening by double-clicking index.html, browser security may block the online calendar. In that case, use Settings > School calendar > Import selected file and choose PHS Calendar.ics.

Future larger improvements to consider:
- Split index.html into separate CSS and JS files.
- Move large saved calendar backups from localStorage to IndexedDB.
- Add full RECURRENCE-ID support with a dedicated iCalendar parser such as ical.js.

PWA install fix (v5)
- The Install button is now visible immediately instead of waiting for beforeinstallprompt.
- If the browser cannot show a programmatic prompt yet, the app explains the correct install route.
- iPhone/iPad users get Safari > Share > Add to Home Screen guidance.
- Direct file:// opening now clearly explains that PWA install requires HTTPS or localhost.
- Service-worker registration now requests fresh updates and the cache version has been bumped.
- The web app manifest has explicit language, app id, install display mode, icon metadata, and prefer_related_applications=false.
- Apple mobile web app metadata and touch icon are included.

Important: for a real installed PWA that continues to launch normally, publish this folder on an HTTPS site (for example GitHub Pages). localhost is suitable for testing, but a locally installed app still needs that localhost server running.

- index_enhanced.html syntax repairs: removed a stray escape helper fragment and repaired ICS escaping/line-ending code so the alternate page parses correctly.
