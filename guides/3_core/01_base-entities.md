---
description: Documentation for Base Entities
title: Base Entities
---

# Base entities

On this page, we present the simpler ones (coordinates, position, path, geographic areas), while in the following pages we cover the more complex ones (landmarks, markers, overlays, routes).

Reading this helps you understand and use the SDK effectively.

## Coordinates

The `Coordinates` class is a core component designed to represent geographic positions with an optional altitude. The Maps SDK for Android uses the [WGS](https://en.wikipedia.org/wiki/World_Geodetic_System) coordinates standard.  Below is an overview of its functionality:

Key Features:

- **Latitude**: Specifies the north-south position. Range: -90.0 to +90.0.

- **Longitude**: Specifies the east-west position. Range: -180.0 to +180.0.

- **Altitude** (optional): Specifies the height in meters. Can be positive or negative.

You can check if a `Coordinates` instance is valid by using the `valid()` method, which returns `true` if the latitude and longitude are within their respective valid ranges.

### Instantiate Coordinates

To create a `Coordinates` instance using latitude and longitude:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val coordinates = Coordinates(37.7749, -122.4194) // San Francisco
```

</TabItem>
<TabItem value="java" label="Java">
```java
Coordinates coordinates = new Coordinates(37.7749, -122.4194); // San Francisco
```

</TabItem>
</Tabs>

### Distance between coordinates

To calculate the distance between two coordinates the `distance` method can be used. This method provides the distance between two coordinates in meters. It also takes into account the altitude if both coordinates have a value for this field.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val coord1 = Coordinates(37.7749, -122.4194) // San Francisco
val coord2 = Coordinates(34.0522, -118.2437) // Los Angeles
val distance = coord1.getDistance(coord2) // Distance in meters
```

</TabItem>
<TabItem value="java" label="Java">
```java
Coordinates coord1 = new Coordinates(37.7749, -122.4194); // San Francisco
Coordinates coord2 = new Coordinates(34.0522, -118.2437); // Los Angeles
double distance = coord1.getDistance(coord2); // Distance in meters
```

</TabItem>
</Tabs>

### Get Azimuth

The `getAzimuth` method calculates the azimuth (bearing) from the current coordinate to another coordinate. The azimuth is the angle in degrees from the north direction to the line connecting the two points, measured clockwise.
```
   val coordinates = Coordinates(37.7749, -122.4194)
   val northPoint = Coordinates(90.0, 0.0)
   val azimuth = coordinates.getAzimuth(CnorthPoint) // Azimuth in degrees
```

## Path

A `Path` represents a sequence of connected coordinates.

The `Path` class is a core component for representing and managing paths on a map. It offers functionality for path creation, manipulation, and data export, allowing users to define paths and perform various operations programmatically.

Key Features

- **Path Creation & Management**

    - Paths can be created from data buffers in multiple formats (e.g., GPX, KML, GeoJSON).

    - Supports cloning paths in reverse order or between specific coordinates.

- **Coordinates Handling**

    - Provides read-only access to internal coordinates lists.

    - Retrieves a coordinates based on a percentage along the path.

- **Path Properties**

    - **name**: Manage the name of the path.

    - **area**: Retrieve the bounding rectangle of the path.

    - **wayPoints**: Access waypoints along the path.

- **Export Functionality**

    - Export path data in various formats such as GPX, KML, and GeoJSON.

### Create a Path using coordinates

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val coordinatesList = CoordinatesList(
    listOf(
        Coordinates(37.774947, -122.419449),
        Coordinates(37.776342, -122.417662),
        Coordinates(37.777558, -122.416217)
    )
)
val path = Path.produceWithCoords(CoordinatesList(coordinatesList))
```

</TabItem>
<TabItem value="java" label="Java">
```java
CoordinatesList coordinatesList = new CoordinatesList(
    Arrays.asList(
        new Coordinates(37.774947, -122.419449),
        new Coordinates(37.776342, -122.417662),
        new Coordinates(37.777558, -122.416217)
    )
);
Path path = Path.produceWithCoords(new CoordinatesList(coordinatesList));
```

</TabItem>
</Tabs>

### Create a Path using data buffer

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val gpxData: ByteArray = ... // Load GPX data as ByteArray
val format : EPathFileFormat = EPathFileFormat.Gpx
val path = Path.produceWithDataBuffer(gpxData, format)
```

</TabItem>
<TabItem value="java" label="Java">
```java
byte[] gpxData = ...; // Load GPX data as byte array
EPathFileFormat format = EPathFileFormat.Gpx;
Path path = Path.produceWithDataBuffer(gpxData, format);
```

</TabItem>
</Tabs>

The code above creates a `Path` instance from GPX data provided as a `ByteArray`. The `EPathFileFormat.Gpx` enum value specifies the format of the data being used.

### Export a Path to data buffer

To export a Path to some given format (like GeoJson for example) you can proceed like this:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val format : EPathFileFormat = EPathFileFormat.GeoJson
path.exportAs(format) // Returns a DataBuffer or null if the export failed
```

</TabItem>
<TabItem value="java" label="Java">
```java
EPathFileFormat format = EPathFileFormat.GeoJson;
path.exportAs(format); // Returns a DataBuffer or null if the export failed
```

</TabItem>
</Tabs>

# Geographic areas

Geographic areas represent specific regions of the world and serve various purposes, such as centering, restricting searches to a specific region, geofencing, and more. Multiple entities can return a bounding box as a geographic area, defining the zone that contains the item.

The geographic area types are:

* **Rectangle Geographic Area**: Represents a rectangular area with the top and bottom sides parallel to the longitude and latitude lines.

* **Circle Geographic Area**: Encompasses an area around a specific coordinates with a certain distance.

* **Polygon Geographic Area**: Represents a complex area with high precision, ideal for more detailed geographic boundaries.

At the foundation of the geographic area hierarchy is the abstract GeographicArea class, which defines the following operations:

<table>
  <thead>
    <tr>
      <th>Method / Field</th>
      <th>Description</th>
      <th>Return Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>boundingBox</code></td>
      <td>Get the bounding box of the geographic area, which is the smallest rectangle surrounding the area.</td>
      <td><code>RectangleGeographicArea</code></td>
    </tr>
    <tr>
      <td><code>centerPoint</code></td>
      <td>Retrieves the center point of the geographic area, calculated as the geographic center.</td>
      <td><code>Coordinates</code></td>
    </tr>
    <tr>
      <td><code>convert(area:GeographicArea)</code></td>
      <td>Converts the geographic area to another type, if possible.</td>
      <td><code>GeographicArea?</code></td>
    </tr>
    <tr>
      <td><code>containsCoordinates(value:Coordinates)</code></td>
      <td>Checks if the specified point is contained within the geographic area.</td>
      <td><code>Boolean</code></td>
    </tr>
    <tr>
      <td><code>isDefault()</code></td>
      <td>Checks if the geographic area has default values.</td>
      <td><code>Boolean</code></td>
    </tr>
        <tr>
      <td><code>isEmpty()</code></td>
      <td>Checks if the geographic area is empty.</td>
      <td><code>Boolean</code></td>
    </tr>
    <tr>
      <td><code>type</code></td>
      <td>Retrieves the specific type of the geographic area.</td>
      <td><code>GeographicAreaType</code></td>
    </tr>
      <tr>
      <td><code>reset()</code></td>
      <td>Resets the geographic area to its default state.</td>
      <td><code>Unit</code></td>
    </tr>
  </tbody>
</table>

## Rectangle Geographic Area

The RectangleGeographicArea class represents a rectangular geographic area defined by two coordinates: the top-left and bottom-right corners. It provides operations to check for intersections, containment, and unions with other rectangles.

To create a new RectangleGeographicArea, the constructor can be used by providing the **top-left** and **bottom-right** coordinates.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val topLeft = Coordinates(37.7749, -122.4194) // San Francisco
val bottomRight = Coordinates(34.0522, -118.2437) // Los Angeles
val rectangleArea = RectangleGeographicArea(topLeft, bottomRight)
```

</TabItem>
<TabItem value="java" label="Java">
```java
Coordinates topLeft = new Coordinates(37.7749, -122.4194); // San Francisco
Coordinates bottomRight = new Coordinates(34.0522, -118.2437); // Los Angeles
RectangleGeographicArea rectangleArea = new RectangleGeographicArea(topLeft, bottomRight);
```

</TabItem>
</Tabs>

Ensure that the top-left coordinate has a latitude greater than the bottom-right coordinate and a longitude less than the bottom-right coordinate. If this condition is not met, a **GemError.InvalidInput** exception will be thrown.

# Circle Geographic Area

The CircleGeographicArea class represents a circular geographic area defined by a center point and a radius. It provides methods for checking if a point lies within the circle, calculating the bounding box, and more.

To create a new CircleGeographicArea, the constructor can be used by providing the center point and the distance in meters:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val radius = 5000// Radius in meters
val center = Coordinates(37.7749, -122.4194) // San Francisco
val circleArea = CircleGeographicArea(center, radius)
```

</TabItem>
<TabItem value="java" label="Java">
```java
int radius = 5000; // Radius in meters
Coordinates center = new Coordinates(37.7749, -122.4194); // San Francisco
CircleGeographicArea circleArea = new CircleGeographicArea(center, radius);
```

</TabItem>
</Tabs>

## Polygon Geographic Area

The PolygonGeographicArea class can be used to represent complex custom areas with a high level of precision.

They can be created by providing the list of coordinates:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val coordinatesList = CoordinatesList(
    listOf(
        Coordinates(37.774947, -122.419449),
        Coordinates(37.776342, -122.417662),
        Coordinates(37.777558, -122.416217),
    )
)
val polygonArea = PolygonGeographicArea()
polygonArea.coordinates =coordinatesList
```

</TabItem>
<TabItem value="java" label="Java">
```java
CoordinatesList coordinatesList = new CoordinatesList(
    Arrays.asList(
        new Coordinates(37.774947, -122.419449),
        new Coordinates(37.776342, -122.417662),
        new Coordinates(37.777558, -122.416217)
    )
);
PolygonGeographicArea polygonArea = new PolygonGeographicArea();
polygonArea.setCoordinates(coordinatesList);
```

</TabItem>
</Tabs>

The polygon will be automatically closed, meaning that the last coordinate will be connected to the first one to form a closed shape.

A polygon must have at least 3 coordinates to be valid.
