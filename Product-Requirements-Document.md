**ABSTRACT:**
For busy folks who SUPER hate getting up early only to have that weird 15 minutes of time because they got up too early (and realize they could've slept in 15 minutes more)... then, let this program calculate your life variables, weather variables, a buffer zone, and anticipated traffic times to decide when to wake you up!
Plus, if you don't want to wake up early on weekends, well, this has got you covered!
Alternatively, maybe you want to maximize your nap time... this app should be able to figure out your maximum nap time.


**REQUIREMENTS:**

- User input of estimated time requirements for life variables (e.g., getting kids ready, making lunch/breakfast, etc.) OR.. if in nap-mode, user input of estimated auxiliary time requirements.
- User input of additional/no time to account for weather variations (e.g., "Add 10 more minutes if it's raining when I wake up.")
- API request to Google Maps (https://developers.google.com/maps/documentation/) to determine estimated traffic time
- API request to a Weather API... https://openweathermap.org/api? 
- User input of customizable "buffer zone"
- 
- [ALTERNATIVE TO JOB RUNNING] Use Google API to do "anticipated" time to wake up?
**"NOT NOW" REQUIREMENTS:**
- Time Zones
- "Snooze" function and associated, "check later" routes
- Considerations about notification settings on phone, geolocation tracking, etc.
- "Soft wake up", where sound and light gradually increase on phone
- Alarm turn-off via home screen notification
------------------------------------------
**USER FLOW:**
- TBD based on complexity of job running
- WITH JOB: User would set anticipated destination in the morning with required arrival time. User would input all variables. User could configure a buffer zone.
  - App would run 'query job' on a certain cadence that would then intelligently know/calculate when to wake user up.
  - App would issue alarm at appropriate time that would need to be turned off within the app itself (past lock screen)
- WITHOUT JOB: User would set anticipated destination in the morning with required arrival time. User would input all variables. User could configure a buffer zone.
  - App would instantly issue query against Google API to estimate time to wake up
  - App would set alarm for estimated time.
- MAYBE?: Have an option to do a "double check at X time?" option to have a scheduled query against the API to double check for maximum sleep time?

**NEXT RELEASES:**

- A "to do" list that appears when the user is woken up via alarm that is shared across users
- Algorithm to figure out when to run the API request -- maybe an hour before? Set a +/- buffer and run job until then?
- An alarm functionality