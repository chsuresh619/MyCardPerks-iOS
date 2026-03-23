# MyCardPerks — iOS

A mobile app to manage your credit card wallet and instantly view each card's perks, rewards, and benefits — all in one place.

Built with React Native + Expo, optimized for iOS.

---

## Features

- **Card Wallet** — Store and manage multiple credit cards with a sleek dark UI
- **Smart Search** — Search from a comprehensive database of credit cards
- **Reward Rates** — View category-by-category reward rates (dining, travel, groceries, etc.)
- **Card Perks** — See lounge access, travel credits, insurance, and other benefits at a glance
- **Welcome Bonuses** — Track sign-up bonuses and spend requirements
- **Custom Themes** — Choose from 8 gradient color schemes per card
- **Offline & Private** — All data stored locally on your device, no account needed

---

## Screenshots

_Coming soon_

---

## Tech Stack

| | |
|---|---|
| Language | TypeScript |
| Framework | React Native 0.83 + React 19 |
| Build | Expo SDK 55 |
| Storage | AsyncStorage (local, no backend) |
| UI | expo-linear-gradient, react-native-modal |

---

## Getting Started

### Prerequisites

- Node.js 18+
- Xcode (for iOS Simulator)
- Expo CLI (`npm install -g expo-cli`)

### Install & Run

```bash
git clone https://github.com/chsuresh619/MyCardPerks-iOS.git
cd MyCardPerks-iOS
npm install
npm run ios
```

Or scan the QR code with **Expo Go** on your iPhone after running `npm start`.

### Build for App Store

```bash
npm install -g eas-cli
eas build --platform ios
```

---

## Project Structure

```
src/
  screens/      # Main HomeScreen
  components/   # Reusable UI components
  utils/        # CSV parser and helpers
  data/         # Data loading utilities
  types.ts      # TypeScript interfaces
assets/
  credit_cards.csv   # Credit card database
  *.png              # App icons and splash
```

---

## Related

- [MyCardPerks Android](https://github.com/chsuresh619/MyCardPerks)

---

## License

MIT
