---
name: mapstrix-maps-and-apis
description: Build with the Mapstrix REST API and web maps for the United Kingdom. Use when code calls api.mapstrix.com, when showing a Mapstrix map in a web page, or when an app needs UK directions, travel times, stop order, geocoding or postcode lookup from Mapstrix.
---

# Mapstrix REST API and web maps

Base URL `https://api.mapstrix.com`. Paths, parameters and JSON follow Mapbox's public API, so Mapbox knowledge applies, except where this page says otherwise.

| Need | Request |
| --- | --- |
| Route | `GET /directions/v5/mapbox/{driving\|walking\|cycling}/{lng,lat;lng,lat…}` |
| Travel times between points | `GET /directions-matrix/v1/mapbox/{profile}/{coordinates}` |
| Best order of stops | `GET /optimized-trips/v1/mapbox/{profile}/{coordinates}` |
| Place, address or postcode search | `GET /geocoding/v5/mapbox.places/{text}.json` |
| Address at a point | `GET /geocoding/v5/mapbox.places/{lng},{lat}.json` |
| Map style | `/styles/v1/mapstrix/mapstrix-light` or `mapstrix-dark` |

Every request needs `access_token=pk.…` in the query. The API does not read an `Authorization` header.

## What to get right

- **Coordinates are longitude first.** UK longitudes are about -8 to 2, latitudes 50 to 61.
- **UK only, no live traffic.** `driving-traffic` is accepted and is the same as `driving`. A point outside the UK gives HTTP `200` with `code` `NoSegment` or `NoRoute`: check `code`, not only the status.
- **Limits**: Directions takes 100 coordinates; Matrix and Optimization take 10.
- **Billing**: each Matrix pair counts as one Directions request, so send `sources` and `destinations`. A map load is counted for each style request, not for each tile.
- **429** means a rate limit, a used-up allowance or the account's own spending cap. The message says which. Don't retry in a loop.
- **Search as you type**: wait about 250 ms after the last key. Every request counts.
- **Tokens are public** (`pk.`). For a website, limit the token to its domains in the portal. For apps and servers use another token: the limit would block them. Keep tokens in environment variables.
- **Not available**: isochrones, map matching, static images, satellite, tilequery, Geocoding v6 and Search Box. Don't invent endpoints for them.

## Web maps

There is no Mapstrix web SDK. Use `maplibre-gl` and give it the style URL. Don't use Mapbox GL JS v2 or later.

```js
import maplibregl from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';

const map = new maplibregl.Map({
  container: 'map',
  style: `https://api.mapstrix.com/styles/v1/mapstrix/mapstrix-light?access_token=${token}`,
  center: [-0.1276, 51.5072],
  zoom: 12,
});
```

- The container needs a height. Without one the map is invisible.
- Create one map per page view and call `map.remove()` when the component goes away. In React, do both in an effect: a new map on every render also counts as a new map load.
- Add sources and layers after the `load` event. They are lost after `setStyle`, so add them again.
- To draw a route, request `geometries=geojson&overview=full` and pass `routes[0].geometry` to a GeoJSON source.
- Never remove or hide the attribution control: the map data licence requires the credit.

## Look things up

Every documentation page is also Markdown: add `.md` to its address. Start from <https://mapstrix.com/llms.txt>, or use the `search_docs` and `read_doc` tools of the Mapstrix MCP server. References:

- <https://mapstrix.com/docs/api/directions.md>
- <https://mapstrix.com/docs/api/matrix.md>
- <https://mapstrix.com/docs/api/optimization.md>
- <https://mapstrix.com/docs/api/geocoding.md>
- <https://mapstrix.com/docs/web.md>
