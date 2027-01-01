<img src="./assets/hero.png" alt="Valentin. iPhone apps and websites." width="100%" />

I study computer science at DHBW Lörrach and build iPhone apps and websites. What interests me most right now is AI that runs on the device, so personal data can stay there.

**[valentinm.dev](https://valentinm.dev)** · **[hello@valentinm.dev](mailto:hello@valentinm.dev)**

## Selected work

<img src="./assets/fitlens.png" alt="FitLens: three app screens showing the weekly overview, training load and the coach chat" width="100%" />

### FitLens

**Student project**, built by two people

An iOS app that reads workouts, sleep and heart data from Apple Health and explains training load and recovery. The analysis runs on the iPhone.

**My part**

- **Coach chat:** answers questions about your own training with a local model (Apple Intelligence or MLX). Fixed rules handle topics like pain and take over if the model fails.
- **Health data:** the Apple Health import, and a load score that compares the last 7 days with the last 28.
- **Security:** AES-GCM encryption with the key in the Keychain, and row level security in Postgres, covered by database tests.
- **CI:** every pull request is built and tested on GitHub Actions.

`Swift` `SwiftUI` `HealthKit` `MLX` `Supabase`

<sub>Images show the design mockups. The app is in German.</sub>

<br />

<img src="./assets/minduly.png" alt="Minduly, productivity with local AI: one typed sentence becomes four to-dos with due dates" width="100%" />

### Minduly

**In progress**, my own project, not on the App Store yet

A productivity tool with local AI. Notes, to-dos, calendar and focus sessions live in one iPhone app, and you fill it by typing what is on your mind. The AI runs on the phone and sorts it into notes and to-dos with due dates.

- **Typed model output:** Apple's on-device model fills a Swift type directly, so there is no text to parse and to-dos stream in one by one.
- **Works without AI:** a small English and German parser takes over when the model is unavailable or fails.
- **No account, no backend:** notes, to-dos and events stay on the phone.

`Swift` `SwiftUI` `SwiftData` `Foundation Models`

## What I work with

| | |
|---|---|
| **Apps** | Swift, SwiftUI, SwiftData, HealthKit |
| **Web** | TypeScript, React, Next.js, Node.js |
| **Data** | PostgreSQL, Supabase |
| **Also used** | Python, Java, Docker |

## Want to see the code?

Most of my repositories are private. Write to me at [hello@valentinm.dev](mailto:hello@valentinm.dev) and I will gladly walk you through a project.

