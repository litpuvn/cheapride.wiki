

**Base URL** - http://localhost:8080/cheapRide (This will point to actual server which will be updated later)

***

**Endpoints**
***


<b> POST - /setHistory</b>

request body -<br> {
                 "username" : "smith",
                 "date" : "2016-06-2T18:25:43.511Z",
                 "pickup" : "Broadway Avenue",
                 "destination" : "University Avenue",
                 "fee" : "10",
                 "provider" : "lyft"
               }

response -<br>


Status Code - 201 Created<br>
{
("date":"2016-06-2T18:25:43.511Z","pickup":"Broadway Avenue","destination":"University Avenue","fee":"10","provider":"lyft","username":"smith")
}


Status Code - 400 Bad Request<br>
{}

***

<b> GET- /getHistoryByUsername</b>

Query Parameters

***

<table>
<tr>
<td>
username
</td>
<td>
name of the user
</td>
</tr>
<tr>
<td>
pageNumber
</td>
<td>
page number
</td>
</tr>
<tr>
<td>
size
</td>
<td>
number of entries in a page
</td>
</tr>
</table>

Response -
<br>

Status Code - 201 Created
<br>

{
  "date" : "2016-06-2T18:25:43.511Z",
  "provider" : "lyft",
  "pickup": "avenue",
  "destination" : "court",
  "fee" : "20",
  "username" : "smith"
}

Status Code - 400 Bad Request
<br>

{ }

***

<b> GET- /getHistoryByDate</b>

Query Parameters

***

<table>
<tr>
<td>
username
</td>
<td>
name of the user
</td>
</tr>
<tr>
<td>
from
</td>
<td>
the date from which the history is to be viewed by the user
</td>
</tr>
<tr>
<td>
to
</td>
<td>
the date till which the history is to be viewed by the user
</td>
</tr>
<tr>
<td>
pageNumber
</td>
<td>
page number
</td>
</tr>
<tr>
<td>
size
</td>
<td>
number of entries in a page
</td>
</tr>
</table>

Response -
<br>

Status Code - 201 Created
<br>

{
  "date" : "2016-06-2T18:25:43.511Z",
  "provider" : "lyft",
  "pickup": "avenue",
  "destination" : "court",
  "fee" : "20",
  "username" : "smith"
}

Status Code - 400 Bad Request
<br>

{ }

***

<b> GET- /getHistoryByProvider</b>

Query Parameters

***

<table>
<tr>
<td>
username
</td>
<td>
name of the user
</td>
</tr>
<tr>
<td>
provider
</td>
<td>
mention the provider Eg: uber, lyft, etc
</td>
</tr>
<tr>
<td>
pageNumber
</td>
<td>
page number
</td>
</tr>
<tr>
<td>
size
</td>
<td>
number of entries in a page
</td>
</tr>
</table>

Response -
<br>

Status Code - 201 Created
<br>

{
  "date" : "2016-06-2T18:25:43.511Z",
  "provider" : "lyft",
  "pickup": "avenue",
  "destination" : "court",
  "fee" : "20",
  "username" : "smith"
}

Status Code - 400 Bad Request
<br>

{ }
