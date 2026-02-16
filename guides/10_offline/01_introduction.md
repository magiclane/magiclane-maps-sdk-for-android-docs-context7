---
description: Documentation for Introduction
title: Introduction
---

# Introduction

The Maps SDK for Android provides extensive offline functionality through its map download capabilities. Users can search for landmarks, calculate and navigate routes, and explore the map without requiring an active internet connection.

However, certain features, such as overlays, live traffic information and other online-dependent services, are unavailable in offline mode.

The SDK empowers users to download maps for entire countries or specific regions directly to their devices, enabling seamless offline access to essential features. Additionally, it allows users to update their downloaded maps, ensuring they always have access to the latest data and improvements for offline use.

The SDK provides automatic update capabilities for map data. New map versions are typically released every few weeks globally, providing regular enhancements and improvements.

Additionally, the SDK notifies developers about available updates, keeping them informed and in control. Developers can configure update preferences, such as restricting updates or downloads to Wi-Fi connections only, or permitting them over cellular data, offering flexibility based on user needs and network conditions.

## SDK Features available offline

### Core Entities

| Entity       | Offline Availability                                                                                                           |
|--------------|--------------------------------------------------------------------------------------------------------------------------------|
| [Base entities](/guides/core/base-entities) | Fully operational in offline use cases, as they do not require an active internet connection.                      |
| [Position](/guides/core/positions)          | Partially available. Raw position data is always accessible, but map-matched position data is only available if the relevant region has been previously downloaded or cached. |
| [Landmarks](/guides/core/landmarks)         | Fully available in offline mode.                                                                                     |
| [Markers](/guides/core/markers)             | Fully available in offline mode.                                                                                     |
| [Overlays](/guides/core/overlays)           | Not available in offline mode.                                                                                       |
| [Routes](/guides/core/routes)               | Partially available. The `trafficEvents` getter will return an empty list when there is no internet connection.       |
| [Navigation](/guides/core/navigation-instructions) | Fully available in offline mode if navigation is started on an offline-calculated route.                              |

Map tiles are automatically cached based on the user's location, camera position, and calculated routes to enhance performance and offline accessibility.

### MapView

The `MapView` methods function as expected in offline mode. However, methods that request data from regions that are not covered or cached will return empty results (e.g., an empty list or null, depending on the method). For instance, calling `MapView` methods with coordinates outside of covered areas will result in an empty list or null.

### Map Styling

Setting a new map style is supported in offline mode, provided the style has been downloaded beforehand. Note that styles containing extensive data, such as Satellite and Weather styles, may not display meaningful information when offline.

### Services

The following services are available offline only within downloaded map regions:

- `RoutingService`

- `SearchService`

- `GuidedAddressSearchService`

- `NavigationService`

- `LandmarkStoreService`

- `PositionService`

The remaining services such as `OverlayService` and `ContentStore` are **not supported** in offline mode.

Calling `SearchService.search` with queries outside of downloaded map regions will result in an error. Same goes for `RoutingService.calculateRoute`. Other services might return connection-related errors.

`AlarmService` has limited functionality during offline sessions, as overlay-related features are unavailable.

### SDK Settings

Most methods in `SdkSettings` function independently of the internet connection status, with the exception of authorization-related functionalities. Authorization with the API token **requires** an active internet connection. Consequently, you cannot authorize the Maps SDK for Android without being online.
