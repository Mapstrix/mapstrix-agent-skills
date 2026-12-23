---
name: mapstrix-migration
description: Move an app or service from Mapbox to Mapstrix, for UK use. Use when asked to replace Mapbox, compare what would break, or switch @pawan-pk/react-native-mapbox-navigation, @rnmapbox/maps, Mapbox Directions, Geocoding, GL JS or the Mapbox Navigation SDK to Mapstrix.
---

# Move from Mapbox to Mapstrix

## 1. Check that it fits, before changing code

Search the project for `mapbox`, `mapboxgl`, `api.mapbox.com`, `mapbox://` and `MBXAccessToken`, and list each use. Tell the person first if it needs something Mapstrix does not have:

- places outside the United Kingdom
- live or typical traffic (`driving-traffic`, `depart_at`, `arrive_by`, congestion annotations)
- satellite imagery, or styles made in Mapbox Studio
- isochrones, map matching, static images, tilequery, Search Box or Geocoding v6
- Flutter or Unity SDKs

Then agree on what happens to those parts.

## 2. Read the guide for the platform

- REST: <https://mapstrix.com/docs/migration/api.md>
- iOS: <https://mapstrix.com/docs/migration/ios.md>
- Android: <https://mapstrix.com/docs/migration/android.md>
- React Native: <https://mapstrix.com/docs/migration/react-native.md>
- Web: replace `mapbox-gl` with `maplibre-gl`, see <https://mapstrix.com/docs/web.md>

## 3. Make the change

- REST: replace the host with `https://api.mapstrix.com` and the token with a Mapstrix one (`pk.…`). Paths and JSON stay the same.
- React Native: replace the import of `@pawan-pk/react-native-mapbox-navigation` with `@mapstrix/react-native-navigation`. The props and events are the same.
- Web: rename `mapboxgl` to `maplibregl`, use full `https://` style URLs instead of `mapbox://`, and remove `accessToken`: the token goes in the style URL.
- Mapbox style ids such as `streets-v12` and `dark-v11` give the light or dark Mapstrix map. Layer names differ, so code that edits built-in layers needs rewriting. Your own sources and layers don't.
- Remove code that cut routes to 25 points: Mapstrix takes 100. Matrix is the other way round: 10 points, not 25.
- Remove Mapbox's secret download token and its Maven repository or `.netrc` entry.

## 4. Check it

Request a real UK route, load the map, and test on a device or simulator. Look for places that read `congestion` or `duration` annotations, which are now missing. The default units are imperial and `language=en` is British English. Keep the map data credit visible.
