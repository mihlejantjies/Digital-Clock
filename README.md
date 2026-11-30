# MJ | Digital Clock

A simple digital clock showing the current time and date, built with HTML, CSS and JavaScript.

## Features

- Live time that updates every second
- Full date, including the day of the week
- Dark theme with a gradient clock card, rounded corners and a soft shadow
- Centred layout

## Getting Started

No installation is needed.

1. Download the project files.
2. Keep `index.html`, `style.css` and `script.js` in the same folder.
3. Open `index.html` in a web browser.

## Project Structure

| File | Purpose |
|------|---------|
| `index.html` | Page structure and the time and date elements |
| `style.css` | Layout, colours and text styling |
| `script.js` | Gets the current date and time and updates the page |

## How It Works

The `updateClock()` function:

1. Creates a `Date` object for the current moment.
2. Formats the time with `toLocaleTimeString()`.
3. Formats the date with `toLocaleDateString()`.
4. Writes both values to the `time` and `date` elements.

It runs once when the script loads, then every 1000 milliseconds using `setInterval()`.

## Customisation

| Change | Where |
|--------|-------|
| Page background | `background` in `body` |
| Card colours | `linear-gradient` in `.clock-container` |
| Time size and colour | `.time` |
| Date size and colour | `.date` |
| Date format | Locale and options in `script.js` |

## Notes

- The time comes from your device's clock.
- The time format follows your browser's language settings.
