###Reading: Class 07

##Read

	• express routing
		○ Routing APIs
			§ .use
			§ .get
			§ .param
			§ Route
		○ Sample App
			§ Basic Routes: Home, About
			§ Route Middleware to log requests to the console
			§ Route with Parameters
			§ Route Middleware for Parameters to validate specific parameters
			§ Login routes Doing a GET and POST on /login
			§ Validates a parameter passed to a certain route
		○ Application Structure
			§ Only needs
				□ package.json
				□ server.js
		○ Starting Our Application
			§ (usual npm i stuff)
		○ Creating Our Server
			// server.js
			// BASE SETUP
// ==============================================
			var express = require('express');
var app     = express();
var port    =   process.env.PORT || 8080;
			// ROUTES
// ==============================================
			// sample route with a route the way we're used to seeing it
app.get('/sample', function(req, res) {
    res.send('this is a sample!');  
});
			// we'll create our routes here
			// START THE SERVER
// ==============================================
app.listen(port);
console.log('Magic happens on port ' + port);
			
		○ Express Router
			§ Mini express app w/o full bells and whistles of express app, only routing!
		○ Basic Routes express.Router()
			§ <see link for code>
		○ Route Middleware, router.use()
			§ Good for authentication checks, logging data for analytics, or anything else to be done before giving info to the user
		○ Route Middleware for Parameters
		○ Login Routes, app.route
		
		
			
	• express middleware
		○ Intro
		○ Order of middleware calls
		○ Third Party Middleware
			§ body-parser: used to parse body of requests that have payloads attached to them. Is NPM module.
			§ cookie-parser: parses cookie header, pops req.cookies with object keyed by cookie names
			§ express-session: session middleware, started w/ given options. 


##Watch
	• express middleware explained
##Skim
	• using express routing;
		○ Route….
			§ Methods
			§ Paths
			§ Parameters
			§ Handlers
			§ Response Methods
			§ app.route()
			§ express.Router

	• using express middleware
		○ Using middleware - functions that have access to the req and res objects

Middleware functions can perform the following tasks:
	• Execute any code.
	• Make changes to the request and the response objects.
	• End the request-response cycle.
	• Call the next middleware function in the stack.


		○ Router-level middleware
		○ Error-handling middleware
		○ Built-in middleware
		○ Third-party middleware


From <https://expressjs.com/en/guide/using-middleware.html> 



Bookmark
	• express middleware list
	• http status codes

From <https://codefellows.github.io/401-js-2019-guide/curriculum/class-07/DISCUSSION> 

