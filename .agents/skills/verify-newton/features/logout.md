# Sign out and retry

## Sub-features
Account state on /study in src/app/study/page.tsx.

## How to get to it (user POV)
After starting, open Settings and sign out twice.

## Driving it with Playwright
The signed-in workspace fixture returns 502 first. Work stays available until retry succeeds, then the sign-in link returns and the fixture email disappears.

## Gotchas
Verify mobile panel state too. A failed request must preserve work.
