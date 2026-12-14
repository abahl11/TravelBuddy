Live Link: https://travel-buddy-u6zl.onrender.com/

# TravelBuddy – Find Your Travel Companion

**TravelBuddy** is a MERN-stack web application designed to help college students find travel companions, discover people visiting the same destinations, and coordinate trips together.

Planning a trip alone can sometimes be difficult, especially when you want someone to share the experience with. TravelBuddy aims to solve this problem by connecting people with similar travel plans and making group travel easier.

## Project Overview

TravelBuddy provides a platform where students can:

1. Create an account and log in.
2. Create a trip by entering their destination, travel dates, and trip description.
3. Discover other travelers planning trips to similar destinations.
4. Connect with people who have compatible travel plans.
5. Coordinate their travel plans and explore opportunities to travel together.
6. Split and manage shared travel expenses among group members.

The main idea is simple: **You don't always need to travel alone. Find someone heading to the same destination!**

## The Problem

Students often want to explore new places but face challenges such as:

- Not having friends available to travel with.
- Finding people with similar travel interests.
- Discovering other travelers visiting the same destination.
- Coordinating travel plans with people who have similar schedules.
- Managing and splitting expenses fairly during group trips.

TravelBuddy addresses these challenges by bringing travelers together through a single platform.

## Key Features

### 1. User Authentication

- User registration and login.
- Secure user authentication.
- Individual user profiles.

### 2. Trip Management

- Create and publish travel plans.
- Specify destinations, travel dates, and trip descriptions.
- Manage trip information.

### 3. Location-Based Trip Discovery

- Discover trips based on geographical proximity.
- Find travelers visiting nearby or similar destinations.
- Use geographical coordinates to support location-based searches.

### 4. Traveler Connections

- Discover people with similar travel interests.
- Connect with potential travel companions.
- Coordinate travel plans.

### 5. Expense Splitter

- Track shared expenses during group trips.
- Split expenses among multiple travelers.
- Maintain expense records to make group expense management easier.
- Help travelers keep track of shared costs and individual contributions.

## How It Works

A typical user journey looks like this:

1. **Sign Up:** A student creates an account on TravelBuddy.
2. **Create a Trip:** The student adds their destination, travel dates, and other details.
3. **Discover Travelers:** The application helps identify other travelers with relevant destinations and plans.
4. **Connect:** Users can connect with people whose travel plans align with theirs.
5. **Plan Together:** Travelers coordinate their plans and organize their trips.
6. **Split Expenses:** Group members can record shared expenses and manage how costs are divided.

## Technology Stack

- **Frontend:** React.js
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Geocoding:** Mapbox Geocoding API
- **Geospatial Queries:** MongoDB 2dsphere indexing

## How Location Matching Works

One of the important technical aspects of TravelBuddy is its location-based discovery functionality.

Instead of relying only on destination names, the application uses geographical coordinates to support location-based searches.

The process works as follows:

1. A user enters a destination.
2. The Mapbox Geocoding API converts the destination into geographical coordinates (latitude and longitude).
3. The coordinates are stored in MongoDB using the GeoJSON Point format.
4. MongoDB's `2dsphere` geospatial index enables efficient geographical queries.
5. Queries such as `$near` and `$geoWithin` can be used to discover trips within a specified geographical area.

This enables location-aware travel discovery rather than relying entirely on text-based destination matching.

