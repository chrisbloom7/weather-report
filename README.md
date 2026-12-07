# 🌦️ Weather Report - A Ruby on Rails 8 Application

This is a Ruby on Rails 8 application that allows users to search for weather forecasts using a location autocomplete feature powered by Geocoder and OpenWeather API.

## 🚀 Features

- ✅ Search for a location using autocomplete (Stimulus.js + Geocoder + Nominatim API)
- ✅ Retrieve weather data using OpenWeather API
- ✅ Cache results using Redis (for faster subsequent requests)
- ✅ Live updates using Hotwire/Stimulus
- ✅ TailwindCSS + DaisyUI for modern UI styling

## 📦 Installation

### Prerequisites

- Ruby 3.3.4 (see `.ruby-version`)
- Node.js with npm (installs the DaisyUI package used by Tailwind)
- Redis (see step 2)

### 1️⃣ Clone the Repository

```shell
git clone https://github.com/chrisbloom7/weather-report.git
cd weather-report
```

### 2️⃣ Install Dependencies

```shell
bundle install
npm install
```

You'll also need to install Redis on your machine. You can do this using Homebrew:

```shell
brew install redis
```

`bin/dev` starts `redis-server` for you (see `Procfile.dev`), so you only need it installed.

### 3️⃣ Setup Environment Variables

Create a .env file and add:

```env
OPENWEATHER_API_KEY=your_api_key_here
# Production only: development uses redis://localhost:6379/1
REDIS_URL=your_redis_url_here
# Production only
SECRET_KEY_BASE=your_secret_key_here
```

`bin/dev` loads the `.env` file automatically (via Foreman). Only `OPENWEATHER_API_KEY` is needed for local development.

### 4️⃣ Setup Database

(This project does not require a database, but Rails expects one to be present)

```shell
bin/rails db:create
bin/rails db:migrate
```

### 5️⃣ Start the Server

```shell
bin/dev
```

Visit http://localhost:3000 🚀

## 🧪 Running Tests

Run Rails Unit Tests

```shell
bin/rails test
```

The tests do not need Redis or an OpenWeather API key.

## 📝 API References

- [OpenWeather API](https://openweathermap.org/api)
- [Geocoder Gem](https://github.com/alexreisner/geocoder)
- [Nominatim API](https://nominatim.org/release-docs/develop/api/Search/)
- [TailwindCSS](https://tailwindcss.com/)
- [DaisyUI](https://daisyui.com/)
