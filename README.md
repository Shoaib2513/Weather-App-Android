🌦️ Android Weather App (Kotlin)

An interactive Android Weather Application built using Kotlin that fetches real-time weather data from a REST API and displays it with dynamic backgrounds and Lottie animations based on weather conditions.


🚀 Features

🌍 Real-time weather data using REST API

🔍 Search weather by city name

🎨 Dynamic UI based on weather conditions

🎞️ Lottie animations for rain, snow, clouds, and sun

⏳ Splash screen on app launch

📊 Displays temperature, humidity, wind speed, sunrise & sunset

⚠️ Basic error handling for invalid searches



🛠️ Tech Stack

Language: Kotlin

UI: XML

Networking: Retrofit + REST API

Animations: Lottie

Architecture: Activity-based

Tools: Android Studio, Git, GitHub



📂 Project Structure
com.example.weatherapp
│── ApiInterface.kt
│── MainActivity.kt
│── SplashActivity.kt
│── WeatherApp.kt
│── Models
│   ├── Weather.kt
│   ├── Wind.kt
│   ├── Clouds.kt
│   ├── Coord.kt
│   ├── Sys.kt



🔑 API Used

OpenWeatherMap API

⚠️ API key is not committed for security reasons.

▶️ How to Run

Clone the repository

Open the project in Android Studio

Add your API key

Run on emulator or physical device



## 📸 Screenshots

<p align="center">
  <img src="screenshots/splashscren.jpeg" alt="Splash Screen" width="45%" />
  <img src="screenshots/homescreen.jpeg" alt="Home Screen" width="45%" />
</p>




📌 Future Improvements

MVVM architecture

Jetpack Compose migration

Offline caching with Room

Better error & loading states

👤 Author

Shoaib Akhtar
BTech CSE | Android Developer | Kotlin
Lovely Professional University
