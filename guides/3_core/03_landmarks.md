---
description: Documentation for Landmarks
title: Landmarks
---

# Landmarks

A **landmark** is a predefined, permanent location that holds detailed information such as its name, address, description, geographic area, categories (e.g., Gas Station, Shopping), entrance locations, contact details, and sometimes associated multimedia (e.g., icons or images). It represents significant, categorized locations with rich metadata, providing structured context about a place.

Landmarks are typically used in mapping and navigation applications to help users identify and interact with important locations. They can be points of interest (POIs) like restaurants, parks, museums, or any other notable places that users might want to find or navigate to.

## Landmark Structure

#### Geographic Details

A landmark's position is defined by its `coordinates`, which represent the centroid, and its `geographicArea`, representing the full boundary (e.g., circle, rectangle, or polygon). Since landmarks can correspond to buildings, roads, settlements, or regions, the geographic area can be complex. For specific bounding areas, the `getContourGeographicArea` method is used.

#### Descriptive Information

Landmarks include attributes like `name`, `description`, and `author`. The name adapts to the SDK's language settings, ensuring localization where applicable.

#### Metadata

Landmarks can belong to one or more `categories`, described by `LandmarkCategory`. Additional details like `contactInfo` ( `ContactInfo` is a specialized class for storing common data like phone and email) and `extraInfo` (a structured hashmap) add flexibility for storing metadata.

Example of how to set metadata:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val landmark = Landmark()
val contactInfo = ContactInfo()
contactInfo.addField(EContactInfoFieldType.Email, "your_address@yourdomain.com", "business email")
contactInfo.addField(EContactInfoFieldType.Phone, "+123456789", "business phone")
landmark.contactInfo = contactInfo
landmark.extraInfo = arrayListOf("Working hours: 10:00-18:00")
```

</TabItem>
<TabItem value="java" label="Java">
```java
Landmark landmark = new Landmark();
ContactInfo contactInfo = new ContactInfo();
contactInfo.addField(EContactInfoFieldType.Email, "your_address@yourdomain.com", "business email");
contactInfo.addField(EContactInfoFieldType.Phone, "+123456789", "business phone");
landmark.setContactInfo(contactInfo);
ArrayList<String> extraInfo = new ArrayList<>();
extraInfo.add("Working hours: 10:00-18:00");
landmark.setExtraInfo(extraInfo);
```

</TabItem>
</Tabs>

#### Media and Imagery

Images associated with landmarks can be retrieved using getters like `image` (primary image) or `extraImage` (secondary images). Please note that these images might contain invalid data and it is the user's responsability to check the validity of the objects using the provided methods.

#### Advanced Metadata

Attributes such as `landmarkStoreId`, `landmarkStoreType` provide information about assigned landmark store, the landmark store type. The ``timeStamp`` records information about the time the landmark was inserted into a store.

#### Adress

The `address` attribute connects landmarks to `AddressInfo`, providing details about the physical address of the location.

#### Unique Identifier

The `id` ensures every landmark is uniquely identifiable. Its value is initially **-1** if it does not have an associated ID. You can't modify this value. The `id` is set when the landmark is added to a store.

## Instantiating Landmarks

Landmarks can be instantiated in multiple ways:
1. **Default Initialization**: `Landmark()` creates a basic landmark object.
2. **Using Latitude & Longitude**: `Landmark(name,latitude,longitude)` ties a landmark to geographic coordinates.
3. **With a Coordinates Object**: `Landmark(name,coordinates)` uses a predefined `Coordinates` object.

Creating a new landmark does not automatically make it visible on the map. Refer to the [Display landmarks](/guides/maps/display-map-items/display-landmarks) guide for detailed instructions on how to display a landmark.

## Copy Landmarks

Landmarks can be duplicated using the `assign` method, which creates a new landmark instance with identical properties.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val originalLandmark = Landmark("Original", 40.7128, -74.0060)
val copiedLandmark = Landmark().assign(originalLandmark)
```

</TabItem>
<TabItem value="java" label="Java">
```java
Landmark originalLandmark = new Landmark("Original", 40.7128, -74.0060);
Landmark copiedLandmark = new Landmark().assign(originalLandmark);
```

</TabItem>
</Tabs>

## Interaction with Landmarks

### Selecting landmarks

Landmarks are selectable by default, meaning user interactions, such as taps or clicks, can identify specific landmarks programmatically (e.g., through the function `cursorSelectionLandmarks()`). Refer to the [Landmark selection guide](/guides/maps/interact-with-map#landmark-selection) for more details.

### Highlighting landmarks

A list of landmarks can be highlighted, enabling customization of their visual appearance.
Highlighting also allows displaying a list of user created landmarks on the map. When displaying them, we can also provide an identifier for the highlight. It is possible to de-activate that highlight or to update it - in this case the old highlight is overridden. Refer to the [Highlight landmarks](/guides/maps/display-map-items/display-landmarks#highlight-landmarks) guide for more details.

### Searching landmarks

Landmarks are searchable (both landmarks from map and user created landmarks). Search can be performed based on name, geographic location, proximity to a given route, address, and more. Options to filter the search based on landmark categories are available. Refer to the [Get started with Search](/guides/search/get-started-search) guide for more details.

### Calculating route with landmarks

Landmarks are the sole entities used for route calculations.
For detailed guidance, refer to the [Get started with Routing](/guides/routing/get-started-routing) guide.

### Get notifications when approaching landmarks

Alarms can be configured to notify users when approaching specific landmarks that have been custom-selected.
See the [Landmarks and overlay alarms](/guides/todo) guide for more details about implementing this feature.

## Other usages

- Most map POIs (such as settlements, roads, addresses, businesses, etc.) are landmarks.

- Search results return a list of landmarks.

- Intermediary points in a Route are landmarks.

## Landmark Categories

Landmarks are categorized based on their assigned categories. Each category is defined by a unique ID, an image (which can be used in various UI components created by the SDK user), and a name that is localized based on the language set for the SDK in the case of default categories. Additionally, a landmark may be associated with a parent landmark store if assigned to one.

A single landmark can belong to multiple categories simultaneously.

### Predefined generic categories

The default landmark categories are presented below:

| **Category**                     | **Description**                                                                |
|----------------------------------|--------------------------------------------------------------------------------|
| **GasStation**                   | Locations where fuel is available for vehicles.                                |
| **Parking**                      | Designated areas for vehicle parking, including public and private lots.       |
| **FoodAndDrink**                 | Places offering food and beverages, such as restaurants, cafes, or bars.       |
| **Accommodation**                | Facilities providing lodging, including hotels, motels, and hostels.           |
| **MedicalServices**              | Healthcare facilities like hospitals, clinics, and pharmacies.                 |
| **Shopping**                     | Retail stores, shopping malls, and markets for purchasing goods.               |
| **CarServices**                  | Auto repair shops, car washes, and other vehicle maintenance services.         |
| **PublicTransport**              | Locations associated with buses, trains, trams, and other public transit.      |
| **Wikipedia**                    | Points of interest with available Wikipedia information for added context.     |
| **Education**                    | Educational institutions such as schools, universities, and training centers.  |
| **Entertainment**                | Places for leisure activities, such as cinemas, theaters, or amusement parks.  |
| **PublicServices**               | Government or civic buildings like post offices and administrative offices.    |
| **GeographicalArea**             | Specific geographical zones or regions of interest.                            |
| **Business**                     | Office buildings, corporate headquarters, and other business establishments.   |
| **Sightseeing**                  | Tourist attractions, landmarks, and scenic points of interest.                 |
| **ReligiousPlaces**              | Places of worship, such as churches, mosques, temples, or synagogues.          |
| **Roadside**                     | Features or amenities located along the side of roads, such as rest areas.     |
| **Sports**                       | Facilities for sports and fitness activities, like stadiums and gyms.          |
| **Uncategorized**                | Landmarks that do not fall into any specific category.                         |
| **Hydrants**                     | Locations of water hydrants, typically for firefighting purposes.              |
| **EmergencyServicesSupport**     | Facilities supporting emergency services, such as dispatch centers.            |
| **CivilEmergencyInfrastructure** | Infrastructure related to emergency preparedness, such as shelters.            |
| **ChargingStation**              | Stations for charging electric vehicles.                                       |
| **BicycleChargingStation**       | Locations where bicycles can be charged, typically for e-bikes.                |
| **BicycleParking**               | Designated parking areas for bicycles.                                         |

The id for each category can be found in the ``EGenericCategoriesIDs`` enum, each value having assigned a ``value``. Use the `getCategory` method from the `GenericCategories` class to get the `LandmarkCategory` class associated with a `EGenericCategoriesIDs` value.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val landmarkCategory = GenericCategories().getCategory(EGenericCategoriesIDs.FoodAndDrink.value)
```

</TabItem>
<TabItem value="java" label="Java">
```java
LandmarkCategory landmarkCategory = new GenericCategories().getCategory(EGenericCategoriesIDs.FoodAndDrink.getValue());
```

</TabItem>
</Tabs>

There are 2 functions in ``GenericCategories`` class: `getCategory` and get `getGenericCategory`.
The first is the one that is explained above, while the second is used to get the generic landmark category associated with a **POI category**.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val storeService = LandmarkStoreService()
val store = storeService.getLandmarkStoreById(storeService.mapPoisLandmarkStoreId)
val mapPoiCategory = store?.categories?.find { it.name == "Coffee Shop" }
mapPoiCategory?.let { category ->
    val landmarkCategory = GenericCategories().getGenericCategory(category.id)
    Log.d("CATEGORY", " ${landmarkCategory?.name} ") // ->> Food and Drink
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
LandmarkStoreService storeService = new LandmarkStoreService();
LandmarkStore store = storeService.getLandmarkStoreById(storeService.getMapPoisLandmarkStoreId());
if (store != null && store.getCategories() != null) {
    LandmarkCategory mapPoiCategory = null;
    for (LandmarkCategory cat : store.getCategories()) {
        if ("Coffee Shop".equals(cat.getName())) {
            mapPoiCategory = cat;
            break;
        }
    }
    if (mapPoiCategory != null) {
        LandmarkCategory landmarkCategory = new GenericCategories().getGenericCategory(mapPoiCategory.getId());
        if (landmarkCategory != null) {
            Log.d("CATEGORY", " " + landmarkCategory.getName() + " "); // ->> Food and Drink
        }
    }
}
```

</TabItem>
</Tabs>

In addition to the predefined categories, custom landmark categories can be created, offering flexibility to define tailored classifications for specific needs or applications.

### Tree structure

Each **generic landmark category** can include multiple **poi subcategories**. The `LandmarkCategory` is used both for generic categories and poi subcategories.

For example, the *Parking* generic category contains *Park and Ride*, *Parking Garage*, *Parking Lot*, *RV Park*, *Truck Parking*, *Truck Stop* and *Parking meter* poi subcategories.

To retrieve poi subcategories for a generic category, use the `getPoiCategories` method provided in the `GenericCategories` class.
To find the parent generic category of a given subcategory use the `getGenericCategory` method provided in the `GenericCategories` class.

### Usage

- Can be used as a filter parameter within the various types of search.

- Landmark visibility on the map can be toggled based on the categories.

- Landmark organization within a store

## Landmark Stores

**Landmark stores** are the primary collections used for organizing landmarks across the SDK. Each store contains landmarks and landmark categories, and is identified by a unique name and id. Stores are persisted on the device as SQLite database files and remain accessible across sessions.

### Manage landmark stores

The operations related to LandmarkStore management can be found within the `LandmarkStoreService` class.

#### Create a new landmark store

A new landmark store can be created in the following way:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val (store , errorCode) = LandmarkStoreService().createLandmarkStore("MyLandmarkStore") ?: Pair(null, GemError.General)
```

</TabItem>
<TabItem value="java" label="Java">
```java
Pair<LandmarkStore, Integer> result = new LandmarkStoreService().createLandmarkStore("MyLandmarkStore");
LandmarkStore store = result != null ? result.first : null;
int errorCode = result != null ? result.second : GemError.General;
```

</TabItem>
</Tabs>

The ``createLandmarkStore`` will create a new landmark store with the given name if it does not already exist or will return the existing landmark store if an instance with the given name already exists. The method also provides optional parameters to set the zoom level at which the landmarks contained within are visible on the map and a custom file path for storing the landmark on the file system can also be provided.
The method returns a pair consisting of the created or existing landmark store and an error code indicating the success or failure of the operation.

Since the landmark store is persistent, the `createLandmarkStore` method may return a `LandmarkStore` instance that already contains landmarks and categories from previous sessions, if a store with the same name was created before.

#### Get landmark store by id

A landmark store can be obtained by its id:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
LandmarkStoreService().getLandmarkStoreById(1234)
```

</TabItem>
<TabItem value="java" label="Java">
```java
new LandmarkStoreService().getLandmarkStoreById(1234);
```

</TabItem>
</Tabs>

The `getLandmarkStoreById` method retrieves a valid `LandmarkStore` object when provided with a valid ID. If the ID does not correspond to any `LandmarkStore`, the method returns null.

#### Get landmark store by name

A landmark store can be obtained by its name:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
LandmarkStoreService().getLandmarkStoreByName("MyLandmarkStore")
```

</TabItem>
<TabItem value="java" label="Java">
```java
new LandmarkStoreService().getLandmarkStoreByName("MyLandmarkStore");
```

</TabItem>
</Tabs>

The `getLandmarkStoreByName` method returns a valid `LandmarkStore` object if a landmark store exists with the given name and null if the given name does not correspond to any `LandmarkStore`.

#### Get all landmark stores

The list of landmark stores can be retrieved via the ``landmarkStores`` getter:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val landmarkStores = LandmarkStoreService().landmarkStores
```

</TabItem>
<TabItem value="java" label="Java">
```java
List<LandmarkStore> landmarkStores = new LandmarkStoreService().getLandmarkStores();
```

</TabItem>
</Tabs>

The ``landmarkStores`` getter returns both user created landmark stores and predefined stores in the Magic Lane Maps SDK for Android.

#### Remove landmark stores

A landmark store can be removed in the following way:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val storeId = landmarkStore.id
landmarkStore.release()
LandmarkStoreService().removeLandmarkStore(storeId)
```

</TabItem>
<TabItem value="java" label="Java">
```java
int storeId = landmarkStore.getId();
landmarkStore.release();
new LandmarkStoreService().removeLandmarkStore(storeId);
```

</TabItem>
</Tabs>

This will also remove the store from the persistent storage.

Disposing the ``LandmarkStore`` object is mandatory before calling the ``removeLandmarkStore`` method. If the store is not disposed then it **will not be removed**.
Any operation called on a disposed ``LandmarkStore`` instance will result in an exception being thrown. Therefore, it is crucial to obtain the landmark store ID before it is disposed.

The ``removeLandmarkStore`` method will fail if the store is in use (for example, if it is displayed on the map or monitored within the ``AlarmService``). In this case, the ``ApiErrorService.apiError`` will be set to `GemError.inUse`.

#### Retrieving the landmark store type

The type of a ``LandmarkStore`` can be returned by calling ``LandmarkStoreService.getLandmarkStoreType`` with the store ID.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val storeType = LandmarkStoreService().getLandmarkStoreType(landmarkStore.id)
```

</TabItem>
<TabItem value="java" label="Java">
```java
int storeType = new LandmarkStoreService().getLandmarkStoreType(landmarkStore.getId());
```

</TabItem>
</Tabs>

#### Predefined landmark stores

The Maps SDK for Android includes several predefined landmark stores, and their IDs can be retrieved as follows:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val landmarkStoreService = LandmarkStoreService()
val mapPoisLandmarkStoreId = landmarkStoreService.mapPoisLandmarkStoreId
val mapAddressLandmarkStoreId = landmarkStoreService.mapAddressLandmarkStoreId
val mapCitiesLandmarkStoreId = landmarkStoreService.mapCitiesLandmarkStoreId
```

</TabItem>
<TabItem value="java" label="Java">
```java
LandmarkStoreService landmarkStoreService = new LandmarkStoreService();
int mapPoisLandmarkStoreId = landmarkStoreService.getMapPoisLandmarkStoreId();
int mapAddressLandmarkStoreId = landmarkStoreService.getMapAddressLandmarkStoreId();
int mapCitiesLandmarkStoreId = landmarkStoreService.getMapCitiesLandmarkStoreId();
```

</TabItem>
</Tabs>

These values can be useful when determining whether a landmark originated from the default map elements. If its associated `landmarkStoreId` has one of these 3 values, it means it comes from the map rather than from other custom data.

These three landmark stores are not intended to be modified. They are only used for functionalities like:

- Filter the categories of landmarks displayed on the map.

- Check whether a landmark comes from the map.

- When searching, to filter the significant landmarks.

- When using alarms, to filter the significant landmarks.

#### Import landmark stores

You can import a landmark store using data from a file or a raw data buffer.

The `importLandmarks` and `importLandmarksBuffer` methods import data into an existing `LandmarkStore`. Before calling these methods, you must first create or retrieve the target LandmarkStore. The import can be performed from a supported file format (e.g., KML, GeoJSON) or directly from a raw data buffer. You can assign a category and a custom image to the imported landmarks. A ProgressListener is returned to monitor the import progress, and an optional callback can be used to handle completion and error states.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
landmarkStore.importLandmarks(
    "Your/path/file",
    ELandmarkFileFormat.Kml,
    Image.produceWithPath("img/path/file"),
    ProgressListener.create(onCompleted = { err, msg ->
        if (GemError.isError(err)) {
            //handle error
        } else {
            //...
        }
    })
)
```

</TabItem>
<TabItem value="java" label="Java">
```java
landmarkStore.importLandmarks(
    "Your/path/file",
    ELandmarkFileFormat.Kml,
    Image.produceWithPath("img/path/file"),
    ProgressListener.create((err, msg) -> {
        if (GemError.isError(err)) {
            //handle error
        } else {
            //...
        }
    })
);
```

</TabItem>
</Tabs>

**Parameters:**

- `filePath`: The file path of the landmark file to import.

- `format`: The file format (e.g., KML, GeoJSON), see `LandmarkFileFormat`.

- `image`: An image to associate with the landmarks.

- `onComplete`: A callback invoked once the import finishes, providing a `GemError`.

#### Import from data buffer

Landmark stores can also be imported from a raw data buffer:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
landmarkStore.importLandmarksBuffer(
    dataBuffer,
    ELandmarkFileFormat.Kml,
    Image.produceWithPath("img/path/file"),
    ProgressListener.create(onCompleted = { err, msg ->
        if (GemError.isError(err)) {
            //handle error
        } else {
            //...
        }
    })
)
```

</TabItem>
<TabItem value="java" label="Java">
```java
landmarkStore.importLandmarksBuffer(
    dataBuffer,
    ELandmarkFileFormat.Kml,
    Image.produceWithPath("img/path/file"),
    ProgressListener.create((err, msg) -> {
        if (GemError.isError(err)) {
            //handle error
        } else {
            //...
        }
    })
);
```

</TabItem>
</Tabs>

**Parameters:**

- `buffer`: The binary data representing the landmark file content.

- `format`: The file format (e.g., KML, GeoJSON), see `LandmarkFileFormat`.

- `image`: A map image to associate with the landmarks.

- `onComplete`: A callback triggered upon completion with a `GemError`.

Use this method when you receive the data as a binary.

### Browse landmark stores

The `LandmarkBrowseSession` class provides an efficient way to browse and search within a `LandmarkStore` that contains a large number of landmarks.

To create a `LandmarkBrowseSession`, use the `createLandmarkBrowseSession` method available in the `LandmarkStore` class. This method takes a `LandmarkBrowseSessionSettings` object as an argument, which defines the sorting and filtering criteria for the session.

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
val browsingSession = landmarkStore.createLandmarkBrowseSession(
    LandmarkBrowseSessionSettings().apply {
        //configure settings
    }
)
```

</TabItem>
<TabItem value="java" label="Java">
```java
LandmarkBrowseSessionSettings settings = new LandmarkBrowseSessionSettings();
//configure settings
LandmarkBrowseSession browsingSession = landmarkStore.createLandmarkBrowseSession(settings);
```

</TabItem>
</Tabs>

Only the landmark contained within the store before the session creation are available in the browse session.

The available sorting and filter settings are:

| Field Name          | Type               | Default Value                           | Description |
|---------------------|--------------------|-----------------------------------------|-------------|
| `descendingOrder`   | `Boolean`             | `false`                                 | Specifies whether the sorting of landmarks should be in descending order. By default, sorting is ascending. |
| `orderBy`           | `LandmarkOrder`    | `LandmarkOrder.name`                    | Specifies the criteria used for sorting landmarks. By default, landmarks are sorted by name. Other options may include sorting by distance, and insertion date. |
| `nameFilter`        | `String`           | empty string                            | A filter applied to landmark names. Only landmarks that match this name substring will be included. |
| `categoryIdFilter`  | `Integer`              | `LandmarkStore.invalidLandmarkCategId`  | Used to filter landmarks by category ID. The default value is considered invalid, meaning all categories are matched. |
| `coordinates`       | `Coordinates`      | an invalid instance                     | Specifies a point of reference used when ordering landmarks by distance. Only relevant when `orderBy == LandmarkOrder.distance`. |

The operations available within the `LandmarkBrowseSesssion` are:

| Member | Type | Description |
|--------|------|-------------|
| `id` | `Integer` (getter) | Retrieves the unique ID of this session. |
| `landmarkStoreId` | `Integer` (getter) | Returns the ID of the associated `LandmarkStore`. |
| `landmarksCount` | `Integer` (getter) | Gets the total number of landmarks in this session. |
| `getLandmarks(start : Integer, end: Integer)` | `LandmarkList?` | Retrieves landmarks between indices `[start, end)`. Used for pagination or slicing the landmark list. |
| `getLandmarkPos(landmarkId : Integer)` | `Integer` | Returns the 0-based index of a landmark by its ID, or a not-found code. |
| `settings` | `LandmarkBrowseSessionSettings` (getter) | Gets the current session settings. Modifying this object does not affect the session. |

### Available operations

The ``LandmarkStore`` instance provides the following operations for managing landmarks and categories:

<table>
  <thead>
    <tr>
      <th>Operation</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>addCategory(category:LandmarkCategory)</code></td>
      <td>Adds a new category to the store. The category must have a name. After addition, the category belongs to this store.</td>
    </tr>
    <tr>
      <td><code>addLandmark</code></td>
      <td>Adds a **copy of the landmark** to a specified category in the store. Updates category info if the landmark already exists. Can specify a category. Defaults to uncategorized if no category is specified.</td>
    </tr>
    <tr>
      <td><code>getLandmark(landmarkId: Int)</code></td>
      <td>Retrieves the landmark with the specified landmarkId from the store. Returns null if the landmark does not exist in the store.</td>
    </tr>
    <tr>
      <td><code>updateLandmark(landmark: Landmark)</code></td>
      <td>Updates information about a specific landmark in the store. This does not affect the landmark's category. The landmark must belong to this store.</td>
    </tr>
    <tr>
      <td><code>categories</code></td>
      <td>Retrieves a list of all categories in the store.</td>
    </tr>
    <tr>
      <td><code>getCategoryById</code></td>
      <td>Fetches a category by its ID. Returns <code>null</code> if not found.</td>
    </tr>
    <tr>
      <td><code>getLandmarks</code></td>
      <td>Retrieves a list of landmarks in a specified category. Defaults to all categories if none is specified.</td>
    </tr>
    <tr>
      <td><code>removeCategory</code></td>
      <td>Removes a category by its ID. Optionally removes landmarks in the category or marks them as uncategorized.</td>
    </tr>
    <tr>
      <td><code>removeLandmark</code></td>
      <td>Removes a specific landmark from the store.</td>
    </tr>
    <tr>
      <td><code>updateCategory</code></td>
      <td>Updates a specific category's details. The category must belong to this store.</td>
    </tr>
    <tr>
      <td><code>removeAllLandmarks</code></td>
      <td>Removes all landmarks from the store.</td>
    </tr>
    <tr>
      <td><code>id</code></td>
      <td>Retrieves the ID of the landmark store.</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>Retrieves the name of the landmark store.</td>
    </tr>
    <tr>
      <td><code>type</code></td>
      <td>Retrieves the type of the landmark store. Can be none, defaultType, mapAddress, mapPoi, mapCity, mapHighwayExit or mapCountry. </td>
    </tr>
    <tr>
        <td><code>startFastUpdateMode()</code></td>
        <td>Fast update mode allows fast insert, delete and update operations This mode should be used with caution because if a power failure or process crash interrupts it the database will likely go corrupt and will be deleted at next startup This is intended for fast importing external landmarks into application format.</td>
    </tr>
    <tr>
        <td><code>stopFastUpdateMode()</code></td>
        <td>Stop landmark store fast update mode.</td>
    </tr>
    <tr>
        <td><code>isFastUpdateMode()</code></td>
        <td>Checks if fast update mode is currently enabled. Returns <code>true</code> if it is, <code>false</code> otherwise.</td>
    </tr>
    <tr>
        <td><code>importLandmarks(...)</code></td>
        <td>Imports landmarks from a file into the store. Supports various formats (e.g., KML, GeoJSON). Optionally associates an image with the landmarks. Provides a callback for completion and error handling.</td>
    </tr>
    <tr>
        <td><code>importLandmarksBuffer(...)</code></td>
        <td>Imports landmarks from a raw data buffer into the store. Supports various formats (e.g., KML, GeoJSON). Optionally associates an image with the landmarks. Provides a callback for completion and error handling.</td>
    </tr>
    <tr>
        <td><code>cancelImportLandmarks()</code></td>
        <td> cancels any ongoing landmark import operation.</td>
    </tr>
  </tbody>
</table>

### Usage

- Landmarks are displayed on the map through landmark stores.

- Landmark stores are used to customize search functionality.

- Alarms for approaching landmarks are managed through landmark stores.

- Landmark stores are used for persisting landmarks between different sessions.
