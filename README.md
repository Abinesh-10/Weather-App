# Weather App

Current weather and a short forecast for any city, or for your current location. Built with React, Vite and Tailwind CSS, using the OpenWeather API.

## Features

- Search by city name or use your browser's location
- Current conditions and the next five forecast entries
- Background that changes with the weather
- Dark and light mode

## Run it

You need Node.js and a free [OpenWeather API key](https://openweathermap.org/api).

```bash
git clone https://github.com/Abinesh-10/Weather-App.git
cd Weather-App
npm install
cp .env.example .env   # then add your key to .env
npm run dev
```

The key is used in the browser, so anyone who opens a deployed copy can see it. Use a free key that has no billing attached.
