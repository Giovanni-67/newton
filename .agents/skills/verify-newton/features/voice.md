# Voice unavailable

## Sub-features
Session gating from src/app/study/page.tsx.

## How to get to it (user POV)
Open Newton after session failure. Repeat with a valid synthetic session and retry Start voice.

## Driving it with Playwright
The anonymous and failed case expects disabled voice and zero token requests. The authenticated local voice fixture returns 503 twice for one shared session UUID.

## Gotchas
Development only. Mocked credentials do not prove live voice service.
