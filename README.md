# Catherine McAuley School Website

> A school website with a live local weather report.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_site-2ea44f?style=for-the-badge)](https://catherine-uni.vercel.app) ![Stack](https://img.shields.io/badge/Built_with-React-61DAFB?style=for-the-badge)

## Preview

![Catherine McAuley School Website hero section](docs/hero.jpg)

## About

A home page for a Reception to Year 6 school, with a small Express service that fetches and caches weather data.

## Features

- Animated hero and principal's welcome
- Values, teaching and learning, and school timeline sections
- News stories, enrolment and visit information
- Live, hourly and 7-day weather from Open-Meteo, cached for 10 minutes

## Tech stack

React · Vite · Express · Open-Meteo API · Lucide icons

## Run it locally

Requires Node.js 20 or newer.

```bash
git clone https://github.com/prasadshreenidhi11-source/catherine-uni.git
cd catherine-uni
npm install
npm start      # weather API
npm run dev    # website, in a second terminal
```

Then open http://localhost:5173.

## Environment variables

Create a `.env` file with:

```ini
PORT=
SCHOOL_NAME=
CAMPUS_LOCATION=
SCHOOL_LATITUDE=
SCHOOL_LONGITUDE=
SCHOOL_TIMEZONE=
```

## Author

**Shreenidhi Prasad** · [GitHub](https://github.com/prasadshreenidhi11-source)
