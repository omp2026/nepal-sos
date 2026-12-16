# Nepal SOS

**One emergency alert that reaches the nearest help.** A working prototype by **Om Prasad Poudel**, December 2026.

In Nepal, people have to remember separate numbers for police (100), fire (101) and ambulance (102), and a call that reaches the wrong district can be told to "call that district instead". Nepal SOS shows how one SOS could go straight to the nearest police station, ambulance base or fire station, with no alert dropped.

> This is a prototype. Station names and locations are sample data, and it doesn't contact any real emergency service. In a real emergency in Nepal, call 100 (police), 101 (fire) or 102 (ambulance).

## What it does

- **One SOS button:** choose police, ambulance or fire, pick the place on a map of Nepal, and report for yourself or someone somewhere else.
- **Locked phone mock-up:** one tap sends an alert with the phone's location, with no typing.
- **Dashboards:** separate views for police, ambulance and fire, plus a national control room, with live alerts and a map.

## How the routing works

1. The alert goes to the **nearest unit of the service asked for**, measured by distance from where the emergency is (not where the caller is).
2. The receiving unit **owns** the alert: Acknowledge → Dispatch → Resolved.
3. If nobody acknowledges within **60 seconds**, the next nearest unit also sees it and can take it over.
4. A **handover** only happens when the other unit accepts it, so nothing is dropped.
5. Every step is logged with its time.

## Run it

It's one self-contained file: open `app/index.html` in a browser, or host the `app` folder on any static host (Netlify, GitHub Pages).

- Outside Claude, the page runs in **local demo mode**: alerts are kept in the browser, so open the SOS view and the dashboard in two tabs of the same browser.
- Inside its original Claude page, alerts are shared live between devices through a real-time database.

## Screenshots

_Screenshots and a demo GIF to be added: the SOS screen, the lock screen, and an alert arriving on the Kathmandu police dashboard._

## From prototype to a real system

- **Locked phones:** every phone can dial an emergency number from the lock screen; the call-taker enters the alert and the system routes it.
- **Automatic location:** Advanced Mobile Location (AML) sends a phone's GPS location only when an emergency number is dialled. It would need Nepal's telecom authority and mobile operators to switch it on with Google and Apple. Whether Nepal supports it today is unconfirmed.
- **One number** for every service, like 000 in Australia or 112 in Europe.
- **SMS backup** for areas with weak mobile data.
- **Privacy:** location is shared only on an SOS, only with the emergency service, and deleted after the case closes.

## Repository layout

- `app/index.html`: the prototype (caller SOS, lock screen, dashboards, "how it would work" notes).
- `website/nepal-sos.html`: the case-study page for ompoudel.name.np.
- `website/projects-section.html`: a Projects section to add to the portfolio home page.

## Built with

HTML, CSS and JavaScript, a hand-drawn SVG map of Nepal, distance-based (haversine) routing, and a real-time document database. English interface with Nepali labels.
