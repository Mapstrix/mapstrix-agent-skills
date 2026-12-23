---
name: mapstrix-navigation
description: Add Mapstrix maps and turn-by-turn navigation to React Native (Expo), iOS (Swift) or Android (Kotlin) apps in the UK. Use when installing or configuring @mapstrix/react-native-navigation, mapstrix-ios or com.mapstrix artifacts, or when debugging guidance, voice, background location, CarPlay or Android Auto with them.
---

# Mapstrix navigation SDKs

Read the page for the platform before writing code. The version numbers and options there are current; don't guess them.

| Platform | Install | Guide |
| --- | --- | --- |
| React Native (Expo) | `npm install @mapstrix/react-native-navigation` | <https://mapstrix.com/docs/react-native.md>, <https://mapstrix.com/docs/react-native/navigation.md>, <https://mapstrix.com/docs/react-native/maps.md> |
| iOS 15+ (Swift package) | `https://github.com/mapstrix/mapstrix-ios` | <https://mapstrix.com/docs/ios.md>, <https://mapstrix.com/docs/ios/navigation.md> |
| Android, minSdk 24 | `com.mapstrix:mapstrix-navigation` on Maven Central | <https://mapstrix.com/docs/android.md>, <https://mapstrix.com/docs/android/navigation.md> |

## React Native

```tsx
import MapstrixNavigation from '@mapstrix/react-native-navigation';

<MapstrixNavigation
  style={{ flex: 1 }}
  startOrigin={{ latitude: 51.5079, longitude: -0.128 }}
  destination={{ latitude: 51.5031, longitude: -0.1132, title: 'Waterloo' }}
  showCancelButton
  onArrive={({ index }) => {}}
  onCancelNavigation={() => router.back()}
/>
```

- It has native code: it needs a development build and does not run in Expo Go. Run `npx expo prebuild --clean` after changing the config plugin's options.
- The component needs a size. Give it `flex: 1` in a parent that has a height.
- Changing `startOrigin`, `destination` or `waypoints` starts a new route. Keep these objects stable between renders, with `useMemo` or state.
- `onArrive` also fires at every stop. Compare `index` with the number of stops before you close the screen.

## All platforms

- Coordinates in the SDKs are named `latitude` and `longitude`, or are platform types. Only the REST API uses `longitude,latitude` text.
- A route takes up to 100 points. Points that only shape the path should be pass-through, not stops: `separatesLegs: false` in React Native and iOS, waypoint indices on Android.
- Test without driving: `shouldSimulateRoute` in React Native, and the route simulators in the native SDKs.
- Background guidance needs the `location` background mode on iOS, and a foreground service on Android that the SDK declares. Google Play asks for a declaration for it.
- CarPlay and Android Auto are supported, but Apple and Google must approve the app first.
- There is no live traffic and no lane guidance. Routing needs a connection; map areas can be saved for offline use.
- Tokens limited to websites don't work in apps. Use a separate token.
- Keep the map data credit visible.
