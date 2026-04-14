---
description: Documentation for Route Preferences
title: Route Preferences
---

# Handling RoutePreferences

Before computing a route, we need to specify some route options using the `RoutePreferences` class.

## Route Preferences structure

### Core Routing Properties

| Property                            | Type                     | Default Value                               | Explanation                                            |
|-------------------------------------|--------------------------|---------------------------------------------|--------------------------------------------------------|
| **Basic Route Configuration** | | | |
| routeType                           | ERouteType               | ERouteType.Fastest                          | Preferred route type (Fastest, Shortest, Economic, Scenic). |
| transportMode                       | ERouteTransportMode      | ERouteTransportMode.Car                     | Transport mode (Car, Lorry, Pedestrian, Bicycle, Public, SharedVehicles). |
| resultDetails                       | ERouteResultDetails      | ERouteResultDetails.Full                    | Level of details in the route result (Full, TimeDistance, Path). |
| alternativesSchema                  | ERouteAlternativesSchema | ERouteAlternativesSchema.Default            | Schema for alternative routes (Default, Never, Always). |
| pathAlgorithm                       | ERoutePathAlgorithm      | ERoutePathAlgorithm.MagicEarth              | Algorithm used for path calculation (MagicEarth, ExternalCh). |
| **Route Constraints** | | | |
| maximumDistanceConstraint           | Boolean                  | true                                        | Enables maximum distance constraints based on transport and result details. |
| alternativeRoutesBalancedSorting    | Boolean                  | true                                        | Balances sorting of alternative routes. |
| accurateTrackMatch                  | Boolean                  | true                                        | Enables accurate track matching for routes. |
| ignoreRestrictionsOverTrack         | Boolean                  | false                                       | Ignores map restrictions in route-over-track mode. |
| **Timing and Schedule** | | | |
| timestamp                           | Time?                    | null (automatic)                            | Custom timestamp for PT routes (departure/arrival time). |
| isAutomaticTimestamp()              | Boolean                  | true                                        | Returns if timestamp is set to automatic mode. |
| setIsAutomaticTimestamp()           | Function                 | -                                           | Sets timestamp to automatic mode for PT routes. |
| **Geofencing** | | | |
| avoidGeofenceAreas                  | ArrayList\<String>       | empty list                                  | List of geofence area IDs to avoid during routing. |
| stickInsideGeofenceAreas            | ArrayList\<String>       | empty list                                  | List of geofence area IDs to stay inside during routing. |

### Route Avoidance Options

| Property                            | Type                     | Default Value                               | Explanation                                            |
|-------------------------------------|--------------------------|---------------------------------------------|--------------------------------------------------------|
| avoidMotorways                      | Boolean                  | false                                       | Avoids motorways in the route. |
| avoidTollRoads                      | Boolean                  | false                                       | Avoids toll roads in the route. |
| avoidFerries                        | Boolean                  | false                                       | Avoids ferries in the route. |
| avoidUnpavedRoads                   | Boolean                  | false                                       | Avoids unpaved roads in the route. |
| avoidCarpoolLanes                   | Boolean                  | false                                       | Avoids carpool lanes. |
| avoidTurnAroundInstruction          | Boolean                  | false                                       | Avoids turn-around instructions during navigation. |
| avoidTraffic                        | ETrafficAvoidance        | ETrafficAvoidance.None                      | Traffic avoidance strategy (None, All, Roadblocks). |
| avoidBikingHillFactor               | Float                    | 0.5                                         | Factor to avoid biking hills (0.0-1.0). |

### Vehicle Profile Configuration

| Property                            | Type                     | Default Value                               | Explanation                                            |
|-------------------------------------|--------------------------|---------------------------------------------|--------------------------------------------------------|
| **Car Profile** | | | |
| carProfile                          | CarProfile?              | null                                        | Car-specific routing preferences (fuel type, mass, max speed). |
| **Truck Profile** | | | |
| truckProfile                        | TruckProfile?            | null                                        | Truck-specific routing preferences (dimensions, weight, axle load). |
| **Electric Vehicle Profile** | | | |
| evProfile                           | EVProfile?               | null                                        | Electric vehicle routing preferences (battery, charging, efficiency). |
| **Bike Profiles** | | | |
| bikeProfile                         | EBikeProfile             | EBikeProfile.Road                           | Selected bike profile (Road, Cross, City, Mountain). |
| eBikeProfile                        | ElectricBikeProfile?     | null                                        | Electric bike profile configuration. |
| defaultEBikeProfile                 | ElectricBikeProfile?     | null                                        | Default electric bike profile. |
| setBikeProfile()                    | Function                 | -                                           | Sets bike profile with optional electric bike configuration. |
| **Pedestrian Profile** | | | |
| pedestrianProfile                   | EPedestrianProfile       | EPedestrianProfile.Walk                     | Pedestrian profile (Walk, Hike). |

### Public Transport Options

| Property                            | Type                     | Default Value                               | Explanation                                            |
|-------------------------------------|--------------------------|---------------------------------------------|--------------------------------------------------------|
| algorithmType                       | EPTAlgorithmType         | EPTAlgorithmType.Departure                  | Algorithm type for PT routing (Departure, Arrival). |
| sortingStrategy                     | EPTSortingStrategy       | EPTSortingStrategy.BestTime                 | Strategy for sorting PT routes (BestTime, LeastWalk, LeastTransfers). |
| minimumTransferTimeInMinutes        | Int                      | 1                                           | Minimum transfer time in minutes. |
| maximumTransferTimeInMinutes        | Int                      | 300                                         | Maximum transfer time in minutes. |
| maximumWalkDistance                 | Int                      | 5000                                        | Maximum walking distance in meters. |
| routeTypePreferences                | Int                      | 0 (no preference)                           | PT route type preferences (bit flags for Bus, Underground, etc.). |
| useBikes                            | Boolean                  | false                                       | Enables use of bikes in PT routes. |
| useWheelchair                       | Boolean                  | false                                       | Enables wheelchair-friendly PT routes. |
| routeGroupIdsEarlierLater           | ArrayList\<Int>?         | null                                        | IDs for earlier/later route groups. |

### Route Enhancement Features

| Property                            | Type                     | Default Value                               | Explanation                                            |
|-------------------------------------|--------------------------|---------------------------------------------|--------------------------------------------------------|
| **Terrain Profile** | | | |
| buildTerrainProfile                 | Boolean                  | false                                       | Enables building of terrain profile. |
| setBuildTerrainProfile()            | Function                 | -                                           | Sets terrain profile build with optional minimum elevation variation. |
| **Route Connections** | | | |
| setBuildConnections()               | Function                 | -                                           | Enables building of route connections with max length. |
| getBuildConnections()               | Function                 | -                                           | Returns if route connections building is enabled. |
| getBuildConnectionsMaxLength()      | Function                 | -                                           | Returns maximum connection length in meters. |
| **Route Ranges (Isochrones)** | | | |
| routeRanges                         | ArrayList\<Int>?         | null                                        | Route ranges for isochrone calculation. |
| routeRangesQuality                  | Int                      | 100                                         | Quality level for route ranges (0-100). |
| setRouteRanges()                    | Function                 | -                                           | Sets route ranges with quality level. |
| **Departure Heading** | | | |
| departureHeading                    | Double                   | -1 (no heading)                             | Departure heading in degrees (0-360, -1 = no heading). |
| setDepartureHeading()               | Function                 | -                                           | Sets departure heading with accuracy. |

### Emergency Vehicle Options

| Property                            | Type                     | Default Value                               | Explanation                                            |
|-------------------------------------|--------------------------|---------------------------------------------|--------------------------------------------------------|
| emergencyVehicleMode                | Boolean                  | false                                       | Enables emergency vehicle mode (read-only). |
| setEmergencyVehicleMode()           | Function                 | -                                           | Sets emergency vehicle mode with extra freedom levels. |

### Read-Only Properties

| Property                            | Type                     | Default Value                               | Explanation                                            |
|-------------------------------------|--------------------------|---------------------------------------------|--------------------------------------------------------|
| routeResultType                     | ERouteResultType         | ERouteResultType.Path                       | Type of route result (Path, Range) - read-only. |

For **timestamp** usage with Public Transport routes, the SDK supports both automatic and manual timestamp setting. When `isAutomaticTimestamp()` returns true, the departure timestamp is set to the local time of the departing waypoint.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
// Set automatic timestamp (default behavior)
routePreferences.setIsAutomaticTimestamp()

// Set custom timestamp
val customTime = Time().apply {
    // Set your desired departure/arrival time
    setLocalTime() // or set specific time values
}
routePreferences.timestamp = customTime

// Check if automatic timestamp is enabled
val isAutomatic = routePreferences.isAutomaticTimestamp()
```

</TabItem>
<TabItem value="java" label="Java">
```java
// Set automatic timestamp (default behavior)
routePreferences.setIsAutomaticTimestamp();

// Set custom timestamp
Time customTime = new Time();
// Set your desired departure/arrival time
customTime.setLocalTime(); // or set specific time values
routePreferences.setTimestamp(customTime);

// Check if automatic timestamp is enabled
boolean isAutomatic = routePreferences.isAutomaticTimestamp();
```

</TabItem>
</Tabs>

### Basic Usage Example

A short example of how to configure basic route preferences for the fastest car route with terrain profile:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val routePreferences = RoutePreferences().apply {
    // Basic route configuration
    transportMode = ERouteTransportMode.Car
    routeType = ERouteType.Fastest
    resultDetails = ERouteResultDetails.Full

    // Enable terrain profile calculation
    setBuildTerrainProfile(true, 5.0f) // 5m minimum elevation variation

    // Avoid certain road types
    avoidMotorways = false
    avoidTollRoads = true
    avoidFerries = false

    // Set traffic avoidance
    avoidTraffic = ETrafficAvoidance.All
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
RoutePreferences routePreferences = new RoutePreferences();
// Basic route configuration
routePreferences.setTransportMode(ERouteTransportMode.Car);
routePreferences.setRouteType(ERouteType.Fastest);
routePreferences.setResultDetails(ERouteResultDetails.Full);

// Enable terrain profile calculation
routePreferences.setBuildTerrainProfile(true, 5.0f); // 5m minimum elevation variation

// Avoid certain road types
routePreferences.setAvoidMotorways(false);
routePreferences.setAvoidTollRoads(true);
routePreferences.setAvoidFerries(false);

// Set traffic avoidance
routePreferences.setAvoidTraffic(ETrafficAvoidance.All);
```

</TabItem>
</Tabs>

## Profiles structure

### Car Profile

The `CarProfile` class is responsible for defining car specific routing preferences.
The available options are presented in the following table:

| Member     | Type       | Default |                         Description                                                |
|------------|------------|----------------------------------|-----------------------------------------------------------|
| fuelType   | EFuelType  | EFuelType.Petrol                 | Engine fuel type                                          |
| mass       | Int        | 0 - not considered in routing.   | Vehicle mass in kg.                                       |
| maxSpeed   | Double     | 0.0 - not considered in routing. | Vehicle max speed in m/s.                                 |

`EFuelType` can have the following values: `Petrol`, `Diesel`, `LPG` (liquid petroleum gas), `Electric`.

By default, all fields except `fuelType` have default value 0, meaning they are not considered in the routing. `fuelType` by default is `EFuelType.Petrol`.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val carProfile = CarProfile(
    fuelType = EFuelType.Diesel,
    mass = 1500, // kg
    maxSpeed = 50.0 // m/s
)
```

</TabItem>
<TabItem value="java" label="Java">
```java
CarProfile carProfile = new CarProfile(
    EFuelType.Diesel,
    1500, // kg
    50.0  // m/s
);
```

</TabItem>
</Tabs>

### Truck Profile

The `TruckProfile` class is responsible for defining truck specific routing preferences.
The available options are presented in the following table:

| Member      | Type     | Default                        | Description                                               |
|--------------|----------|-------------------------------|-----------------------------------------------------------|
| axleLoad     | Int      | 0 - not considered in routing | Truck axle load in kg.                                    |
| height       | Int      | 0 - not considered in routing | Truck height in cm.                                       |
| length       | Int      | 0 - not considered in routing | Truck length in cm.                                       |
| mass         | Int      | 0 - not considered in routing | Vehicle mass in kg.                                       |
| maxSpeed     | Double   | 0.0 - not considered in routing | Vehicle max speed in m/s.                               |
| width        | Int      | 0 - not considered in routing | Truck width in cm.                                        |

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val truckProfile = TruckProfile(
    massKg = 3000,
    heightCm = 350,
    lengthCm = 1200,
    widthCm = 250,
    axleLoadKg = 11000,
    maxSpeedMs = 25.0
)
```

</TabItem>
<TabItem value="java" label="Java">
```java
TruckProfile truckProfile = new TruckProfile(
    3000,   // massKg
    350,    // heightCm
    1200,   // lengthCm
    250,    // widthCm
    11000,  // axleLoadKg
    25.0    // maxSpeedMs
);
```

</TabItem>
</Tabs>

### Electric Vehicle Profile

The `EVProfile` class is responsible for defining electric vehicle specific routing preferences.
The available options are presented in the following table:

| Member                | Type              | Default                      | Description                                                           |
|------------------------|-------------------|------------------------------|-----------------------------------------------------------------------|
| name                   | String?           | null                         | Car model name.                                                      |
| towbarPossible         | Int               | 0                            | Maximum weight available on vehicle towbar.                         |
| ports                  | Int               | 0                            | Supported charging ports (combination of EEVChargingConnector).     |
| departureSoc           | Float             | 0.0                          | Departure battery state of charge (0-1).                            |
| destinationSoc         | Float             | 0.0                          | Destination min battery state of charge (0-1).                      |
| chargerDestSoc         | Float             | 0.0                          | Charger destination min battery state of charge (0-1).              |
| chargerDepSoc          | Float             | 0.0                          | Charger departure max battery state of charge (0-1).                |
| chargerOverheadMins    | Int               | 0                            | Charger time overhead in minutes.                                    |
| batteryHealth          | Float             | 0.0                          | Battery health (0-1, where 1 is brand new).                         |
| batteryCapacity        | Int               | 0                            | Battery capacity in watt hours.                                      |
| vehicleRange           | Int               | 0                            | Vehicle range in meters.                                             |
| efficiency             | Int               | 0                            | Consumption in Wh/km.                                                |
| fastCharge             | Int               | 0                            | How many km charged in one hour (10-80 interval).                   |

### Electric Bike Profile

The `ElectricBikeProfile` class is responsible for defining electric bike specific routing preferences.
The available options are presented in the following table:

| Member                | Type              | Default                      | Description                                                           |
|------------------------|-------------------|------------------------------|-----------------------------------------------------------------------|
| type                   | EEBikeType        | EEBikeType.None              | E-bike type (None, Pedelec, PowerOnDemand).                         |
| bikeMass               | Float             | 0.0 - default value is used | Bike mass in kg.                                                     |
| bikerMass              | Float             | 0.0 - default value is used | Biker mass in kg.                                                    |
| auxConsumptionDay      | Float             | 0.0 - default value is used | Bike auxiliary power consumption during day in Watts.               |
| auxConsumptionNight    | Float             | 0.0 - default value is used | Bike auxiliary power consumption during night in Watts.             |
| refSpeed               | Float             | 0.0 - default value is used | Reference speed in m/s.                                             |
| ignoreLegalRestrictions| Boolean           | false                        | Ignore country-based legal restrictions related to e-bikes.          |

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val electricBikeProfile = ElectricBikeProfile(
    bikeType = EEBikeType.Pedelec,
    bikeMassKg = 25.0f,
    bikerMassKg = 70.0f,
    auxConsDayW = 10.0f,
    auxConsNightW = 15.0f
).apply {
    ignoreLegalRestrictions = false
}

// Set bike profile with electric bike configuration
routePreferences.setBikeProfile(EBikeProfile.City, electricBikeProfile)
```

</TabItem>
<TabItem value="java" label="Java">
```java
ElectricBikeProfile electricBikeProfile = new ElectricBikeProfile(
    EEBikeType.Pedelec,
    25.0f,  // bikeMassKg
    70.0f,  // bikerMassKg
    10.0f,  // auxConsDayW
    15.0f   // auxConsNightW
);
electricBikeProfile.setIgnoreLegalRestrictions(false);

// Set bike profile with electric bike configuration
routePreferences.setBikeProfile(EBikeProfile.City, electricBikeProfile);
```

</TabItem>
</Tabs>

## Computing truck routes

To compute routes for trucks we can write code like the following by initializing the `truckProfile` field of `RoutePreferences`:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
// Define the departure landmark
val departureLandmark = Landmark().apply {
    coordinates = Coordinates(48.87126, 2.33787)
}

// Define the destination landmark
val destinationLandmark = Landmark().apply {
    coordinates = Coordinates(51.4739, -0.0302)
}

// Create truck profile
val truckProfile = TruckProfile(
    massKg = 3000,      // kg
    heightCm = 180,     // cm
    lengthCm = 500,     // cm
    widthCm = 200,      // cm
    axleLoadKg = 1500,  // kg
    maxSpeedMs = 16.67  // m/s (60 km/h)
)

// Define the route preferences with truck profile and lorry transport mode
val routePreferences = RoutePreferences().apply {
    this.truckProfile = truckProfile
    transportMode = ERouteTransportMode.Lorry // <- This field is crucial
}

// Create waypoints list
val waypoints = arrayListOf(departureLandmark, destinationLandmark)

// Create routing service and calculate route
val routingService = RoutingService(
    preferences = routePreferences,
    onCompleted = { routes, errorCode, hint ->
        if (errorCode == GemError.Success) {
            // Handle successful route calculation
            println("Number of routes: ${routes.size}")
        } else {
            // Handle error
            println("Error calculating route: $errorCode - $hint")
        }
    }
)

val result = routingService.calculateRoute(waypoints)
```

</TabItem>
<TabItem value="java" label="Java">
```java
// Define the departure landmark
Landmark departureLandmark = new Landmark();
departureLandmark.setCoordinates(new Coordinates(48.87126, 2.33787));

// Define the destination landmark
Landmark destinationLandmark = new Landmark();
destinationLandmark.setCoordinates(new Coordinates(51.4739, -0.0302));

// Create truck profile
TruckProfile truckProfile = new TruckProfile(
    3000,   // massKg
    180,    // heightCm
    500,    // lengthCm
    200,    // widthCm
    1500,   // axleLoadKg
    16.67   // maxSpeedMs (60 km/h)
);

// Define the route preferences with truck profile and lorry transport mode
RoutePreferences routePreferences = new RoutePreferences();
routePreferences.setTruckProfile(truckProfile);
routePreferences.setTransportMode(ERouteTransportMode.Lorry); // <- This field is crucial

// Create waypoints list
ArrayList<Landmark> waypoints = new ArrayList<>();
waypoints.add(departureLandmark);
waypoints.add(destinationLandmark);

// Create routing service and calculate route
RoutingService routingService = new RoutingService(
    routePreferences,
    (routes, errorCode, hint) -> {
        if (errorCode == GemError.Success) {
            // Handle successful route calculation
            System.out.println("Number of routes: " + routes.size());
        } else {
            // Handle error
            System.out.println("Error calculating route: " + errorCode + " - " + hint);
        }
    }
);

int result = routingService.calculateRoute(waypoints);
```

</TabItem>
</Tabs>

## Computing caravan routes

Certain vehicles, such as caravans or trailers, may be restricted on some roads due to their size or weight, yet still permitted on roads where trucks are prohibited.

To calculate routes for caravans or trailers, we can use the `truckProfile` field of `RoutePreferences` with the appropriate dimensions and weight.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
// Define the departure landmark
val departureLandmark = Landmark().apply {
    coordinates = Coordinates(48.87126, 2.33787)
}

// Define the destination landmark
val destinationLandmark = Landmark().apply {
    coordinates = Coordinates(51.4739, -0.0302)
}

// Create caravan profile using TruckProfile
val caravanProfile = TruckProfile(
    heightCm = 180,     // cm
    lengthCm = 500,     // cm
    widthCm = 200,      // cm
    axleLoadKg = 1500   // kg
)

// Define the route preferences with caravan profile and car transport mode
val routePreferences = RoutePreferences().apply {
    this.truckProfile = caravanProfile
    transportMode = ERouteTransportMode.Car // <- This field is crucial to distinguish caravan from truck
}

// Create waypoints list
val waypoints = arrayListOf(departureLandmark, destinationLandmark)

// Create routing service and calculate route
val routingService = RoutingService(
    preferences = routePreferences,
    onCompleted = { routes, errorCode, hint ->
        // Handle results
    }
)

val result = routingService.calculateRoute(waypoints)
```

</TabItem>
<TabItem value="java" label="Java">
```java
// Define the departure landmark
Landmark departureLandmark = new Landmark();
departureLandmark.setCoordinates(new Coordinates(48.87126, 2.33787));

// Define the destination landmark
Landmark destinationLandmark = new Landmark();
destinationLandmark.setCoordinates(new Coordinates(51.4739, -0.0302));

// Create caravan profile using TruckProfile
TruckProfile caravanProfile = new TruckProfile(
    0,      // massKg
    180,    // heightCm
    500,    // lengthCm
    200,    // widthCm
    1500,   // axleLoadKg
    0.0     // maxSpeedMs
);

// Define the route preferences with caravan profile and car transport mode
RoutePreferences routePreferences = new RoutePreferences();
routePreferences.setTruckProfile(caravanProfile);
routePreferences.setTransportMode(ERouteTransportMode.Car); // <- This field is crucial to distinguish caravan from truck

// Create waypoints list
ArrayList<Landmark> waypoints = new ArrayList<>();
waypoints.add(departureLandmark);
waypoints.add(destinationLandmark);

// Create routing service and calculate route
RoutingService routingService = new RoutingService(
    routePreferences,
    (routes, errorCode, hint) -> {
        // Handle results
    }
);

int result = routingService.calculateRoute(waypoints);
```

</TabItem>
</Tabs>

At least one of the fields `height`, `length`, `width` or `axleLoad` must be set to a non-zero value in order for the settings to be taken into account during routing. If all these fields are set to 0 then a normal car route will be calculated.

## Computing electric vehicle routes

To compute routes for electric vehicles, you can use the `evProfile` field of `RoutePreferences`:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
// Create EV profile
val evProfile = EVProfile().apply {
    name = "Tesla Model 3"
    departureSoc = 0.8f         // 80% charge at departure
    destinationSoc = 0.2f       // Minimum 20% charge at destination
    batteryCapacity = 75000     // 75 kWh in Wh
    vehicleRange = 500000       // 500 km in meters
    efficiency = 150            // 150 Wh/km
    fastCharge = 250            // 250 km per hour charging
    ports = EEVChargingConnector.Type2.value or EEVChargingConnector.CSS2.value
}

// Define the route preferences with EV profile
val routePreferences = RoutePreferences().apply {
    this.evProfile = evProfile
    transportMode = ERouteTransportMode.Car
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
// Create EV profile
EVProfile evProfile = new EVProfile();
evProfile.setName("Tesla Model 3");
evProfile.setDepartureSoc(0.8f);         // 80% charge at departure
evProfile.setDestinationSoc(0.2f);       // Minimum 20% charge at destination
evProfile.setBatteryCapacity(75000);     // 75 kWh in Wh
evProfile.setVehicleRange(500000);       // 500 km in meters
evProfile.setEfficiency(150);            // 150 Wh/km
evProfile.setFastCharge(250);            // 250 km per hour charging
evProfile.setPorts(EEVChargingConnector.Type2.getValue() | EEVChargingConnector.CSS2.getValue());

// Define the route preferences with EV profile
RoutePreferences routePreferences = new RoutePreferences();
routePreferences.setEvProfile(evProfile);
routePreferences.setTransportMode(ERouteTransportMode.Car);
```

</TabItem>
</Tabs>

## Setting departure heading

You can specify a departure heading to influence the initial direction of the route:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val routePreferences = RoutePreferences().apply {
    // Set departure heading to 45 degrees with 25 degrees accuracy
    setDepartureHeading(45.0, 25.0)
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
RoutePreferences routePreferences = new RoutePreferences();
// Set departure heading to 45 degrees with 25 degrees accuracy
routePreferences.setDepartureHeading(45.0, 25.0);
```

</TabItem>
</Tabs>

## Building terrain profile and connections

To get detailed terrain information and route connections:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val routePreferences = RoutePreferences().apply {
    // Enable terrain profile with minimum elevation variation
    setBuildTerrainProfile(true, 5.0f) // 5 meters minimum variation

    // Enable route connections with maximum connection length
    setBuildConnections(true, 1000) // 1000 meters max connection length
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
RoutePreferences routePreferences = new RoutePreferences();
// Enable terrain profile with minimum elevation variation
routePreferences.setBuildTerrainProfile(true, 5.0f); // 5 meters minimum variation

// Enable route connections with maximum connection length
routePreferences.setBuildConnections(true, 1000); // 1000 meters max connection length
```

</TabItem>
</Tabs>

## Working with route ranges (Isochrones)

To calculate isochrone areas (reachable areas within specific time/distance):

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val routePreferences = RoutePreferences().apply {
    transportMode = ERouteTransportMode.Car
    routeType = ERouteType.Fastest

    // Set route ranges for isochrone calculation
    // For fastest routes: values are in seconds
    // For shortest routes: values are in meters
    val ranges = arrayListOf(300, 600, 900) // 5, 10, 15 minutes
    setRouteRanges(ranges, 80) // 80% quality
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
RoutePreferences routePreferences = new RoutePreferences();
routePreferences.setTransportMode(ERouteTransportMode.Car);
routePreferences.setRouteType(ERouteType.Fastest);

// Set route ranges for isochrone calculation
// For fastest routes: values are in seconds
// For shortest routes: values are in meters
ArrayList<Integer> ranges = new ArrayList<>(Arrays.asList(300, 600, 900)); // 5, 10, 15 minutes
routePreferences.setRouteRanges(ranges, 80); // 80% quality
```

</TabItem>
</Tabs>

## Public Transport routing

For public transport routes, you can configure specific PT preferences:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val routePreferences = RoutePreferences().apply {
    transportMode = ERouteTransportMode.Public
    algorithmType = EPTAlgorithmType.Departure
    sortingStrategy = EPTSortingStrategy.BestTime
    minimumTransferTimeInMinutes = 2
    maximumTransferTimeInMinutes = 240
    maximumWalkDistance = 1000  // 1 km
    useWheelchair = true
    useBikes = false

    // Set route type preferences (combine multiple types with bitwise OR)
    routeTypePreferences = EPTRouteTypePreference.Bus.value or
                          EPTRouteTypePreference.Underground.value
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
RoutePreferences routePreferences = new RoutePreferences();
routePreferences.setTransportMode(ERouteTransportMode.Public);
routePreferences.setAlgorithmType(EPTAlgorithmType.Departure);
routePreferences.setSortingStrategy(EPTSortingStrategy.BestTime);
routePreferences.setMinimumTransferTimeInMinutes(2);
routePreferences.setMaximumTransferTimeInMinutes(240);
routePreferences.setMaximumWalkDistance(1000);  // 1 km
routePreferences.setUseWheelchair(true);
routePreferences.setUseBikes(false);

// Set route type preferences (combine multiple types with bitwise OR)
routePreferences.setRouteTypePreferences(
    EPTRouteTypePreference.Bus.getValue() |
    EPTRouteTypePreference.Underground.getValue()
);
```

</TabItem>
</Tabs>

## Calculate round trips

Generate routes that start and end at the same location using roundtrip parameters.

**Key differences from normal routing:**

- **Waypoint requirements** - Normal routes require at least two waypoints. Roundtrips need only one departure point; additional waypoints are ignored. The algorithm generates multiple output waypoints automatically

- **Determinism** - Normal routing produces the same route when inputs remain unchanged. Roundtrip generation is random by design, creating different routes each time. Use a seed value for deterministic results

- **Preferences** - All normal routing preferences apply, including vehicle profiles and fitness factors

### Range types

The `ERangeType` enumeration specifies units for the `range` parameter:

| ERangeType value | Description |
|------------------|-------------|
| Default          | Uses `DistanceBased` for shortest routes; `TimeBased` for all other route types |
| DistanceBased    | Distance measured in meters |
| TimeBased        | Duration measured in seconds |
| (EnergyBased)    | Not currently supported |

Specify `DistanceBased` or `TimeBased` explicitly to avoid confusion. A value of 10,000 means 10 km for distance-based requests but ~3 hours for time-based requests.

### Roundtrip parameters

Configure roundtrips using **RoundTripParameters**:

| Parameter  | Type        | Description |
|------------|-------------|-------------|
| range      | Int         | Target length or duration. The algorithm approximates this value but does not guarantee exact matches |
| rangeType  | ERangeType  | Units for the range value (distance or time) |
| randomSeed | Int         | Set to `0` for random generation each time. Any other value produces deterministic results when other parameters remain unchanged |

### Create a round trip route

Set `roundTripParameters` in **RoutePreferences** with a non-zero `range` value:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
// Define the departure landmark
val departureLandmark = Landmark().apply {
    coordinates = Coordinates(48.85682, 2.34375)
}

// Define round trip preferences
val tripPreferences = RoundTripParameters(
    range = 5000,
    rangeType = ERangeType.DistanceBased,
    randomSeed = 0  // 0 for random generation, other values for deterministic results
)

// Define route preferences to include round trip parameters
val routePreferences = RoutePreferences().apply {
    transportMode = ERouteTransportMode.Bicycle
    roundTripParameters = tripPreferences
}

// Create routing service and calculate round trip route
// Use only the departure landmark - additional waypoints are ignored
val routingService = RoutingService(
    preferences = routePreferences,
    onCompleted = { routes, errorCode, hint ->
        if (errorCode == GemError.Success) {
            // Handle successful round trip calculation
            println("Number of routes: ${routes.size}")
        } else {
            // Handle error
            println("Error calculating round trip: $errorCode - $hint")
        }
    }
)

val waypoints = arrayListOf(departureLandmark)
val result = routingService.calculateRoute(waypoints)
```

</TabItem>
<TabItem value="java" label="Java">
```java
// Define the departure landmark
Landmark departureLandmark = new Landmark();
departureLandmark.setCoordinates(new Coordinates(48.85682, 2.34375));

// Define round trip preferences
RoundTripParameters tripPreferences = new RoundTripParameters(
    5000,
    ERangeType.DistanceBased,
    0  // 0 for random generation, other values for deterministic results
);

// Define route preferences to include round trip parameters
RoutePreferences routePreferences = new RoutePreferences();
routePreferences.setTransportMode(ERouteTransportMode.Bicycle);
routePreferences.setRoundTripParameters(tripPreferences);

// Create routing service and calculate round trip route
// Use only the departure landmark - additional waypoints are ignored
RoutingService routingService = new RoutingService(
    routePreferences,
    (routes, errorCode, hint) -> {
        if (errorCode == GemError.Success) {
            // Handle successful round trip calculation
            System.out.println("Number of routes: " + routes.size());
        } else {
            // Handle error
            System.out.println("Error calculating round trip: " + errorCode + " - " + hint);
        }
    }
);

ArrayList<Landmark> waypoints = new ArrayList<>();
waypoints.add(departureLandmark);
int result = routingService.calculateRoute(waypoints);
```

</TabItem>
</Tabs>

If more than one waypoint is provided in a round trip calculation, only the first is considered; others are ignored.
