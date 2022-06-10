Helper for geographic calculations.

# Models

### GeoPoint

| Properties        | Description|
| :-------------: |:-----:|
| Latitude | Latitude of point. |
| Longitude | Longitude of point. |


# Extensions

Extension methods for geo calculation.

## CalculateDistance

Calculates the distance in km from `point1` to `point2`.

```csharp
public static double CalculateDistance(this GeoPoint point1, GeoPoint point2)
```

### Usage

```csharp
var firstPoint = new GeoPoint(11, 11);

var secondPoint = new GeoPoint(12, 12);

// Output = 155.68179481457878
var distance = firstPoint.CalculateDistance(secondPoint);

```

You can confirm this values from [here.](https://www.movable-type.co.uk/scripts/latlong.html)