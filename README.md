# REVA Horizon: Event Countdown Dashboard

A responsive web dashboard that shows live countdowns to upcoming university events, hackathons and student project showcases. Users can browse events by category, search them, add their own events and set reminders.

**Author:** Purva Vachanni, B.Tech CSE (AI & ML), REVA University

---

## Project Description

Students often miss campus events and project showcases because the information is scattered and a plain date gives no sense of how much time is left. REVA Horizon solves this by putting every event in one place and turning each date into a live, second-by-second countdown.

The project is built entirely with front-end technologies, so it needs no backend, database or installation. Data is saved in the browser using `localStorage`.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure, event form and modal dialog |
| CSS3 | Styling, custom properties (variables), Grid/Flexbox, animations, responsive layout |
| JavaScript (ES6) | Countdown logic, DOM updates, filtering, search and event handling |
| localStorage | Saves custom events and reminders in the browser |
| Google Fonts | Inter and JetBrains Mono typefaces |
| Git & GitHub | Version control and hosting |

## Features

- **Live clock:** real-time date and time shown in the header.
- **Featured event:** a hero card with a countdown to the next upcoming event.
- **Live countdowns:** every event card shows days, hours, minutes and seconds remaining, updated every second.
- **Category filters:** filter by Tech Projects, Hackathons or Campus Events, with event counts.
- **Search:** find events by title, venue or description as you type.
- **Add events:** a form to publish your own event with title, category, date, venue and description.
- **Delete events:** remove events you have added.
- **Reminders:** one-click "Remind Me" with confirmation toast messages.
- **Data persistence:** custom events and reminders are kept after refreshing the page.
- **Responsive design:** works on desktop, tablet and mobile screens.
- **Safe input handling:** user-entered text is escaped to prevent HTML injection.

## How to Run

No installation is required.

**Option 1: Open directly**
1. Download or clone this repository.
2. Double-click `index.html` to open it in any modern browser (Chrome, Edge, Firefox).

**Option 2: Clone with Git**
```bash
git clone https://github.com/purvavachanni-prog/event-countdown-dashboard.git
cd event-countdown-dashboard
```
Then open `index.html` in your browser.

**Option 3: Local server (optional)**
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000` in your browser.

## Project Structure

```
event-countdown-dashboard/
├── index.html    # Page structure and event form
├── styles.css    # Styling and responsive layout
├── script.js     # Countdown logic, filters, search, storage
└── README.md     # Project documentation
```

## Learning Outcomes

- Working with the JavaScript Date API and `setInterval` for live timers.
- Rendering UI dynamically from a state array and keeping filters and search in sync.
- Saving and restoring data with `localStorage`.
- Building a responsive, accessible interface with modern CSS.

## Future Improvements

- Backend and database so events are shared across users.
- Email or browser notifications for reminders.
- Calendar export (.ics) and event images.

## Author

**Purva Vachanni**
GitHub: [purvavachanni-prog](https://github.com/purvavachanni-prog)
LinkedIn: [Purva Vachanni](https://www.linkedin.com/in/purva-vachanni-542949392/)
