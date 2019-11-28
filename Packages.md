YOUtinerary is in a monorepo style with multiple packages.  Detailed information about each package is listed below.

## API

#### How to Understand API Requests

Written by Zach Wong

### API Requests 
For this project, we used [Google Map's Places API](https://developers.google.com/places/web-service/intro) to obtain info on a location's **name**, **address**, **photos**, and etc.

Specifically, we used Find Place API request, and we begun to "build" the API request using the following URL

```
https://maps.googleapis.com/maps/api/place/findplacefromtext/output?parameters
```

... and our code in the **searchLocation** function filled in the missing "parameters" section of the above url.

Once we have filled in all the parameters of our request url, the API will return us a **json** object which we then parse (the variables) to get our desired information. (An example of the object shown later)

#### Explaining the searchLocation function
Using the **FindPlaceRequest** library, we're (Derrick) able to efficiently put together our request by saving the things we want to search for inside specific fields. 

So, instead of manually having to concatenate parts of an entire request URL, we save the each parameter inside each variable, like **opening_hours**, **rating**, **name**, etc. An example of a messy url is:
```
https://maps.googleapis.com/maps/api/place/findplacefromtext/json?input=Museum%20of%20Contemporary%20Art%20Australia&inputtype=textquery&fields=photos,formatted_address,name,rating,opening_hours,geometry&key=YOUR_API_KEY 
```

However, all we needed to do in our code was:
```
 const request: FindPlaceRequest = {
            input: "urban ritual",
            inputtype: "textquery",
            language: "en",
            fields: [
                "formatted_address",
                "geometry",
                "icon",
                "name",
                "opening_hours",
                "permanently_closed",
                "photos",
                "price_level",
                "rating",
                "types",
            ],
            locationbias: "point:37.7757044,-122.4345857",
        };
```
1. We created a request object that contains all the information we wanted get from the API. 
2. Using the very helpful library function **FindPlaceRequest**, we could save parts of the request url inside variables within the object created by this library function.
3. Then, the library function would create a request url for us that we could then pass to the API to get the info we wanted.
```
return MapsClient.findPlace(request).asPromise();
```

At this point, we have officially received something from the API! Yay!

### How to View the JSON Output from the API Request
1. In terminal, go to the folder containing the YOUtinerary project, and go to packages>api
2. Here, we run
```
yarn run test
```
3. Then, we get to view the raw JSON object.
```
console.log src/search.test.ts:28
      {
          "candidates": [
              {
                  "formatted_address": "488 Fell St, San Francisco, CA 94102, United States",
                  "geometry": {
                      "location": {
                          "lat": 37.7756878,
                          "lng": -122.4258524
                      },
                      "viewport": {
                          "northeast": {
                              "lat": 37.77698142989272,
                              "lng": -122.4244912201073
                          },
                          "southwest": {
                              "lat": 37.77428177010728,
                              "lng": -122.4271908798927
                          }
                      }
                  },
                  "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/cafe-71.png",
                  "name": "Urban Ritual Cafe",
```
The rest is concatenated.

In order to understand what this JSON "ball" means, you can go to the bottom of the [documentation for Find Place Responses](https://developers.google.com/places/web-service/search).

### Structure of the JSON object
The JSON object that is returned to us can have multiple items in "candidates." And in order to make sure your search result is in the JSON object, we have loop/parse the result to check to see if what we are searching is inside the JSON object. 

- Candidates are saved as arrays of objects (that contain all the fields that we requested)
- In order to go into each object and take a look at each of the fields (For example, Urban Ritual's **name**), you have to loop through all the objects inside the candidates array until we find the object whose **name** variable holds the value "Urban Ritual Cafe".
- In our test example, we know that the object containing info on Urban Ritual is the first element in the candidates array (candidates[0]).
- And then to check the name of the object, we wrote a test to see if the **name** value was indeed "Urban Ritual Cafe"
```
expect(json.candidates[0].name).toBe("Urban Ritual Cafe");
```
And it was!

Now we're done. 

## Resources
1. [Video: Google Places Auto-Complete API](https://youtu.be/rJOkoAmC5GY?t=952)
2. [Video: Intro to Google Places API](https://www.youtube.com/watch?v=5oG2Q2GMOBE&fbclid=IwAR2GIyDnuWAzDSL7SQ-D2Lxpldv5Y0DV8IsW5xl_EhR4SdkH9nhkSbS5qLk)
3. [Github I referenced a lot](https://github.com/davefaliskie/travel_budget/blob/episode_25/lib/views/new_trips/location_view.dart)


## Web