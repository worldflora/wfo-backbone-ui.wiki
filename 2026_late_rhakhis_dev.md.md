# Notes on Late 2026 Rhakhis development round

These are some notes on what has been fixed or changed in this round of development.

## Updated core libraries

The front end uses three main technologies: __Bootstrap__ CSS for appearance, __React__ as a Javascript framework and __Apollo__ as a GraphQL client library. With this release we have updated React by two versions to 19+ and Apollo by one version to 4+. Bootstrap is already on 5+. This involved quite a lot work right across the code base as major version upgrades usually introduce breaking changes and new deprecation warnings. It is very worthwhile work however. Keeping the code base in line with the latest stable versions of the frameworks keeps it secure and avoids us going over a cliff edge when security or compatibility issues arise in old, unmaintained libraries.

## 