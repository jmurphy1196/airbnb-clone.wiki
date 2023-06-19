Welcome to the airbnb-clone wiki!

# Common Patterns for middleware
- checking if a user is allowed to edit a resource
- checking if a resource exists 

All of our middleware is located in backend/middleware/index.js . 
To make use of the common patterns outlined above two helper functions were made 

![image](https://github.com/jmurphy1196/airbnb-clone/assets/65454757/7242e844-bf2a-4c30-8a25-e572343319e3)
![image](https://github.com/jmurphy1196/airbnb-clone/assets/65454757/aed0bc29-dcd9-4df6-b0f1-727d4fa87f86)

both of these functions ultimately return a middleware that will allow us to check any one resource. 
For example this snippet
![image](https://github.com/jmurphy1196/airbnb-clone/assets/65454757/9f4d6fdb-8de4-4ac2-ae3c-de75616cc08c)

# Custom Errors
At any point you may want to throw a custom error. All these errors have the same format but can have different status codes.
They all extend from the CustomError class

![image](https://github.com/jmurphy1196/airbnb-clone/assets/65454757/4a17e2ff-ca2b-4582-84ed-8d37e1c9296f)

Below is an example of a NotFoundError that extends CustomError  <br>
![image](https://github.com/jmurphy1196/airbnb-clone/assets/65454757/418ec621-c647-4b1f-a14b-9c35b6bf68d1)

