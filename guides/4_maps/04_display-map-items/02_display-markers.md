---
description: Documentation for Display Markers
title: Display Markers
---

# Display markers

The base class for the marker hierarchy is `Marker`. It encapsulates coordinates assigned to a specific part. Multiple coordinates can be added to the same marker and be separated into different parts. If no part is specified, the coordinates are added to a default part, indexed as 0. The coordinates are stored in a list-like structure, where you can specify their index explicitly. By default, the index is set to -1, meaning the coordinate will be appended to the end of the list.
```kotlin
// code used for displaying a marker with coordinates separated into different parts
val marker1 = Marker().apply {
    add(Coordinates(52.1459, 1.0613), part = 0)
    add(Coordinates(52.14569, 1.0615), part = 0)
    add(Coordinates(52.14585, 1.06186), part = 1)
    add(Coordinates(52.14611, 1.06215), part = 1)
}
```


```kotlin
// code used for displaying a marker with coordinates added to the same part
val marker1 = Marker().apply {
    add(Coordinates(52.1459, 1.0613), part = 0)
    add(Coordinates(52.14569, 1.0615), part = 0)
    add(Coordinates(52.14585, 1.06186), part = 0)
    add(Coordinates(52.14611, 1.06215), part = 0)
}
```

To display any type of marker on a map, it must first be added to a `MarkerCollection`. Creating a collection of markers requires providing a name and specifying the desired `EMarkerType` enum as parameters for its constructor. The collection of markers displayed above used `EMarkerType.Polyline`, but it can also be `EMarkerType.Point` or `EMarkerType.Polygon`.

Once the `MarkerCollection` object has been populated, it must be added to the `MapViewMarkerCollections` field within the `MapViewPreferences` class. This can be accessed through the `MapView`, as shown below:
```kotlin
mapView.preferences?.markers?.add(markerCollection)
```

### Point Type Marker

Visually represented as an icon, it is used to dynamically highlight user-defined locations. To display a point-type marker, the `MarkerCollection` to which the markers are added must be of the `EMarkerType.Point` type.
```kotlin
val marker = Marker().apply {
    add(Coordinates(52.1459, 1.0613), part = 0)
    add(Coordinates(52.14569, 1.0615), part = 0)
    add(Coordinates(52.14585, 1.06186), part = 1)
    add(Coordinates(52.14611, 1.06215), part = 1)
}

val markerCollection = MarkerCollection(EMarkerType.Point, "myCollection")

markerCollection.add(marker)

mapView.preferences?.markers?.add(markerCollection)
mapView.centerOnArea(markerCollection.area)
```

The result will be the following:

By default, point-type markers appear as blue circles up to a specific zoom level. When the zoom threshold is exceeded, they automatically cluster into orange circles, and at higher levels of clustering, they transition to red circles. Learn more at [Marker Clustering](/guides/maps/display-map-items/display-markers#marker-clustering)

### Polyline Type Marker

This type of marker is designed to display a continuous line consisting of one or more connected straight-line segments. To use it, ensure the `MarkerCollection` specifies `type` as `EMarkerType.Polyline`. It's important to note that markers can include multiple coordinates, which may or may not belong to the same part. Coordinates within the same part are connected by a polyline, which is red by default, while coordinates outside the part remain unconnected.

For more information, see [Markers section](/guides/core/markers#types-of-markers).

### Polygon Type Marker

This type of marker is designed to display a closed two-dimensional figure composed of straight-line segments that meet at their endpoints. To use it, ensure the `MarkerCollection` specifies `type` as `EMarkerType.Polygon`.

To successfully create a polygon, at least three coordinates must be added to the same part. Otherwise, the result will be an open polyline rather than a closed shape.

Polygons can be customized using properties like `polygonFillColor`. Additionally, since polygon edges are essentially polylines, you can further refine their appearance with polyline-related attributes such as `polylineInnerColor`, `polylineOuterColor`, `polylineInnerSize`, and `polylineOuterSize`.

### Marker Customizations

To customize the appearance of markers on the map, you can use the `MarkerCollectionRenderSettings` class.

This class is designed for customizing the appearance of individual markers. It includes various fields that can influence a marker's appearance, regardless of its type, as it provides customizable features for all marker types. For example:

- For markers of type `EMarkerType.Polyline`, you can use fields such as `polylineInnerColor`, `polylineOuterColor`, `polylineInnerSize`, and `polylineOuterSize`.

- For `EMarkerType.Polygon`, the `polygonFillColor` fields are available, among others.

- For `EMarkerType.Point`, you can use fields such as `labelTextColor`, `labelTextSize`, `image`, `imageSize`.

All dimensional sizes (`imageSize`, `labelTextSize`, etc.) are measured in millimeters.

If customizations unrelated to a marker's specific type are applied - for example, using `polylineInnerColor` for a `EMarkerType.Point`-they will simply be ignored, and the marker's appearance will remain unaffected.

For `EMarkerType.Point`, a key customizable field is `labelingMode`. This field uses values from `EMarkerLabelingMode` enum. This allows you to enable desired features, such as positioning the label text above the icon by setting the appropriate labeling mode as shown below:
```kotlin
val renderSettings = MarkerCollectionRenderSettings().apply {
    labelingMode = EMarkerLabelingMode.Item
    //labelingMode = EMarkerLabelingMode.ItemCenter
}

mapView.preferences?.markers?.add(markerCollection, renderSettings)
```

To hide a marker's name or its group's name, create a `MarkerCollectionRenderSettings` object with a `labelingMode` that excludes `EMarkerLabelingMode.Item` and `EMarkerLabelingMode.Group`. By default, both options are enabled.

The above code will result in the following marker appearance:

To assign a name to a marker, use the `name` property of the `Marker` class.

To customize the icons of the displayed markers, add the collection to `MapViewMarkerCollections` and configure a `MarkerCollectionRenderSettings` instance with the relevant image field. This field controls the appearance of the entire collection.
```kotlin
val imageData = assets.open("poi83.png").readBytes()
val image = Image.produceWithData(imageData)

val renderSettings = MarkerCollectionRenderSettings().apply {
    this.image = image
}
```

Code above is setting a custom icon to a marker. The result is the following:

#### Marker Sketches

To customize the appearance of each marker individually, use the `MarkerSketches` class, which extends `MarkerCollection`. This lets you define unique styles and properties for every marker. You can obtain a MarkerSketches object using the `MapViewMarkerCollections.sketches()` method:
```kotlin
val sketches = mapView.preferences?.markers?.sketches(EMarkerType.Point)
```

Typical operations are adding a sketch with an optional per‑marker render configuration and position, reading a sketch's rendering configuration.

There are only three `MarkerSketches` collections, one for each marker type: `EMarkerType.Point`, `EMarkerType.Polyline`, and `EMarkerType.Polygon`. Each collection is singleton.

Adding markers to a `MarkerSketches` collection is similar to adding them to a `MarkerCollection`. However, when adding markers to a `MarkerSketches` collection, you can specify individual `MarkerRenderSettings` and index for each marker. This allows for greater customization of each marker's appearance.
```kotlin
val marker1 = Marker().apply {
    add(Coordinates(39.76741, -46.8962))
    name = "HelloMarker"
}

sketches?.add(marker1, 
    MarkerRenderSettings().apply {
        labelTextColor = Rgba.red()
        labelTextSize = 3.0
        image = Image.produceWithId(SdkImages.Core.Toll.value)
    }, 
    index = 0)
```

In order to change a marker's appearance after it has been added to a `MarkerSketches` collection, you can use `setRenderSettings` method:
```kotlin
sketches?.setRenderSettings(
    0, // marker index
    MarkerRenderSettings().apply {
        labelTextColor = Rgba.red()
        labelTextSize = 3.0
        image = Image.produceWithId(SdkImages.Core.Toll.value)
    }
)
```

In order to obtain the current render settings of a marker, you can use `getRenderSettings` method called with the marker index:
```kotlin
val returnedSettings = sketches?.getRenderSettings(0)
```

Calling `getRenderSettings` with an invalid index will return a `MarkerRenderSettings` object with default values.

The `MarkerSketches` collection does not need to be added to `MapViewMarkerCollections`, as it is already part of it. Any changes made to the `MarkerSketches` collection will be automatically reflected on the map.

Adding a `MarkerSketches` object to `MapViewMarkerCollections` with `MarkerCollectionRenderSettings` will be overwritten by the individual `MarkerRenderSettings` of markers from the collection. 

### Marker Clustering

Clustering or grouping is a default feature of markers. Beyond a certain zoom level, the markers automatically cluster into a single marker containing a number of items lesser than `lowDensityPointsGroupMaxCount` if the group is a low density one. The image of those groups can be customized with `lowDensityPointsGroupImage`, `mediumDensityPointsGroupImage`, `highDensityPointsGroupImage` fields of `MarkerCollectionRenderSettings`. The number of markers contained by a group can be set through `lowDensityPointsGroupMaxCount`, `mediumDensityPointsGroupMaxCount`.
```kotlin
// code for markers not grouping at zoom level 70
val renderSettings = MarkerCollectionRenderSettings()

mapView.preferences?.markers?.add(markerCollection, renderSettings)

mapView.centerOnCoordinates(Coordinates(52.14611, 1.06215), zoomLevel = 70)
```


```kotlin
// code for markers grouping at zoom level 70
val renderSettings = MarkerCollectionRenderSettings().apply {
    labelTextSize = 3.0
    labelingMode = EMarkerLabelingMode.Item
    pointsGroupingZoomLevel = 70
}

mapView.preferences?.markers?.add(markerCollection, renderSettings)

mapView.centerOnCoordinates(Coordinates(52.14611, 1.06215), zoomLevel = 70)
```

You can disable marker clustering by setting the `pointsGroupingZoomLevel` to 0. However, note that doing so for a large number of markers may significantly impact performance, as rendering each individual marker increases GPU resource usage.

Marker clusters are represented by the first marker from the collection as the **group head**. The group head marker is returned by the `getPointsGroupHead` method:
```kotlin
val markerCollection = MarkerCollection(EMarkerType.Point, "Collection1")

val marker1 = Marker().apply {
    add(Coordinates(39.76717, -46.89583))
    name = "NiceName"
}
val marker2 = Marker().apply {
    add(Coordinates(39.767138, -46.895640))
    name = "NiceName2"
}
val marker3 = Marker().apply {
    add(Coordinates(39.767145, -46.895690))
    name = "NiceName3"
}

markerCollection.add(marker1)
markerCollection.add(marker2)
markerCollection.add(marker3)

mapView.preferences?.markers?.add(markerCollection,
    MarkerCollectionRenderSettings().apply {
        buildPointsGroupConfig = true
    })

// This centering triggers marker grouping
mapView.centerOnCoordinates(
    Coordinates(39.76717, -46.89583),
    zoomLevel = 50)

// Wait for the center process to finish
Thread.sleep(250)

val marker = markerCollection.getPointsGroupHead(marker2.id) // Returns marker1
```

Since marker grouping depends on the loading of tiles at a certain zoom level, you need to wait for them to load; otherwise, calling `getPointsGroupHead` will return a reference to the queried marker, because the markers are not yet grouped. Thus `getPointsGroupComponents` will return an empty list.

This behavior occurs only when the `MarkerCollection` is added to `MapViewMarkerCollections` using 
```MarkerCollectionRenderSettings().apply { buildPointsGroupConfig = true }```

 and the markers are **grouped** based on the zoom level. In all other cases, the method returns a direct reference to the queried marker.

All markers from a group can be returned by using `getPointsGroupComponents` method called with the head marker id, returned by `MarkerCollection.getPointsGroupHead` method, which is considered the `groupId`. This method returns all markers except the group head marker.
```kotlin
val marker = markerCollection.getPointsGroupHead(marker2.id)

val groupMarkers = markerCollection.getPointsGroupComponents(marker?.id ?: 0)
```

If `getPointsGroupComponents` is not invoked with the ID of the group head marker, the method will return an empty list.

### Adding large amount of markers

If there is a need for adding lots of markers at the same time, you can add them directly to a `MarkerCollection` efficiently. For individual marker customization, use `MarkerSketches`. The following example shows how to add multiple markers:
```kotlin
val markerCollection = MarkerCollection(EMarkerType.Point, "PoiMarkers")

// Add markers to the collection
for (i in 0 until 8000) {
    // Generate random coordinates to display some markers
    val randomLat = minLat + Random.nextDouble() * (maxLat - minLat)
    val randomLon = minLon + Random.nextDouble() * (maxLon - minLon)

    val marker = Marker().apply {
        add(Coordinates(randomLat, randomLon))
        name = "POI $i"
    }

    markerCollection.add(marker)
}

// Create the settings for the collections
val settings = MarkerCollectionRenderSettings().apply {
    // Set the label size
    labelGroupTextSize = 2.0
    
    // The zoom level at which the markers will be grouped together
    pointsGroupingZoomLevel = 35
    
    // Set the image of the collection
    image = Image.produceWithData(imageBytes)
}

// Add the markers and the settings on the map
mapView.preferences?.markers?.add(markerCollection, settings)
// To clear all markers you can use: mapView.preferences?.markers?.clear()
```


