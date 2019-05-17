![cf](http://i.imgur.com/7v5ASc8.png) 33: Redux Middleware
===
## Readings
* Read [redux middleware](http://redux.js.org/docs/advanced/Middleware.html)<br>
Can be used for logging, crash reporting, talking to async API, routing, etc.

Problem: Logging
* Attempt1: Logging Manually
* Attempt2: Wrapping Dispatch
* Attempt3: Monkeypatching Dispatch

Problem: Crash Reporting
* Attempt4: Hiding Monkeypatching
* Attempt5: Removing Monkeypatching
* Attempt6: Naïvely Applying the Middleware

Final Approach

Seven Examples