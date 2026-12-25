# HomeRadius Android starter

This is the first native Android build of HomeRadius. It includes:
- Native Android app (Kotlin)
- Google Maps map view
- Tap/long-press to place a start pin; drag the marker to fine-tune it
- 15 / 30 / 45 / 60 minute drive-time selector (45 minutes selected by default)
- Typical-driving-time contour from Mapbox Isochrone API (`mapbox/driving`)
- A clear status that distinguishes the working map-area feature from listings that are not yet connected

## Important: this is an early working foundation, not the finished listing aggregator

It does **not** yet show live homes for sale. Listing data is not universally available for unrestricted reuse. MLS feeds require authorization/licensing, and national listing websites generally do not offer unrestricted public APIs. The next development step is to connect an authorized IDX/RESO feed or a provider that grants display rights for the intended coverage area.

## Required accounts / keys

1. Create a Google Cloud project, enable **Maps SDK for Android**, enable billing as required, and create an Android-restricted API key. Official setup: https://developers.google.com/maps/documentation/android-sdk/start
2. Create a Mapbox account and copy a public access token. The Isochrone API supports average-condition driving contours up to 60 minutes: https://docs.mapbox.com/api/navigation/isochrone/
3. Keep secrets out of source control. For a local build, add these to `~/.gradle/gradle.properties`:
   ```
   MAPBOX_TOKEN=pk.your_mapbox_public_token
MAPS_API_KEY=your_android_restricted_google_maps_key
   ```
4. Set `MAPS_API_KEY` in your local Gradle properties as shown above. The Gradle build injects it into the manifest; do not commit your real key to source control.

## Build and install

- Install the latest stable Android Studio.
- Open this folder as a project.
- Let Gradle sync.
- Connect the Galaxy S24+ with USB debugging enabled, or use Build > Build Bundle(s) / APK(s) > Build APK(s).
- The debug APK is normally created at `app/build/outputs/apk/debug/app-debug.apk`.

## Next milestone: live listings

We need a listing source with explicit mobile-app display rights for the areas you want. RESO itself is a data standard, not a listing-data provider. Contact the relevant MLS or an IDX/RESO data vendor and obtain credentials and permitted display rules. Once credentials and sample response are available, implement the secure server-side adapter, pagination, status filtering, listing deduplication, attribution, and property detail links. Do not put MLS credentials in the Android app.

## Technical notes

- `mapbox/driving` represents average driving conditions rather than live traffic.
- A drive-time contour is an approximate reachable region. The final inclusion test should calculate a route from the selected origin to each listing and keep properties whose route duration is within the selected threshold. This avoids treating every point inside a polygon as guaranteed to be within the time.
- Google Maps Platform and Mapbox usage may incur charges; review each provider's current pricing and terms before deployment.
