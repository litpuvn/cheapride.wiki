

**Base URL** - http://localhost:8080/cheapRide (This will point to actual server which will be updated later)

***

**Endpoints**
***


<b> POST - /bookRide</b>

request body -<br> 

{"provider" :"lyft", "ride_type" : "lyft_plus", "origin" : {"lat" : 37.7763, "lng" : -122.3918 }, "destination" : {"lat" : 37.7972, "lng" : -122.4533 } }

response -<br>

Status Code - 201 Created<br>

{"status":"2759933460755541041","rideId":"accepted","car":{"color":"Blue","make":"Toyota","imageUrl":"https://public-api.lyft.com/static/images/prius_blue.png", "year":"2014","license_plate_state":"CA","license_plate":"AAAAAAA","model":"Prius"},"driver":{"phone_number":"+15005552861","rating":"5.0","firstName":"Jayme","imageUrl":"https://public-api.lyft.com/static/images/user.png" }}

