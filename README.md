# Weather App

A Flutter weather app that changes color with the conditions.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white) ![Bloc](https://img.shields.io/badge/State-Bloc%2FCubit-5A45FF)

## Features

- Search for any city
- Average, highest and lowest temperature for the day
- Weather condition with its icon and last update time
- App colors that follow the weather, such as amber for sunny and grey for cloudy

## How it works

`WeatherCubit` calls [WeatherAPI](https://www.weatherapi.com) through Dio and emits loading, success or failure states. The app bar and background read their color from the current condition.

```text
lib/
├── Cubit2/     weather cubit and states
├── Models/     forecast model
├── Screens/    home, search and weather details
└── Services/   WeatherAPI client
```

## Getting started

You need the Flutter SDK (Dart 3.4.3 or newer) and an Android or iOS device or emulator.

```bash
git clone https://github.com/alitoson123/Weather-app.git
cd Weather-app
flutter pub get
flutter run
```

Get a free key from [weatherapi.com](https://www.weatherapi.com/signup.aspx) and set it in `lib/Services/service_func.dart`.

Related: [weather-app-mix](https://github.com/alitoson123/weather-app-mix) adds user accounts to this app.

## Author

**Ali Toson**, Flutter developer · [Portfolio](https://ali-toson.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ali-toson/) · [GitHub](https://github.com/alitoson123)
