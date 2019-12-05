[Jest] is used for testing. To test all packages, run the following command in
the root YOUtinerary directory. Testing individual packages use the same
command in their respective directory.

```bash
# In YOUtinerary/ or in YOUtinerary/packages/*
yarn run test
```

[jest]: https://jestjs.io/

### Testing and MVP Requirements
<p>Because of certain time constraints we had to cut down our MVP before the Thanksgiving break. We cut out certain requirements such as notification pop ups and being able to change the type of transportation. Thus, we were able to reach all of the requirements in our MVP. Our testing consisted of each of us making our own daily schedule using the app, and making sure that we could all do the tasks that were in the MVP. Once all of us were successfully able to complete each task, then we knew that the tests were successful and we met our MVP requirements.</p>
<p>Although we met the MVP, there were still some bugs and shortcomings to our app. For example, if two event’s time overlapped, we didn’t have logic implemented to detect this scenario and the two event times would just stay overlapped. This part was left out of our code because of the UX complexity and difficulty when dealing with datetime variables, we decided to focus on completing all parts in our MVP and this wasn’t an issue that we could not dedicate enough time to. Also, we thought that the user would hopefully be able to plan out their day in a manner that would not involve an event time conflict. Another bug is that when we refresh the browser page the routes on the map overview disappear until we move around the events. Just be able to make the routes appear took a long time, so fixing the refresh bug was an issue that our group did not have enough time for.</p>
One shortcoming we have is that the route’s time is not calculated, or more that the route time estimation is not displayed. This would include another API request to Google Maps API that we also did not have time for. 
	<p>In addition, Jest is used for unit testing to ensure correct functionality of the two main parts of the app. This was to test core logic in the API and Web part of the project.</p>
 
