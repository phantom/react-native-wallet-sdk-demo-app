# Repository instructions

## Purpose
This Expo React Native demo shows how to use `@phantom/react-native-wallet-sdk` to create a wallet and sign transactions.

## Layout
- `src/` contains the application entrypoint and wallet SDK integration.
- `metro.config.js`, `babel.config.js`, and `src/setupPolyfill.ts` configure the required Buffer, crypto, and stream polyfills.

## Commands
- Install dependencies: `npm install`
- Run iOS: `npm run start:ios`
- Run Android: `npm run start:android`
- Lint: `npm run lint`
- Type-check: `npm run check-types`
- Test: `npm test -- --runInBand`

## Constraints
Use a custom Expo development client. The native dependencies and deep-linking integration are not compatible with Expo Go.
