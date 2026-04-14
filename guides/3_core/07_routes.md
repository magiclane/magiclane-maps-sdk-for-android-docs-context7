---
description: Documentation for Routes
title: Routes
---

# Routes

A Route usually represents a navigable path between two or more landmarks (waypoints). It includes data such as distance, estimated time, and navigation instructions.

Routes can be computed in different ways:

- Based on 2 or more intermediary landmarks (waypoints) - route is navigable.

- Over-track routes (based on a predefined `path`, which could come from a GPX file but is not limited to this) are navigable.

- Route ranges: These routes are **not** navigable and do not have segments or instructions.

A navigable route consists of one or more segments. Each segment represents the portion of the route between two consecutive waypoints and includes its own set of route instructions.

## Instantiating Routes

Routes cannot be instantiated directly. Instead, they must be computed based on a predefined list of landmarks. For detailed guidance on how to calculate routes, refer to the [Getting Started with Routing Guide](/guides/routing/get-started-routing).

Calculating a route does not automatically display it on the map. Refer to the [Display markers guide](/guides/maps/display-map-items/display-markers) for detailed instructions on how to display one or more routes.

## Route specializations

There are 2 special types of routes:

1. **Normal Routes** - Standard routes computed for typical navigation scenarios.

2. **Public Transport (PT) Routes** - Routes calculated using a public transport mode, including additional details such as service frequency, ticket purchase information, and other transit-specific data.

### Specific Classes

Each route type is associated with specific classes that offer functionality suited to its requirements:

| **Route Type**            | **Route Class** | **Segment Class**      | **Instruction Class**     |
|---------------------------|-----------------|------------------------|---------------------------|
| Normal Route              | `Route`         | `RouteSegment`         | `RouteInstruction`        |
| Public Transport Route    | `PTRoute`       | `PTRouteSegment`       | `PTRouteInstruction`      |

## Route structure

<table>
  <tr>
    <th>Field</th>
    <th>Type</th>
    <th>Explanation</th>
  </tr>
  <tbody>
    <tr>
      <td>`dominantRoads`</td>
      <td>ArrayList\<String\>?</td>
      <td>Dominant road names. If a road has multiple names, they will be presented as "name1 / name2 / ... / namex".</td>
    </tr>
    <tr>
      <td>`extraInfo`</td>
      <td>`ParameterList?`</td>
      <td>Direct access to the extra info attached to this route.</td>
    </tr>
    <tr>
      <td>`preferences`</td>
      <td>`RoutePreferences?`</td>
      <td>Route preferences.</td>
    </tr>
    <tr>
      <td>`routeListener`</td>
      <td>`IRouteListener?`</td>
      <td>Route-related events listener.</td>
    </tr>
    <tr>
      <td>`segments`</td>
      <td>`ArrayList<RouteSegment>?`</td>
      <td>Route segments.</td>
    </tr>
    <tr>
      <td>`status`</td>
      <td>`ERouteStatus`</td>
      <td>Route status.</td>
    </tr>
    <tr>
      <td>`summary`</td>
      <td>String?</td>
      <td>Summary of the route segment.</td>
    </tr>
    <tr>
      <td>`hasTollRoads()`</td>
      <td>Boolean</td>
      <td>Returns true if the route contains toll roads.</td>
    </tr>
    <tr>
      <td>`hasIncursCosts()`</td>
      <td>Boolean</td>
      <td>Checks if traveling the route or route segment incurs cost to the user.</td>
    </tr>
    <tr>
      <td>`hasFerryConnections()`</td>
      <td>Boolean</td>
      <td>Returns true if the route contains ferry connections.</td>
    </tr>
    <tr>
      <td>`isPTRoute()`</td>
      <td>Boolean</td>
      <td>Returns true if the route is a Public Transport route.</td>
    </tr>
    <tr>
      <td>`toPTRoute()`</td>
      <td>`PTRoute?`</td>
      <td>Convert route to a Public Transport route.</td>
    </tr>
    <tr>
      <td>`getTimeDistance(activePart = true)`</td>
      <td>`TimeDistance?`</td>
      <td>If activePart is true, returns only the active part of the route metrics; if false, returns whole route metrics.</td>
    </tr>
    <tr>
      <td>`getCoordinateOnRoute(distance : Int)`</td>
      <td>`Coordinates?`</td>
      <td>Gets a coordinate on the route at the given distance.</td>
    </tr>
    <tr>
      <td>`getDistanceOnRoute(coordinates :Coordinates, activePart : Boolean)`</td>
      <td>Int</td>
      <td>Gets route distance from departure at the given coordinate.</td>
    </tr>
    <tr>
      <td>`getClosestSegment(coordinates :Coordinates)`</td>
      <td>Int</td>
      <td>Gets the index of the closest route segment to the given coordinates.</td>
    </tr>
    <tr>
      <td>`getPath()`</td>
      <td>`Path?`</td>
      <td>Builds a path from the route start to the end segment.</td>
    </tr>
    <tr>
      <td>`getTimeDistanceCoordinates(start : Int, step : Int, end : Int, stepType : Boolean)`</td>
      <td>`TimeDistanceCoordinateList?`</td>
      <td>Builds a list of timestamp coordinates from a route.</td>
    </tr>
  </tbody>
</table>

## Route segment structure

A route segment represents the portion of a route between two consecutive waypoints. For public transport routes, segments are further categorized as either pedestrian sections or public transit sections, depending on the mode of travel within that segment.

<table>
    <thead>
        <tr>
            <th>Method</th>
            <th>Return Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>`geographicArea`</td>
            <td>RectangleGeographicArea?</td>
            <td>Geographic area of the route. The geographic area is the smallest rectangle that can be drawn around the route.</td>
        </tr>
        <tr>
            <td>`instructions`</td>
            <td>`ArrayList<RouteInstruction>?`</td>
            <td>Get route instructions list.</td>
        </tr>
        <tr>
            <td>`summary`</td>
            <td>String?</td>
            <td>Summary of the route segment.</td>
        </tr>
        <tr>
            <td>`timeDistance`</td>
            <td>`TimeDistance?`</td>
            <td>Length in meters and estimated travel time in seconds for the route / route segment.</td>
        </tr>
        <tr>
            <td>`waypoints`</td>
            <td>`LandmarkList?`</td>
            <td>List of waypoints. The waypoints are ordered like: departure, first waypoint, ..., destination. Only the route can have intermediate waypoints. The segments have only departure and destination.</td>
        </tr>
        <tr>
            <td>`hasIncursCosts()`</td>
            <td>Boolean</td>
            <td>Method to check if traveling the route or route segment incurs cost to the user.</td>
        </tr>
        <tr>
            <td>`isCommon()`</td>
            <td>Boolean</td>
            <td>Check if this segment is of common type.</td>
        </tr>
        <tr>
            <td>`isPublicTransportSegment()`</td>
            <td>Boolean</td>
            <td>Check if this segment is public transport type.</td>
        </tr>
        <tr>
            <td>`toPTRouteSegment()`</td>
            <td>`PTRouteSegment?`</td>
            <td>Convert to a PTRouteSegment.</td>
        </tr>
    </tbody>
</table>

## Route instruction structure

A `RouteInstruction` provides detailed guidance for navigation, offering various methods to retrieve specific information about each maneuver the user needs to make, such as coordinates, turn directions, distances and time to next waypoints.

<table>
    <thead>
        <tr>
            <th>Method</th>
            <th>Return Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>`countryCodeISO`</td>
            <td>String?</td>
            <td>Country code in ISO format.</td>
        </tr>
        <tr>
            <td>`coordinates`</td>
            <td>`Coordinates?`</td>
            <td>Coordinates of the instruction.</td>
        </tr>
        <tr>
            <td>`turnDetails`</td>
            <td>`TurnDetails?`</td>
            <td>Turn details.</td>
        </tr>
        <tr>
            <td>`turnInstruction`</td>
            <td>String?</td>
            <td>Turn instruction text.</td>
        </tr>
        <tr>
            <td>`turnImage`</td>
            <td>`Image?`</td>
            <td>The image for the turn. The API client should check if the image is valid.</td>
        </tr>
        <tr>
            <td>`followRoadInstruction`</td>
            <td>String?</td>
            <td>Follow road instruction text.</td>
        </tr>
        <tr>
            <td>`roadInfo`</td>
            <td>`ArrayList<RoadInfo>?`</td>
            <td>Road information list.</td>
        </tr>
        <tr>
            <td>`roadInfoImage`</td>
            <td>`RoadInfoImage?`</td>
            <td>Road info image.</td>
        </tr>
        <tr>
            <td>`signpostDetails`</td>
            <td>`SignpostDetails?`</td>
            <td>Signpost details.</td>
        </tr>
        <tr>
            <td>`signpostInstruction`</td>
            <td>String?</td>
            <td>Signpost instruction text.</td>
        </tr>
        <tr>
            <td>`realisticNextTurnImage`</td>
            <td>`AbstractGeometryImage?`</td>
            <td>Image for the realistic next turn. The API client should check if the image is valid.</td>
        </tr>
        <tr>
            <td>`timeDistanceToNextTurn`</td>
            <td>`TimeDistance?`</td>
            <td>Time/distance to next turn.</td>
        </tr>
        <tr>
            <td>`remainingTravelTimeDistance`</td>
            <td>`TimeDistance?`</td>
            <td>Remaining travel time/distance.</td>
        </tr>
        <tr>
            <td>`remainingTravelTimeDistanceToNextWaypoint`</td>
            <td>`TimeDistance?`</td>
            <td>Remaining time/distance to next waypoint.</td>
        </tr>
        <tr>
            <td>`traveledTimeDistance`</td>
            <td>`TimeDistance?`</td>
            <td>Traveled time/distance.</td>
        </tr>
        <tr>
            <td>`hasTurnInfo()`</td>
            <td>Boolean</td>
            <td>Check if turn information is available.</td>
        </tr>
        <tr>
            <td>`hasFollowRoadInfo()`</td>
            <td>Boolean</td>
            <td>Check if follow road information is available.</td>
        </tr>
        <tr>
            <td>`hasSignpostInfo()`</td>
            <td>Boolean</td>
            <td>Check if signpost information is available.</td>
        </tr>
        <tr>
            <td>`hasRoadInfo`</td>
            <td>Boolean</td>
            <td>Check if road information is available.</td>
        </tr>
        <tr>
            <td>`isFerry()`</td>
            <td>Boolean</td>
            <td>Check if this is a ferry.</td>
        </tr>
        <tr>
            <td>`isTollRoad()`</td>
            <td>Boolean</td>
            <td>Check if this is a toll road.</td>
        </tr>
        <tr>
            <td>`isCommon()`</td>
            <td>Boolean</td>
            <td>Check if this instruction is of common type.</td>
        </tr>
        <tr>
            <td>`toPTRouteInstruction()`</td>
            <td>`PTRouteInstruction?`</td>
            <td>Casts this Route instruction to a Public transport instruction.</td>
        </tr>
    </tbody>
</table>

## Other classes 

### Time distance

The TimeDistance class is used to get details about the time and distance to/from certain important points of interests.

The TimeDistance class differentiates between unrestricted and restricted road portions. Restricted segments refer to non-public roads, while unrestricted represent publicly accessible roads:

| Property/Method                                    | Type    | Explanation                                                                                    |
|----------------------------------------------------|---------|------------------------------------------------------------------------------------------------|
| `totalTime`                                        | `Int`   | Total time in seconds (sum of unrestricted and restricted times).                              |
| `restrictedTime`                                   | `Int`   | Restricted time in seconds.                                                                    |
| `restrictedBeginEndRatio`                          | `Double`| Ratio representing the division of restricted time/distance between the begin and the end.     |
| `restrictedDistance`                               | `Int`   | Restricted distance in meters.                                                                 |
| `restrictedDistanceAtBegin`                        | `Int`   | Restricted distance allocated to the beginning, based on the ratio.                           |
| `restrictedDistanceAtEnd`                          | `Int`   | Restricted distance allocated to the end, based on the ratio.                                 |
| `restrictedTimeAtBegin`                            | `Int`   | Restricted time allocated to the beginning, based on the ratio.                               |
| `restrictedTimeAtEnd`                              | `Int`   | Restricted time allocated to the end, based on the ratio.                                     |
| `totalDistance`                                    | `Int`   | Total distance in meters (sum of unrestricted and restricted distances).                      |
| `unrestrictedDistance`                             | `Int`   | Unrestricted distance in meters.                                                              |
| `hasRestrictedBeginEndDifferentiation()`           | `Boolean` | Indicates if the begin and end have differentiated restricted values based on the ratio.    |
| `assign(unrestrictedTimeS : Int, unrestrictedDistanceM : Int, restrictedTimeS : Int, restrictedDistanceM : Int, ndBeginEndRatio : Double)` | `Unit` | Assigns values to the TimeDistance object. |
| `isEmpty()`                                        | `Boolean` | Indicates whether the total time is zero.                                                   |

### Signpost details

Signposts near roadways typically indicate intersections and directions to various destinations. The SDK provides realistic renderings of these signposts, along with relevant supplementary information.

Below is an example of a rendered signpost details image:

The ``SignpostDetails`` class also provides properties such as:

| Property/Method       | Type                       | Description                                                                                |
|:---------------------:|:--------------------------:|:------------------------------------------------------------------------------------------:|
| `image`               | `SignpostImage?`           | Returns the signpost image representation.                                                 |
| `hasBackgroundColor()`| `Boolean`                  | Indicates whether the signpost has a background color.                                     |
| `backgroundColor`     | `Rgba?`                    | Retrieves the background color of the signpost.                                            |
| `hasBorderColor()`    | `Boolean`                  | Indicates whether the signpost has a border color.                                         |
| `borderColor`         | `Rgba?`                    | Retrieves the border color of the signpost.                                                |
| `hasTextColor()`      | `Boolean`                  | Indicates whether the signpost has a text color.                                           |
| `textColor`           | `Rgba?`                    | Retrieves the text color of the signpost.                                                  |
| `items`               | `ArrayList<SignpostItem>?` | Retrieves a list of `SignpostItem` elements associated with the signpost.                  |

#### Signpost item

Each ``SignpostItem`` has the following properties:

| Property/Method      | Type                          | Description                                                                              |
|:--------------------:|:-----------------------------:|:----------------------------------------------------------------------------------------:|
| `column`             | `Int`                         | Retrieves the one-based column of the item. Zero indicates not applicable.               |
| `connectionInfo`     | `SignpostConnectionInfo`      | Retrieves the connection type of the item (branch, towards, exit, invalid)               |
| `phoneme`            | `String`                      | Retrieves the phoneme assigned to the item if available, otherwise empty.                |
| `pictogramType`      | `SignpostPictogramType`       | Retrieves the pictogram type for the item (airport, busStation, parkingFacility, etc).   |
| `row`                | `Int`                         | Retrieves the one-based row of the item. Zero indicates not applicable.                  |
| `shieldType`         | `RoadShieldType`              | Retrieves the shield type for the item (county, state, federal, interstate, etc)         |
| `text`               | `String`                      | Retrieves the text assigned to the item, if available.                                   |
| `type`               | `SignpostItemType`            | Retrieves the type of the item (placeName, routeNumber, routeName, etc).                 |
| `hasAmbiguity()`     | `Boolean`                     | Indicates if the item has ambiguity. Avoid using such items for TTS.                     |
| `hasSameShieldLevel()` | `Boolean`                   | Indicates if the road code item has the same shield level as its road.                   |

### Turn Details

The ``TurnDetails`` class provides details such as:

| Property             | Type                          | Description                                                                              |
|:--------------------:|:-----------------------------:|:----------------------------------------------------------------------------------------:|
| `abstractGeometry`   | `AbstractGeometry?`           | Returns the abstract geometry representation of the turn.                                |
| `abstractGeometryImage` | `AbstractGeometryImage?`   | Returns the abstract geometry image for the turn.                                       |
| `event`              | `ETurnEvent`                  | Returns the turn event type.                                                            |
| `roundaboutExitNumber` | `Int`                       | Returns the exit number for roundabout turns.                                           |

#### Turn details abstract image vs. turn image:

The difference between images obtained via ``abstractGeometryImg`` (left) and ``turnImage`` (right) is shown below:

- **abstractGeometryImg**: Provides a detailed representation of the entire intersection, offering a comprehensive view of the turn geometry. This image can be customized, including options to adjust various colors for better visual alignment with the application's theme.

- **turnImage**: Delivers a simplified schematic of the upcoming turn, focusing solely on the essential turn direction. Unlike abstractGeometryImg, this method does not support customization.

Each image is assigned a unique identifier. You can use the ``uid`` getter of the images classes to retrieve this id and update the image in the UI only when the ID changes. This strategy can significantly enhance performance during navigation, especially in scenarios where frequent updates might otherwise impact efficiency.

#### Abstract geometry image customization

The ``AbstractGeometryImageRenderSettings`` allows for abstract geometry render settings customization, with the possibility of specifying the colors, improving the overall user experience:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val settings = AbstractGeometryImageRenderSettings().apply {
    activeInnerColor = Rgba.red()
    activeOuterColor = Rgba.green()
    inactiveInnerColor = Rgba.blue()
    inactiveOuterColor =Rgba.yellow()
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
AbstractGeometryImageRenderSettings settings = new AbstractGeometryImageRenderSettings();
settings.setActiveInnerColor(Rgba.red());
settings.setActiveOuterColor(Rgba.green());
settings.setInactiveInnerColor(Rgba.blue());
settings.setInactiveOuterColor(Rgba.yellow());
```

</TabItem>
</Tabs>

The render settings from above will create the following image when used:

#### Turn events

`ETurnEvent` is an enumeration that defines various types of turn events that can occur during navigation. These events help in providing accurate and context-aware navigation instructions to users. The different turn events are:

- **NotAvailable** - No turn information available

- **Straight** - Continue straight ahead

- **Right** - Turn right

- **Right1** - Turn right (variant 1)

- **Right2** - Turn right (variant 2)

- **Left** - Turn left

- **Left1** - Turn left (variant 1)

- **Left2** - Turn left (variant 2)

- **LightLeft** - Slight left turn

- **LightLeft1** - Slight left turn (variant 1)

- **LightLeft2** - Slight left turn (variant 2)

- **LightRight** - Slight right turn

- **LightRight1** - Slight right turn (variant 1)

- **LightRight2** - Slight right turn (variant 2)

- **SharpRight** - Sharp right turn

- **SharpRight1** - Sharp right turn (variant 1)

- **SharpRight2** - Sharp right turn (variant 2)

- **SharpLeft** - Sharp left turn

- **SharpLeft1** - Sharp left turn (variant 1)

- **SharpLeft2** - Sharp left turn (variant 2)

- **RoundaboutExitRight** - Exit roundabout to the right

- **Roundabout** - Enter roundabout

- **RoundRight** - Round right maneuver

- **RoundLeft** - Round left maneuver

- **ExitRight** - Exit to the right

- **ExitRight1** - Exit to the right (variant 1)

- **ExitRight2** - Exit to the right (variant 2)

- **InfoGeneric** - Generic information

- **DriveOn** - Continue driving

- **ExitNo** - No exit

- **ExitLeft** - Exit to the left

- **ExitLeft1** - Exit to the left (variant 1)

- **ExitLeft2** - Exit to the left (variant 2)

- **RoundaboutExitLeft** - Exit roundabout to the left

- **IntoRoundabout** - Enter into roundabout

- **StayOn** - Stay on current road

- **BoatFerry** - Take boat ferry

- **RailFerry** - Take rail ferry

- **InfoLane** - Lane information

- **InfoSign** - Sign information

- **LeftRight** - Left then right maneuver

- **RightLeft** - Right then left maneuver

- **KeepLeft** - Keep to the left

- **KeepRight** - Keep to the right

- **Start** - Start of route

- **Intermediate** - Intermediate waypoint

- **Stop** - End of route

## Change the language of the instructions

The texts used in route instructions and related classes follow the language set in the SDK. See [the internationalization guide](/guides/todo) for more details.
