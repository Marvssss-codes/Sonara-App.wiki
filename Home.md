Sonara-App Wiki
Project Overview

Sonara is an age-based music recommendation app built with React Native and Expo. The app analyzes user age to suggest songs that best fit their taste while providing a modern, user-friendly interface for music playback and discovery.

Features

Personalized music recommendations based on user age.

Browse trending songs and curated playlists.

Full-screen music player with playback controls.

Offline-friendly design with caching.

Smooth navigation using Expo Router.

Track playback using a simplified service compatible with Expo Dev Client.

Tech Stack

Frontend: React Native, Expo, TypeScript, Tailwind CSS.

Backend: Firebase (for authentication and watchlist storage).

Libraries: Expo Router, react-native-track-player (Dev Client), react-native-image-colors.

Setup & Installation

Clone the repository:

git clone https://github.com/Marvssss-codes/Sonara-App.git


Install dependencies:

npm install


Start the development server:

npx expo start

Roadmap

Integrate advanced recommendation algorithms.

Improve offline caching and sync with cloud database.

Add social sharing features for playlists.

Implement user profile customization.

Notes

Expo Go does not support all native modules; a Dev Client is recommended for full playback functionality.

TrackPlayer features are partially mocked for UI testing in Expo Go.