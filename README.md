# Emergency Signal Preemption System (uOttaHack 2026)
A real-time infrastructure system designed to reduce emergency response times by dynamically adjusting traffic signals based on live vehicle GPS data. This project was developed during uOttaHack 2026 to solve urban congestion issues for emergency services.

## Overview
Traditional emergency lights rely on line-of-sight or static priority. This system leverages live GPS telemetry to clear paths several blocks in advance. We simulated an ambulance route through Downtown Ottawa, fetching real-time traffic signal states via API and updating them dynamically based on the vehicle's proximity and velocity.

## Technical Implementation
Real-time Data Processing: Handled high-frequency GPS updates to calculate distance-to-intersection with minimal latency.

Dynamic API Integration: Interfaced with traffic signal control APIs to fetch current states and push override commands.

Predictive Routing: Implemented logic to identify which signals along a pre-determined route required preemption to ensure a "green wave" for the emergency vehicle.

## Key Features
Live GPS Tracking: Mocked/Real-time tracking of emergency assets.

Traffic Signal Overrides: Automated switching of signal phases (Red to Green) based on vehicle ETA.

Concurrency: Managed multiple signal updates and location pings simultaneously to ensure system reliability.

## Tech Stack
Language: JavaScript, Node.js

APIs: Open Street Road Map (OSRM) API, Overpass API 

Tools: Git, Docker

Developed by Tin Djukic at uOttaHack 2026