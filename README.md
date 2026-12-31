<p align="center">
  <img src="assets/images/CultureConnectLogo.png" alt="CultureConnect" width="420">
</p>

A mobile app for finding, hosting and chatting about local cultural events, built for iOS and Android.

<p align="center">
  <a href="https://youtu.be/Feo5sotBmDw">
    <img src="https://img.youtube.com/vi/Feo5sotBmDw/hqdefault.jpg" alt="Watch the CultureConnect presentation on YouTube">
  </a>
</p>

<p align="center"><a href="https://youtu.be/Feo5sotBmDw">Watch the presentation</a></p>

**Status:** a group project from February 2024. The original database is no longer running, so the video is the best way to see the app working.

## Features

- Sign up, sign in and edit your profile
- Browse events and filter them by distance from your location or a postcode
- See events on a map
- Attend an event, or cancel if plans change
- Host an event with a date, time, address and photo
- See the events you're hosting or attending, and delete ones you host
- Message event hosts in real time

## My part

This was a team project. I mainly worked on the messaging:

- The chat screen, which loads a conversation and shows new messages as they arrive
- The inbox, which lists your conversations
- The "Chat to Host" button, which reopens an existing conversation instead of starting a second one
- The Supabase queries and realtime subscriptions behind them

Teammates helped with the styling of these screens.

I also worked on the first version of the sign in and sign up screens.

## Built with

- React Native, Expo and Expo Router
- TypeScript
- Supabase for the database, sign in, image storage and realtime messages
- React Native Maps
- [Postcodes.io](https://postcodes.io) to turn postcodes into map locations

## Run it locally

You need Node.js and an Android emulator or iOS simulator. The app uses Expo SDK 50, which is too old for the current Expo Go app on a phone.

```sh
git clone https://github.com/WSarkhan/CultureConnect.git
cd CultureConnect
npm ci
```

Create a file named `.env` with the details of your own Supabase project:

```sh
EXPO_PUBLIC_SUPABASE_URL=your-project-url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

Then start the app:

```sh
npm start
```

The database setup isn't in this repo yet, so a new Supabase project won't have the tables the app needs.

## Team

Built by [JoravarSinghPunia](https://github.com/JoravarSinghPunia), [tjejack](https://github.com/tjejack), [karisan31](https://github.com/karisan31), [BillyLangdown](https://github.com/BillyLangdown) and [WSarkhan](https://github.com/WSarkhan). The original repo is [JoravarSinghPunia/CultureConnect-Application](https://github.com/JoravarSinghPunia/CultureConnect-Application).
