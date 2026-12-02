# Samachar

Daily news and a daily journal by Dr Hiroj Siddharth Bagde.

- `index.html`: the website (a record-shelf design). Upload it to your web host once.
- `edition.json`: today's edition. Replaced every morning (about 6 AM IST) by an automatic task.
- `editions/`: the archive, one file per day, plus `editions/index.json`.
- `posts.json`: the journal, including the automatic Daily Note.

The page loads the newest data from this repository
(`https://raw.githubusercontent.com/hirojbagde8/samachar/main/`) and falls back to the copies
next to it if GitHub can't be reached.
