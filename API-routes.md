## API Documentation

## FEATURE 0: USER AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.
* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /users/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "display_picture": "image_url"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /user/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "display_picture": "image_url", //(not sure)
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: /POST
  * URL: /register
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "password": "secret password",
      "display_picture": "image_url"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "display_picture": "image_url",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## FEATURE 1: BUSINESSES FEATURE

## Get all Businesses

Return all businesses

* Require Authentication: false
* Request
  * Method: GET
  * URL: /businesses?
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers: 
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Businesses":[
        {
          "id": 1,
          "ownerId": 1,
          "address": "random address"
          "city": "random city",
          "state": "random state",
          "country": "random country",
          "zipcode": 11111
          "lat": 40,
          "lng": 40,
          "name": "name of place",
          "description": "description of business",
          "priceRange": 3,
          "category": 1,
          "createdAt": "date"
          "updatedAt": "date",
          "previewImage": "image url"
         }
        ]
       }  
    ```

### Businesses owned by Current User

Returns all Businesses owned by the current user

* Require Authentication: True
* Request
  * Method: GET
  * URL: /user/current/businesses?
  * Body: none

* Successful Response 
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Businesses":[
        {
          "id": 1,
          "ownerId": 1,
          "address": "random address"
          "city": "random city",
          "state": "random state",
          "country": "random country",
          "zipcode": 11111
          "lat": 40,
          "lng": 40,
          "name": "name of place",
          "description": "description of business",
          "priceRange": 3,
          "category": 1,
          "createdAt": "date"
          "updatedAt": "date",
          "previewImage": "image url"
         }
        ]
       }  
    ```

### Get details of a Spot from an id

Returns the details of a spot specified by its id

* Require Authentication: false
* Request
  * Method: GET
  * URL: /businesses/:businessesId/info
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "ownerId": 1,
      "address": "random address"
      "city": "random city",
      "state": "random state",
      "country": "random country",
      "zipcode": 11111
      "lat": 40,
      "lng": 40,
      "name": "name of place",
      "description": "description of business",
      "priceRange": 3,
      "category": 1,
      "createdAt": "date"
      "updatedAt": "date",
      "previewImage": "image url",
      "numReviews": 3,
      "avgStarRating": 5
      "Images": [
        {
          "id": 1,
          "imageableId": 1,
          "url": "image url"
        }
      ],
      "Owner": {
        "id": 1,
        "firstName": "firstName",
        "lastName": "lastName"
       }
     }
     ```      
* Error response: Couldn't find a Spot with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business could not be found",
      "statusCode": 404
    }
    ```
