Welcome to the Project-1-Travel-App wiki!

API Data:
Yelp API



Hotwire API

Hotwire Public API – Deals and Shopping APIs
Key: gt5guzfht53r3jyfzrf6najp
Application: My Travels Key: gt5guzfht53r3jyfzrf6najp Status: active Registered: 4 seconds ago
Key Rate Limits
2	Calls per second
5,000	Calls per day


TuGo Travel API (Travel advisories, other info):

Travel Advisory API
Application My Travels
Key: xspyubpakcte72gaz2tw6qdd

Methods
GET
Resource URL 	https://api.tugo.com/v1/travelsafe/countries/:country
Authentication	API Key
Response Format	JSON
HTTP Methods	GET
Request Parameters
key	type	description
country
required

string	The country ISO code you want information about.
Travel Insurance API (Rest): Development
Key: qbddsh4tqypvkc7ct4qvc54n
Application My Travels 
Key: qbddsh4tqypvkc7ct4qvc54n 
Secret: pdG8shQybb


"advisories": {
        "description":
"climateInfo": [ ], 
        "description":
 "category": "Visas", 
                "description":
 "hasAdvisoryWarning": false, 
    "hasRegionalAdvisory": false, 
    "health": {
"Food/Water": [
                {
                    "category": 
 {
                "category": "Money", 
                "description":
--------------------------------------------
Open weather API (5 day weather forecast every 3 hours)

APIkey: facab843d1108e8cef093e69a2ef4979

http://samples.openweathermap.org/data/2.5/forecast?q=London,us&appid=facab843d1108e8cef093e69a2ef4979
where:
q=[desired city]
appid=[APIkey]

--------------------------------------------
Google Maps

API = AIzaSyDqX1VGaQvp5vQLnVevNjdrNp_sgkZHIvo
https://www.google.com/maps/embed/v1/MODE?key=YOUR_API_KEY&parameters
MODE = is one of place, directions, search, view, or streetview  // place is likely what we will use 
parameters include optional parameters, as well as mode-specific parameters.
Example = https://www.google.com/maps/embed/v1/place?key=YOUR_API_KEY
  &q=Eiffel+Tower,Paris+France
  &attribution_source=Google+Maps+Embed+API
  &q=record+stores+in+Seattle
  q specifies the search term. It can include a geographic restriction, such as in+Seattle or near+98033.

QPX/Google Fly
API = AIzaSyABcRXvnEe7i7jhMRMDJnlADv3ARCch9do
https://www.googleapis.com/qpxExpress/v1/trips/search?key=your_API_key_here

/search = where you want to go; Returns a list of flights.

--------------------------------------------

Wikipedia API
Doesnt need a key or anything?
Only really useful for images which can be accessed thru:

https://en.wikipedia.org/w/api.php?action=query&titles=Frog&prop=images&format=json&formatversion=2
where titles=[your desired search term]

Link to wiki with a search term:
https://en.wikipedia.org/wiki/[your desired search term here]

--------------------------------------------
