It contains methods related to geolocation.
# Models

## 1. GeoPoint
Location point.<br>
| Properties        | Description|
| :-------------: |:-----:|
| Latitude | "Latitude of point." |
| Longitude | "Longitude of point." |

***
***
# Extensions
Extension methods for geo location.

## 1. Calculate Distance
Calculates the distance in km from `point1` to `point2`.
```csharp
public static double CalculateDistance(this GeoPoint point1, GeoPoint point2)
```
For Example;
```csharp
GeoPoint firstPoint = new GeoPoint(11,11);
GeoPoint secondPoint = new GeoPoint(12,12);
var Distance=firstPoint.CalculateDistance(secondPoint);
// Distance= 156km
```
***
***