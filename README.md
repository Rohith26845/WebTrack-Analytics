# WebTrack Analytics (React + Express)

## Run it
1. Install Node.js 18+.
2. Extract the ZIP and open the folder in VS Code.
3. Open Terminal > New Terminal.
4. Run `npm install`.
5. Run `npm run dev`.
6. Open the Vite URL printed in the terminal (usually http://localhost:5173).

Vite serves the React dashboard; Express stores events in `server/data/events.json`.

## Metrics
Screen resolution, viewport size, page path/title, page views, button/link clicks, browser, OS, device category, referrer, active time, recent activity heartbeat, optional approximate location.

## Track another React website
Copy `src/Tracker.jsx` into the website you want to measure and mount:
```jsx
import { TrackingConsent, LocationOptIn } from "./Tracker.jsx";
function App() {
  return <>
    <TrackingConsent siteId="your-website-name" />
    <LocationOptIn siteId="your-website-name" />
    {/* your website */}
  </>;
}
```
In production, point the tracker API path at your deployed analytics server and configure HTTPS, CORS and an allowed-origin policy.

## Important limitations and privacy
This is a learning/demo project. Events are stored in a local JSON file. To collect multiple real visitors, deploy the API on a server reachable by all monitored websites. Active status is estimated from 15-second heartbeats and a 60-second freshness window. Session IDs are anonymous sessionStorage identifiers, not verified people. Location is off by default, requires separate browser permission, and coordinates are rounded to one decimal place before storage. This demo does not collect form text, passwords, keystrokes or arbitrary page content.

Before public deployment, add admin authentication, HTTPS, rate limiting, origin allow-listing, a database, retention/deletion controls and a clear privacy notice. Do not use covert tracking.
