---
layout: legal
title: Asset Provenance Record
---

# Asset Provenance Record

[한국어 자산 출처 기록](https://chadaewoon.github.io/virtual-fpv-flight-connector/ASSET_PROVENANCE.html)

Release: VIRTUAL FPV FLIGHT CONNECTOR v0.48 public edition  
Record date: August 2, 2026

This document records the origin and rights review of visual assets included in the public repository.

## Orbital Earth start-screen background

- Format: JPEG embedded in the HTML as Base64
- Purpose: full start-screen background
- Project Operator's statement: generated specifically for the project through ChatGPT
- Visual review: no visible Google logo, Google Maps UI, map credit, or identifiable third-party mark
- Recordkeeping: retain the original generated file, creation date, and prompt or conversation record when available

Generation alone does not eliminate every third-party-rights risk. Retain evidence that no particular photograph, game, film, or brand asset was supplied for copying or requested to be closely imitated.

## Earth and FPV-aircraft icon

- Format: SVG embedded in the HTML
- Purpose: project title icon
- Composition: generic Earth and quadcopter silhouettes
- Review: no Google logo, Google Maps pin, DJI logo, or other specific manufacturer mark

## Official Google Maps attribution logo

- File: `assets/google-maps-attribution/GoogleMaps_Logo_WithDarkOutline_2x.png`
- Provider: Google
- Official source: [Google Maps attribution assets](https://developers.google.com/maps/documentation/tile/policies#display_google_maps_attribution)
- Purpose: required attribution for Google Maps Platform content on a busy map background
- Handling: used without modification at 18 px display height with clear space and accessible alternative text

The logo and Google marks are not licensed under the repository's MIT License.

## Map scenes

Google Photorealistic 3D Tiles are not stored as repository images. They are streamed at runtime from Google Maps Platform using the user's API key and remain subject to Google's terms and on-screen attribution requirements.

## Place names and coordinates

The built-in list of place names and latitude/longitude values is used only to specify launch points. The v0.48 public release does not query or reproduce Wikipedia, Wikimedia, OpenStreetMap, Nominatim, or Overpass place descriptions or databases.

### Coordinate verification record

The coordinates of the 25 built-in launch points were not obtained from Google Maps Platform API responses. They were chosen by the project from publicly available geographic facts. To document this, each point was compared against the coordinates published on Wikipedia.

- Reference: coordinates stated in the corresponding English Wikipedia article
- Method: converted to decimal degrees, deviation measured as great-circle distance
- Verified on: 8 August 2026

| # | Launch point | Program coordinates | Reference article | Deviation |
|---|---|---|---|---|
| 1 | New York · Manhattan | 40.7484, -73.9857 | Empire State Building | 52 m |
| 2 | Washington D.C. · Washington Monument | 38.8895, -77.0353 | Washington Monument | 7 m |
| 3 | Arizona · Grand Canyon | 36.0591, -112.1094 | Mather Point (South Rim) | 313 m |
| 4 | San Francisco · Golden Gate Bridge | 37.8199, -122.4783 | Golden Gate Bridge | 32 m |
| 5 | Las Vegas · The Strip | 36.1147, -115.1728 | Las Vegas Strip | 591 m |
| 6 | Rio de Janeiro · Christ the Redeemer | -22.9519, -43.2105 | Christ the Redeemer (statue) | 8 m |
| 7 | Paris · Eiffel Tower | 48.8584, 2.2945 | Eiffel Tower | 20 m |
| 8 | London · Big Ben / Westminster | 51.5007, -0.1246 | Big Ben (Elizabeth Tower) | 7 m |
| 9 | Rome · Colosseum | 41.8902, 12.4922 | Colosseum | 0 m |
| 10 | Barcelona · Sagrada Família | 41.4036, 2.1744 | Sagrada Família | 76 m |
| 11 | Prague · Prague Castle | 50.0909, 14.4005 | Prague Castle | 197 m |
| 12 | Salzburg · Hohensalzburg Fortress | 47.7952, 13.0477 | Hohensalzburg Fortress | 42 m |
| 13 | Berlin · Brandenburg Gate | 52.5163, 13.3777 | Brandenburg Gate | 0 m |
| 14 | Switzerland · Interlaken | 46.6863, 7.8632 | Interlaken | 5 m |
| 15 | Alps · Mont Blanc | 45.8326, 6.8652 | Mont Blanc | 0 m |
| 16 | Italy · Venice | 45.4342, 12.3388 | Piazza San Marco | 77 m |
| 17 | Athens · Parthenon | 37.9715, 23.7267 | Parthenon | 9 m |
| 18 | Tokyo · Tokyo Tower | 35.6586, 139.7454 | Tokyo Tower | 4 m |
| 19 | Tokyo · Shinjuku Station | 35.6900, 139.7003 | Shinjuku Station | 100 m |
| 20 | Japan · Mount Fuji | 35.3606, 138.7274 | Mount Fuji | 0 m |
| 21 | Osaka · Namba Station | 34.6663, 135.5001 | Ōsaka Namba Station | 126 m |
| 22 | Kyoto · Kyoto Station | 34.9858, 135.7588 | Kyoto Station | 24 m |
| 23 | Taipei · Taipei 101 | 25.0340, 121.5645 | Taipei 101 | 5 m |
| 24 | Hong Kong · Victoria Harbour | 22.2938, 114.1694 | Victoria Harbour | 428 m |
| 25 | Sydney · Sydney Opera House | -33.8568, 151.2153 | Sydney Opera House | 0 m |

Twenty of the 25 points agree within 100 m. The five points with larger deviations are not errors: each refers to an extended area or facility rather than a single structure, so the choice of representative point differs.

- Grand Canyon: the launch point is a South Rim viewpoint area, not the canyon as a whole
- Las Vegas Strip: a road segment roughly 6.8 km long
- Prague Castle: a castle complex about 570 m across
- Ōsaka Namba Station: a cluster of adjacent JR, Kintetsu, Hanshin, and subway stations
- Victoria Harbour: the full body of water between Hong Kong Island and Kowloon

For these points a location within the area was chosen for its suitability as a flight starting position. In no case was a Google place database consulted.

## Screenshots and preview clip

- Files: `media/start-screen.jpg`, five `media/flight-*.jpg` images, `media/preview.mp4`
- Author: captured by the Project Operator while running the v0.48 public release
- Capture date: 9 August 2026 (including `start-screen.jpg`)
- Purpose: introducing the program in the README and on the public site
- Handling: re-encoded for distribution size — images to 1600 px-wide JPEG, video to 1280 px-wide H.264. No screen content was cropped out or painted over.

These screens include Google Photorealistic 3D Tiles as background. The following applies.

- Google Maps, data-provider, and Cesium attributions visible on screen were not cropped, obscured, or covered.
- The purpose is to show the program in operation, not to extract or archive map tiles as image assets.
- No API key string is visible in any screen.

## Requirements for future assets

For every added image, audio file, video, font, icon, or 3D model, record the creator or provider, original URL or generation record, license and permitted uses, required attribution, repository filename, and review date.
