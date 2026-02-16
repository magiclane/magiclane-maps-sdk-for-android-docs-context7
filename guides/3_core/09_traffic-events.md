---
description: Documentation for Traffic Events
title: Traffic Events
---

# Traffic Events

The Maps SDK for Android provides real-time information about traffic events, such as delays, which can occur in various forms.

When enabled and supported by the applied map style, traffic events are visually represented on the map as red overlays on affected road segments.

Based on the source of the event:

- Most traffic events are provided by the Magic Lane servers if online and provide up-to-date traffic data

- The user can add custom user-defined roadblocks in order to blacklist certain road segments or areas.

Based on the impact zone:

- The traffic event can be a path-based traffic area, following the shape of a road.

- The traffic event can be an area-based traffic area, including a larger geographic area.

The central class for handling both traffic events and roadblocks is `TrafficEvent`. Instances of this class can be obtained either through user interaction with the map (e.g., selecting a road segment) or as part of user-defined roadblock operations.
For route-specific traffic data, the SDK provides the `RouteTrafficEvent` class, which extends `TrafficEvent` by including detailed information relevant to a specific route. These events are provided by the route.

Traffic events, including delays and user-defined roadblocks, are fully integrated into the routing and navigation logic. This ensures that calculated routes dynamically account for traffic conditions and any restricted segments.

## TrafficEvent structure

The `TrafficEvent` class has the following structure:

| Member                     | Type                         | Description |
|----------------------------|------------------------------|-------------|
| `isRoadblock()`            | Boolean                      | Returns `true` if the event represents a roadblock. |
| `delay`                    | Int                          | Estimated delay in seconds caused by the traffic event. For roadblocks it returns `-1`. |
| `length`                   | Int                          | Length in meters of the road segment affected by the traffic event. |
| `referencePoint`           | `Coordinates?`               | The central coordinate for the event. Returns `null` if not available. |
| `boundingBox`              | `RectangleGeographicArea?`   | Geographical bounding box surrounding the event. |
| `description`              | `String?`                    | Human-readable description of the traffic event. |
| `eventClass`               | `ETrafficEventClass`         | Classification of the traffic event. |
| `eventSeverity`            | `ETrafficEventSeverity`      | Severity level of the event. |
| `image`                    | `Image?`                     | Image of the traffic event. Returns `null` if not available. |
| `previewUrl`               | `String?`                    | Returns a URL to preview the traffic event. Returns `null` if not available. |
| `isUserRoadblock()`        | `Boolean`                    | Returns `true` if the event is a user-defined roadblock. |
| `affectedTransportMode`    | Int                         | Returns all transport modes affected by the event as a bitmask. |
| `startTime`                | `Time?`                      | UTC start time of the traffic event, if available. |
| `endTime`                  | `Time?`                      | UTC end time of the traffic event, if available. |
| `hasOppositeSibling()`     | `Boolean`                    | Returns `true` if a sibling event exists in the opposite direction. Relevant for path-based events. |

## RouteTrafficEvent structure

The `RouteTrafficEvent` class extends `TrafficEvent` with the following members:

| Member                      | Type                                | Description |
|-----------------------------|-------------------------------------|-------------|
| `distanceToDestination`     | Int                               | Distance in meters from starting point on current route of the traffic event to the destination. |
| `from`                      | `Coordinates?`                      | Route traffic event start point. |
| `to`                        | `Coordinates?`                      | Route traffic event end point. |
| `fromLandmark`              | `Pair<Landmark,Boolean>?`          | Traffic event start point as landmark and a flag indicating if data is cached locally. |
| `toLandmark`                | `Pair<Landmark,Boolean>?`          | Traffic event end point as landmark and a flag indicating if data is cached locally. |
| `asyncUpdateToFromData()`   | Unit                              | Updates the `from` and `to` landmarks' address and description info from the server. |
| `cancelUpdate()`            | Unit                              | Cancels the pending async update request for landmark data. |

## Usage

- Used to provide traffic information about a route. See the [Get ETA and Traffic information guide](/guides/routing/get-started-routing#get-eta-and-traffic-information) for more details.

- Used to implement user-defined roadblocks. See the [Get ETA and Traffic information guide](/guides/routing/get-started-routing#get-eta-and-traffic-information) for more details.

## Traffic Event Classes and Severities

Traffic events provide insights into road conditions, delays, closures, and more. 

Some events provided by the `ETrafficEventClass` are: 

- TrafficRestrictions

- Roadworks

- Parking

- Delays

- Accidents

- RoadConditions

`ETrafficEventSeverity` possible values are:

- Stationary

- Queuing

- SlowTraffic

- PossibleDelay

- Unknown
