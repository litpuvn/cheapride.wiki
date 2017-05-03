**Base URL** - http://localhost:8080/cheapRide (This will point to actual server which will be updated later)

***

**Endpoints**
***

<b> GET- /getEstimate</b>

Query Parameters

***

<table>
<tr>
<td>
float pick_up_lattitude
</td>
<td>
REQUIRED
Latitude of the origin location.
</td>
</tr>
<tr>
<td>
float pick_up_longitude
</td>
<td>
REQUIRED
Longitude of the origin location.
</td>
</tr>
<tr>
<td>
float drop_off_lattitude
</td>
<td>
REQUIRED
Latitude of the destination location.
</td>
</tr>
<tr>
<td>
float drop_off_longitude
</td>
<td>
REQUIRED
Longitude of the destination location.
</td>
</tr>
<tr>
<td>
String car_type
</td>
<td>
OPTIONAL
car type,valid values are 4_seats, 6_or_more_seats, luxury_4_seats, share
</td>
</tr>
</table>

Response -
<br>

Status Code - 201 Created
<br>

{
  
  "uber": {
    "time": "300.0",
    "cost": 10,
    "rideRequestId": "b75ea6f1-14e2-4673-a768-2c351bb307fd",
    "rideType": "uberX"
  },
  "lyft": {
    "time": "660",
    "cost": 0,
    "rideRequestId": "lyft_plus",
    "rideType": "lyft_plus"
  },
"rideId": "ABC"
}

Status Code - 400 Bad Request
<br>

{"message" : "Invalid data"}
