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
GeoPoint point1(11,11);
GeoPoint point1(12,12);
var Distance=point1.CalculateDistance(point2);
// Distance= 156km
```
***
***