AI Marine Fisherman Decision-Support System

A web application that helps fishermen decide where and when to fish, using live sea and weather data and a Random Forest model.

Features
Sea conditions, fishing risk, predicted abundance and a recommendation
Fishing zone map, analytics and CSV upload
Kannada/English advisory panel
Listen to the advisory and ask by voice (depends on browser and device)
Use current location
Rough-sea alerts while the app is open
Last saved report when data can't be fetched
SOS by SMS or WhatsApp, and a call button for Coast Guard 1554
Tech stack
Frontend: React, Vite, Tailwind CSS
Backend: Node.js, Express
Database: MongoDB Atlas
Model: Random Forest
Data: Open-Meteo APIs
Setup

Requires Node.js 18 or newer and a MongoDB connection string.

Copy backend/.env.example to backend/.env and fill in your own values, including PORT=5000.

Backend:

bash
cd backend
npm install
npm start

Frontend, in a second terminal from the project root:

bash
npm install
npm run dev

Open http://localhost:8080.

For a new database, run npm run seed once in backend to create demo users.

Limitations
The abundance model is trained on a synthetic, formula-based index, not real catch records.
The app is decision support only. It is not an official safety warning. Always check official forecasts before going to sea.
Future scope
Train on real catch data from Indian waters
Kannada support across all pages, and Tulu
SMS alerts
Installable mobile version with better offline support
