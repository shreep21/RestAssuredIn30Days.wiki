If you have not yet visited the Initial Project Setup and Day 1 of Rest Assured, please have a look here: [Day 1](https://github.com/shreep21/RestAssuredIn30Days/wiki/Day-1-of-Rest-Assured)

Day 2:
1. Create a package day2 inside test
2. Inside the day2 package, Create a new Java class to create a new post request method
3. A simple post request class with json body which will be sent as a normal string over the request
// We are going to use Reqres.in for further learning of API automation usign Rest Assured
	/* 
	 * Simple JsonInput for Post Request
	 * "name":"Priya"
	 * "job":"Senior Test Engineer"
	 * baseURI: https://reqres.in/
	 * basePath: /api/users
	 */
4. Create a another Java class to create a new post request method
	/*
	 * We have to use libraries like Gson Library, JSON-Simple Library or Jackson Library
	 * for processing a json body in a post request
	 */
	/* 
	 * Simple JsonInput
	 * "name":"Priya"
	 * "job":"Senior Test Engineer"
	 * 
	 * baseURI: https://reqres.in/
	 * basePath: /api/users
	 */

**Method to create a Json Object for Json simple dependency**

`JSONObject object=new JSONObject(); //Json simple is used to create a new JSON object`
`object.put("name", "Priya");  		//JsonObject acts like a map that accepts the inputs in Key Value pair`
`object.put("job", "Senior Test Engineer");`

5. A post request with a body class
6. Download the [day2](https://github.com/shreep21/RestAssuredIn30Days/tree/main/day2) folder in the project to checkout what's there is each of the classes and try it from your end. 