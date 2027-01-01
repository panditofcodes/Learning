# Engineering Interview Roadmap

## Files
- `index.html`: responsive interview preparation tracker.
- `topics.json`: editable roadmap data (topic names and sections).

## Update topics
Edit `topics.json`. Keep this structure:
```json
{
  "version": 1,
  "topics": [
    {"topic": "Python fundamentals and syntax", "section": "1. Python Programming & Core Concepts"}
  ]
}
```
The page loads this file at runtime. No JavaScript changes are needed when adding, removing, or renaming topics.

## Publish
Commit both `index.html` and `topics.json` to the repository root. In GitHub Pages, use `main` and `/(root)`.

## Progress
Status changes are stored in browser localStorage. Use Export progress / Import progress to back up or move progress between browsers.
