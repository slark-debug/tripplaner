# Hyderabad Trip Planner

A lightweight, responsive trip planner for Hyderabad. The app is a single static HTML page with no build step or runtime dependencies.

## Features

- Three-day itinerary with Google Maps links
- Photo carousel with details for eight Hyderabad sights, including highlights, visit-time guidance, approximate activity/food budgets, live map/transit links, and photo credits
- Trip dates and itinerary length
- Editable trip to-dos and packing checklist
- Expense tracker with browser-local persistence
- Excel-compatible CSV export covering itinerary, featured places, tasks, packing, and expenses
- Printable expense receipt that can be saved as a PDF from the browser print dialog
- Practical travel notes and responsive layout

Trip data is stored in the browser's local storage. It is not synced between devices.
Place prices are planning estimates, not live quotes; confirm current tickets, food prices, transit routes, and opening hours with the relevant venue or operator.

## Run locally

Open `index.html` in a browser.

## Deploy to Vercel

1. Import this GitHub repository in Vercel.
2. Select the **Other** framework preset.
3. Leave the build command empty and deploy the project root.

The root `index.html` is served directly; no build or install command is needed.
