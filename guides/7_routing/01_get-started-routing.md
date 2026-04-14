---
description: Documentation for Get Started Routing
title: Get Started Routing
---

# Get started with routing

Here's a quick overview of what you can do with routing:

- Calculate routes from a start point to a destination.

- Include intermediary waypoints for multi-stop routes.

- Compute range routes to determine areas reachable within a specific range.

- Plan routes over predefined tracks.

- Customize routes with preferences like route types, restrictions, and more.

- Retrieve maneuvers and turn-by-turn instructions.

- Access detailed route profiles for further analysis.

## Calculate routes

You can calculate a route with the code below. This route is navigable, which means that later it is possible to do a navigation/ simulation on it.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
// Define the departure landmark
val departureLandmark = Landmark().apply {
    coordinates = Coordinates(48.85682, 2.34375)
}

// Define the destination landmark
val destinationLandmark = Landmark().apply {
    coordinates = Coordinates(50.84644, 4.34587)
}

// Define the route preferences (all default)
val routePreferences = RoutePreferences()

// Create waypoints list
val waypoints = arrayListOf(departureLandmark, destinationLandmark)

// Create routing service
val routingService = RoutingService(
    preferences = routePreferences,
    onCompleted = { routes, errorCode, hint ->
        if (errorCode == GemError.Success) {
            Log.d("Routing", "Number of routes: ${routes.size}")
        } else if (errorCode == GemError.Cancel) {
            Log.d("Routing", "Route computation canceled")
        } else {
            Log.e("Routing", "Error: $errorCode")
        }
    }
)

// Calculate the route
val result = routingService.calculateRoute(waypoints)
```

</TabItem>
<TabItem value="java" label="Java">
```java
// Define the departure landmark
Landmark departureLandmark = new Landmark();
departureLandmark.setCoordinates(new Coordinates(48.85682, 2.34375));

// Define the destination landmark
Landmark destinationLandmark = new Landmark();
destinationLandmark.setCoordinates(new Coordinates(50.84644, 4.34587));

// Define the route preferences (all default)
RoutePreferences routePreferences = new RoutePreferences();

// Create waypoints list
ArrayList<Landmark> waypoints = new ArrayList<>();
waypoints.add(departureLandmark);
waypoints.add(destinationLandmark);

// Create routing service
RoutingService routingService = new RoutingService(
    routePreferences,
    (routes, errorCode, hint) -> {
        if (errorCode == GemError.Success) {
            Log.d("Routing", "Number of routes: " + routes.size());
        } else if (errorCode == GemError.Cancel) {
            Log.d("Routing", "Route computation canceled");
        } else {
            Log.e("Routing", "Error: " + errorCode);
        }
    }
);

// Calculate the route
int result = routingService.calculateRoute(waypoints);
```

</TabItem>
</Tabs>

The `RoutingService.calculateRoute` method returns an `Int` status code. When the computation fails to initiate, the `onCompleted` callback will be triggered with the appropriate error code. You can call `RoutingService.cancelRoute()` to cancel an ongoing route calculation.

The `errorCode` provided by the callback function can have the following values:
<table>
<tr>
<th>Value</th>
<th>Significance</th>
</tr>
<tr>
<td>`GemError.Success`</td>
<td>successfully completed</td>
</tr>
<tr>
<td>`GemError.Cancel`</td>
<td>cancelled by the user</td>
</tr>
<tr>
<td>`GemError.WaypointAccess`</td>
<td>couldn't be found with the current preferences</td>
</tr>
<tr>
<td>`GemError.ConnectionRequired`</td>
<td>if allowOnlineCalculation = false in the routing preferences and the calculation can't be done on the client side due to missing data</td>
</tr>
<tr>
<td>`GemError.Expired`</td>
<td>calculation can't be done on client side due to missing necessary data and the client world map data version is no longer supported by the online routing service</td>
</tr>
<tr>
<td>`GemError.RouteTooLong`</td>
<td>routing was executed on the online service and the operation took too much time to complete (usually more than 1 min, depending on the server overload state)</td>
</tr>
<tr>
<td>`GemError.Invalidated`</td>
<td>the offline map data changed ( offline map downloaded, erased, updated ) during the calculation</td>
</tr>
<tr>
<td>`GemError.NoMemory`</td>
<td>routing engine couldn't allocate the necessary memory for the calculation</td>
</tr>
</table>

The previous example shows how to define your start and end points, set route preferences, and handle the callback for results. If needed, you can cancel the ongoing computation:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
routingService.cancelRoute()
```

</TabItem>
<TabItem value="java" label="Java">
```java
routingService.cancelRoute();
```

</TabItem>
</Tabs>

When the route is canceled, the callback will return `errorCode` = `GemError.Cancel`.

## Get ETA and traffic information

Once the route is computed, you can retrieve additional details like the estimated time of arrival (ETA) and traffic information. Here's how you can access these:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val td = route.getTimeDistance(activePart = false)

val totalDistance = td?.totalDistance
// same with:
//val totalDistance = (td?.unrestrictedDistance ?: 0) + (td?.restrictedDistance ?: 0)

val totalDuration = td?.totalTime
// same with:
//val totalDuration = (td?.unrestrictedTime ?: 0) + (td?.restrictedTime ?: 0)

// by default activePart = true
val remainTd = route.getTimeDistance(activePart = true)

val totalRemainDistance = remainTd?.totalDistance
val totalRemainDuration = remainTd?.totalTime
```

</TabItem>
<TabItem value="java" label="Java">
```java
TimeDistance td = route.getTimeDistance(false);

Integer totalDistance = td != null ? td.getTotalDistance() : null;
// same with:
//int totalDistance = (td != null ? td.getUnrestrictedDistance() : 0) + (td != null ? td.getRestrictedDistance() : 0);

Integer totalDuration = td != null ? td.getTotalTime() : null;
// same with:
//int totalDuration = (td != null ? td.getUnrestrictedTime() : 0) + (td != null ? td.getRestrictedTime() : 0);

// by default activePart = true
TimeDistance remainTd = route.getTimeDistance(true);

Integer totalRemainDistance = remainTd != null ? remainTd.getTotalDistance() : null;
Integer totalRemainDuration = remainTd != null ? remainTd.getTotalTime() : null;
```

</TabItem>
</Tabs>

By using the method `Route.getTimeDistance` we can get the time and distance for a route. If the `activePart` parameter is `false`, it means the distance is computed for the entire route initially computed, otherwise it is computed only for the active part (the part still remaining to be navigated). The default value for this parameter is `true`.

In the example `unrestricted` means the part of the route that is on public property and `restricted` the part of the route that is on private property. Time is measured in seconds and distance in meters.

If you want to gather traffic details, you can do so like this:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val trafficEvents = route.trafficEvents

trafficEvents?.forEach { event ->
    val transportMode = event.affectedTransportMode
    val description = event.description
    val eventClass = event.eventClass
    val eventSeverity = event.eventSeverity
    val from = event.from
    val to = event.to
    val isRoadBlock = event.isRoadblock()
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
List<TrafficEvent> trafficEvents = route.getTrafficEvents();

if (trafficEvents != null) {
    for (TrafficEvent event : trafficEvents) {
        int transportMode = event.getAffectedTransportMode();
        String description = event.getDescription();
        int eventClass = event.getEventClass();
        int eventSeverity = event.getEventSeverity();
        Coordinates from = event.getFrom();
        Coordinates to = event.getTo();
        boolean isRoadBlock = event.isRoadblock();
    }
}
```

</TabItem>
</Tabs>

Check the [Traffic Events guide](/guides/core/traffic-events) for more details.

## Display routes on map

After calculating the routes, they are not automatically displayed on the map. To visualize and center the map on the route, refer to the [display routes on maps](/guides/maps/display-map-items/display-routes) related documentation. The Maps SDK for Android offers extensive customization options, allowing for flexible preferences to tailor the display to your needs.

## Get the Terrain Profile

When computing the route we can choose to also build the `TerrainProfile` for the route.

In order to do that `RoutePreferences` must specify we want to also generate the terrain profile:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val routePreferences = RoutePreferences().apply {
    //highlight-start
    buildTerrainProfile = true
    //highlight-end
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
RoutePreferences routePreferences = new RoutePreferences();
//highlight-start
routePreferences.setBuildTerrainProfile(true);
//highlight-end
```

</TabItem>
</Tabs>

Setting the `buildTerrainProfile` property to `true` in the preferences used within `calculateRoute` is mandatory for getting route terrain profile data.

Later, use the profile for elevation data or other terrain-related details:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val terrainProfile = route.terrainProfile

terrainProfile?.let { profile ->
    val minElevation = profile.minElevation
    val maxElevation = profile.maxElevation
    val minElevDist = profile.minElevationDistance
    val maxElevDist = profile.maxElevationDistance
    val totalUp = profile.totalUp
    val totalDown = profile.totalDown

    // elevation at 100m from the route start
    val elevation = profile.getElevation(100)

    profile.roadTypeSections?.forEach { section ->
        val roadType = section.type
        val startDistance = section.startDistanceM
    }

    profile.surfaceSections?.forEach { section ->
        val surfaceType = section.type
        val startDistance = section.startDistanceM
    }

    profile.climbSections?.forEach { section ->
        val grade = section.grade
        val slope = section.slope
        val startDistanceM = section.startDistanceM
        val endDistanceM = section.endDistanceM
    }

    val categs = arrayListOf(-16f, -10f, -7f, -4f, -1f, 1f, 4f, 7f, 10f, 16f)

    val steepSections = profile.getSteepSections(categs)
    steepSections?.forEach { section ->
        val categ = section.category
        val startDistanceM = section.startDistanceM
    }
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
TerrainProfile terrainProfile = route.getTerrainProfile();

if (terrainProfile != null) {
    int minElevation = terrainProfile.getMinElevation();
    int maxElevation = terrainProfile.getMaxElevation();
    int minElevDist = terrainProfile.getMinElevationDistance();
    int maxElevDist = terrainProfile.getMaxElevationDistance();
    int totalUp = terrainProfile.getTotalUp();
    int totalDown = terrainProfile.getTotalDown();

    // elevation at 100m from the route start
    int elevation = terrainProfile.getElevation(100);

    List<RoadTypeSection> roadTypeSections = terrainProfile.getRoadTypeSections();
    if (roadTypeSections != null) {
        for (RoadTypeSection section : roadTypeSections) {
            int roadType = section.getType();
            int startDistance = section.getStartDistanceM();
        }
    }

    List<SurfaceSection> surfaceSections = terrainProfile.getSurfaceSections();
    if (surfaceSections != null) {
        for (SurfaceSection section : surfaceSections) {
            int surfaceType = section.getType();
            int startDistance = section.getStartDistanceM();
        }
    }

    List<ClimbSection> climbSections = terrainProfile.getClimbSections();
    if (climbSections != null) {
        for (ClimbSection section : climbSections) {
            int grade = section.getGrade();
            float slope = section.getSlope();
            int startDistanceM = section.getStartDistanceM();
            int endDistanceM = section.getEndDistanceM();
        }
    }

    ArrayList<Float> categs = new ArrayList<>(Arrays.asList(-16f, -10f, -7f, -4f, -1f, 1f, 4f, 7f, 10f, 16f));

    List<SteepSection> steepSections = terrainProfile.getSteepSections(categs);
    if (steepSections != null) {
        for (SteepSection section : steepSections) {
            int categ = section.getCategory();
            int startDistanceM = section.getStartDistanceM();
        }
    }
}
```

</TabItem>
</Tabs>

`ERoadType` possible values are: Motorways, StateRoad, Road, Street, Cycleway, Path, SingleTrack.

`ESurfaceType` possible values are: Asphalt, Paved, Unpaved, Unknown.

## Get the route segments and instructions

Once a route has been successfully computed, you can retrieve a detailed list of its `segments`. Each segment represents the portion of the route between two consecutive waypoints and includes its own set of `route instructions`.

For instance, if a route is computed with five waypoints, it will consist of four segments, each with distinct instructions.

In the case of public transit routes, segments can represent either pedestrian paths or public transit sections.

Here's an example of how to access and use this information, focusing on some key `RouteInstruction` properties:

<table>
  <tr>
    <th>Field</th>
    <th>Type</th>
    <th>Explanation</th>
  </tr>
  <tr>
    <td>traveledTimeDistance</td>
    <td>TimeDistance?</td>
    <td>Time and distance from the beginning of the route.</td>
  </tr>
  <tr>
    <td>remainingTravelTimeDistance</td>
    <td>TimeDistance?</td>
    <td>Time and distance to the end of the route.</td>
  </tr>
    <tr>
    <td>coordinates</td>
    <td>Coordinates?</td>
    <td>The coordinates indicating the location of the instruction.</td>
  </tr>
  <tr>
    <td>remainingTravelTimeDistanceToNextWaypoint</td>
    <td>TimeDistance?</td>
    <td>Time and distance until the next waypoint.</td>
  </tr>
  <tr>
    <td>timeDistanceToNextTurn</td>
    <td>TimeDistance?</td>
    <td>Time and distance until the next instruction.</td>
  </tr>
  <tr>
    <td>turnDetails</td>
    <td>TurnDetails?</td>
    <td>Get full details for the turn.</td>
  </tr>
  <tr>
    <td>turnInstruction</td>
    <td>String?</td>
    <td>Get textual description for the turn.</td>
  </tr>
  <tr>
    <td>roadInfo</td>
    <td>ArrayList&lt;RoadInfo&gt;?</td>
    <td>Get road information.</td>
  </tr>
  <tr>
    <td>hasRoadInfo</td>
    <td>Boolean</td>
    <td>Check if road information is available.</td>
  </tr>
  <tr>
    <td>followRoadInstruction</td>
    <td>String?</td>
    <td>Get textual description for the follow road information.</td>
  </tr>
  <tr>
    <td>hasFollowRoadInfo</td>
    <td>Boolean</td>
    <td>Check if follow road information is available.</td>
  </tr>
  <tr>
    <td>countryCodeISO</td>
    <td>String?</td>
    <td>Get ISO 3166-1 alpha-3 country code for the navigation instruction.</td>
  </tr>
  <tr>
    <td>hasSignpostInfo</td>
    <td>Boolean</td>
    <td>Check if signpost information is available.</td>
  </tr>
  <tr>
    <td>signpostInstruction</td>
    <td>String?</td>
    <td>Get textual description for the signpost information.</td>
  </tr>
    <tr>
    <td>signpostDetails</td>
    <td>SignpostDetails?</td>
    <td>Get extended signpost details.</td>
  </tr>
  <tr>
    <td>hasTurnInfo</td>
    <td>Boolean</td>
    <td>Check if turn information is available.</td>
  </tr>
  <tr>
    <td>turnImage</td>
    <td>Image?</td>
    <td>Get turn image. The user is responsible to check if the image is valid.</td>
  </tr>
  <tr>
    <td>realisticNextTurnImage</td>
    <td>AbstractGeometryImage?</td>
    <td>Get customizable image for the realistic turn information. The user is responsible to check if the image is valid.</td>
  </tr>
      <tr>
    <td>roadInfoImage</td>
    <td>RoadInfoImage?</td>
    <td>Get customizable road image. The user is responsible to check if the image is valid.</td>
  </tr>
  <tr>
    <td>isFerry</td>
    <td>Boolean</td>
    <td>Returns true if the route instruction is a ferry.</td>
  </tr>
  <tr>
    <td>isTollRoad</td>
    <td>Boolean</td>
    <td>Returns true if the route instruction is a toll road.</td>
  </tr>
  <tr>
    <td>isCommon</td>
    <td>Boolean</td>
    <td>Check if this instruction is of common type.</td>
  </tr>
</table>

Data from the instruction list above is obtained via the following properties of `RouteInstruction`:

-  `turnInstruction` : Bear left onto A 5.

-  `followRoadInstruction` : Follow A 5 for 132m.

-  `traveledTimeDistance?.totalDistance` : 6.2km. (after formatting to km)

-  `turnDetails?.abstractGeometryImage?.asBitmap()` : Instruction image or null when image is invalid.
