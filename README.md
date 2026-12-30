# 📚 Study Timer

A simple, good-looking study timer that logs every session and shows your progress by day, week and month. It runs in the browser, works on phones, and saves everything on your own device. No account, no sign-up, no server.

**Live app:** https://khyathi-ctrl.github.io/study-timer/

## Features

- **Timer** with presets (15, 25, 45, 60, 90 minutes) or a custom length, plus an optional label for what you are studying
- **Alarm** when time is up, with six sounds to choose from (Classic beep, Chime, Bell, Digital, Soft pulse, Siren) and a test button
- **Automatic saving:** each finished session is stored the moment the timer ends, even if you closed the app mid-session
- **History** with totals for today, this week and this month, a 7-day bar chart, and a session list you can filter and delete from
- **Streak counter** that counts consecutive days with at least one session
- **Custom look:** solid background colors, any color from a picker, or your own image as wallpaper. Text color can change every so often, or stay fixed
- **Keeps your screen awake** while a session runs, so the alarm can sound

## How to use

1. Open the live link above.
2. Pick a length, optionally type a label, and press **Start**.
3. When the alarm rings, press **Stop alarm**. The session is already saved.
4. Check the **History** tab for your totals and streak, and the **Look** tab to change colors, wallpaper and the alarm sound.

## Install it on your phone

**Android (Chrome):** open the live link, tap the ⋮ menu, then **Add to Home screen**.

**iPhone (Safari):** open the live link, tap **Share**, then **Add to Home Screen**.

## Your data and privacy

All sessions and settings are saved in your browser's local storage on your own device. Nothing is sent anywhere. Each person who opens the link has their own separate history. Clearing your browser data deletes your history, and data does not move between devices or between different web addresses.

## Limitations

This is a web app. The alarm can only ring while the page is open and the phone is awake. If the page is in the background or the phone is locked, the browser may pause it. Your session is still saved when you return. A guaranteed background alarm needs a native app, for example by wrapping this page with [Capacitor](https://capacitorjs.com/) and its Local Notifications plugin.

## Run it locally

It is a single file with no build step. Download `index.html` and open it in any modern browser.

## Tech

Plain HTML, CSS and JavaScript. The alarm sounds are generated with the Web Audio API, wallpapers are resized with a canvas before saving, and the screen stays on using the Screen Wake Lock API.

## Project structure

```
index.html   the whole app
README.md    this file
```
