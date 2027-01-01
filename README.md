# Yantraa Smart Print: updates

Designed by Burri Raji Reddy.

This repository holds only the finished app for updates. There is no source code here.

- `latest.json` says which version is newest. It is signed with the Yantraa update key,
  so the app accepts only updates published by Yantraa.
- `versions/<version>/` holds that version's app, cut into pieces of 45 MB or less
  (GitHub doesn't take single files over 100 MB). The app downloads the pieces,
  joins them and checks the result before installing it.

Yantraa Smart Print 4.2.1 and later check this place when they open and every 6 hours.
