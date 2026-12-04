# TRIPLAN

## Project Overview

TRIPLAN is a web application for planning intelligent, personalized, and environmentally responsible trips.

The application helps users create a complete travel plan by combining travel recommendations, activity and itinerary planning, budget estimation, accommodation selection, and carbon-footprint calculation.

TRIPLAN is designed to provide a simple, centralized experience: users select their profile and destination preferences, plan optimized activities, compare the estimated trip cost with their budget, and evaluate the environmental impact of their choices.

## Main Features

### Travel Recommendations
- Generate travel recommendations according to the selected user profile.
- Explore available destinations and activities.
- Start itinerary planning directly from a recommended destination.

### Activity and Itinerary Planning
- Browse activities available for a destination.
- Select activities and define a starting point.
- Create a single-day or multi-day itinerary.
- Generate an optimized route using a nearest-neighbor algorithm.
- Display the itinerary on an interactive map.
- Set the length of the stay and review a daily activity program.
- Remove activities and recalculate the proposed itinerary.

### Trip Cost Management
- Estimate the total cost of activities and accommodation.
- View the cost breakdown by category.
- Choose accommodation and compare nightly prices.
- Remove selected activities and update the estimate immediately.
- Compare the final estimated cost with the user's budget.

### Carbon-Footprint Calculation
- Calculate the carbon footprint of travel.
- Estimate accommodation-related emissions.
- Provide environmental information to help users make more responsible travel choices.

## Project Architecture

TRIPLAN is split into two main applications:

- **Triplan-front**: React interface for profiles, recommendations, itineraries, maps, costs, and carbon calculations.
- **Triplan-back**: Spring Boot REST API for users, profiles, recommendations, activities, itineraries, accommodation, and carbon-related data.
- **PostgreSQL**: persistent database used by the backend.

The frontend communicates with the backend through Axios HTTP requests. Geographical information is displayed with Leaflet and React Leaflet.

## Technologies Used

| Area | Technologies |
|---|---|
| Frontend | React 18, React Router, Axios, Bootstrap |
| Maps | Leaflet, React Leaflet |
| Graphics and UI | React Konva, Konva |
| Backend | Java 17, Spring Boot 2.7, Spring Web, Spring Data JPA |
| Database | PostgreSQL, Hibernate |
| Build tools | npm, Maven |
| Testing | JUnit, Mockito |

## Contributors

| Contributor | Contribution |
|---|---|
| Celia KOUFFI | Travel recommendations and user-profile features |
| Roumayssae EL KENZ | Activity planning, itineraries, accommodation, and trip-cost features |
| Khadija IDRISSI | Carbon-footprint calculations and environmental-impact features |
