# EcoDrive — Eco Driving Tracker

A single-page web app that estimates travel-related CO₂ emissions and trip costs for different transport choices. It also keeps a local trip history and provides practical eco-travel tips.

## Features

- Estimate trip emissions and costs from distance and vehicle/transport type.
- Supports petrol, diesel, hybrid, electric vehicles, public buses, suburban trains, walking, and cycling.
- Adjust mileage, energy use, fuel/electricity price, or trip fare where applicable.
- Display estimated CO₂ per trip, estimated cost, and an educational eco score.
- Save up to the latest 100 trips in browser local storage.
- Review total distance, estimated emissions, costs, and recent trip history.
- Clear saved trip history.
- Read practical suggestions for lower-emission travel.

## Built with

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage`

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Enter a journey's details and select **Calculate & save trip**.

No build tools, package installation, or backend server are required.

## Important estimation note

The emission factors in this educational project are simplified illustrative values, not official real-time measurements or a lifecycle assessment. Actual emissions vary with vehicle efficiency, electricity generation, occupancy, traffic, and other conditions. Results should be treated as estimates, not precise environmental measurements.

## Data and privacy

Trip history is saved in the current browser using `localStorage`; it is not synchronized to a server or other devices. Clearing browser site data may remove the history.
