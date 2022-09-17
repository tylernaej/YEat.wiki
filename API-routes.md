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
  * URL: /api/session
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
  * URL: /api/session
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
      "display_picture": "image_url",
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
  * URL: /api/users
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
  * URL: /api/businesses
  * Query Parameters
    * page: integer, minimum: 0, maximum: 10, default: 0
    * size: integer, minimum: 0, maximum: 20, default: 20
    * priceRange: integer, optional, minimum: 1, maximum: 4
    * name: string, optional
    * category: string, optional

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
         }
        ]
       }  
    ```

### Businesses owned by Current User

Returns all Businesses owned by the current user

* Require Authentication: True
* Request
  * Method: GET
  * URL: /api/businesses/current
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
         }
        ]
       }  
    ```

### Get details of a Business from an id

Returns the details of a Business specified by its id

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/businesses/:businessesId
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
      "numReviews": 3,
      "avgStarRating": 5
      "Images": [
        {
          "id": 1,
          "imageableId": 1,
          "url": "image url"
        }
      ],
      "Amenities": [
        {
          "Free-wifi": 1,
          "Take-out": 1,
          "Dine-in": 
          "Delivery":
          "Reservations":
          "Vegetarian-friendly":
          "Accepts Credit Cards"
          "Accepts Apple Pay"
          "Accepts Android Pay"
          "Public Restrooms"
          "Kid friendly"
          "Outdoor seating"
          "Large-group friendly"
          "Offers Catering"
          "Wheelchair accessible"
        }
      ],
      "Owner": {
        "id": 1,
        "firstName": "firstName",
        "lastName": "lastName"
       },
      "Reviews": [
        {
          "businessId": 1
          "id": 1
          "rating": 5
          "review": "review info"
          "userId": 1
        }
       ]
     }
     ```      
* Error response: Couldn't find a Business with the specified id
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

### Create a Business

Create and return a Business

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/business
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "address": "123 Disney Lane",
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
      "zipcode": "zip"
      "lat": 37.7645358,
      "lng": -122.4730327,
      "name": "App Academy",
      "description": "Place where web developers are created",
      "priceRange": 123
      "email": "email@email"
      "phoneNumber": "phone number"
      "websiteUrl": "website.com"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "ownerId": 1
      "address": "123 Disney Lane",
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
      "zipcode": "zip"
      "lat": 37.7645358,
      "lng": -122.4730327,
      "name": "App Academy",
      "description": "Place where web developers are created",
      "priceRange": 123
      "email": "email@email"
      "phoneNumber": "phone number"
      "websiteUrl": "website.com"
      "createdAt": "date"
      "updatedAt": "date"
    }
    ```

* Error Response: Body validation error
   * Status Code: 400
   * Headers:
      * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400
      "errors": {
        "address": "is required",
        "city": "is required",
        "state": "is required",
        "country": "is required",
        "zipcode": "is required",
        "lat": "is not valid",
        "lng": "is not valid",
        "name": "Must be less than 30",
        "description": "is required",
        "priceRange": "is required"
        "email": "is required"
        "phoneNumber": "is required"
        "websiteUrl": "is required"
      }
    }
    ```


### Edit Business

Edit and return an existing Business

* Require Authentication: true
* Require proper authorization: Business must belong to the current user
* Request
  * Method: PUT
  * URL: /api/businesses/:businessId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "address": "123 Disney Lane",
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
      "zipcode": "zip"
      "lat": 37.7645358,
      "lng": -122.4730327,
      "name": "App Academy",
      "description": "Place where web developers are created",
      "priceRange": 123
      "email": "email@email"
      "phoneNumber": "phone number"
      "websiteUrl": "website.com"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "ownerId": 1
      "address": "123 Disney Lane",
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
      "zipcode": "zip"
      "lat": 37.7645358,
      "lng": -122.4730327,
      "name": "App Academy",
      "description": "Place where web developers are created",
      "priceRange": 123
      "email": "email@email"
      "phoneNumber": "phone number"
      "websiteUrl": "website.com"
      "createdAt": "date"
      "updatedAt": "date"
    }
    ```

* Error Response: Body validation error
   * Status Code: 400
   * Headers:
      * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400
      "errors": {
        "address": "is required",
        "city": "is required",
        "state": "is required",
        "country": "is required",
        "zipcode": "is required",
        "lat": "is not valid",
        "lng": "is not valid",
        "name": "Must be less than 30",
        "description": "is required",
        "priceRange": "is required"
        "email": "is required"
        "phoneNumber": "is required"
        "websiteUrl": "is required"
      }
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Business

Delete an existing Business

* Require Authentication: true
* Require proper authorization: Business must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/business/:businessId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }
    ```
## FEATURE 2: Amenities

### Get all Amenities available

Get all amenity options available.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/amenities
  * Body: None

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       amenities: [
          "Free-wifi",
          "Take-out",
          "Dine-in",
          "Delivery",
          "Reservations",
          "Vegetarian-friendly",
          "Accepts Credit Cards",
          "Accepts Android Pay",
          "Public Restrooms",
          "Kid friendly",
          "Outdoor seating",
          "Large-group friendly",
          "Offers Catering",
          "Wheelchair accessible"
        ]
    }
    ```

### Get Amenities by business Id

Get amenities of a business.

* Request
  * Method: GET
  * URL: /api/business/:businessId/amenities
  * Body: None
  
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       amenities: [
          "Free-wifi": 1,
          "Take-out": 1,
          "Dine-in": 1
          "Delivery":1
          "Reservations":1
          "Vegetarian-friendly":1
          "Accepts Credit Cards":1
          "Accepts Android Pay":1
          "Public Restrooms":1
          "Kid friendly":1
          "Outdoor seating":1
          "Large-group friendly":1
          "Offers Catering":1
          "Wheelchair accessible":1
        ]
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }

### Create Amenities by business Id

Add amenities to a business.

* Require Authentication: true
* Require proper authorization: Business must belong to the current user
* Request
  * Method: POST
  * URL: /api/business/:businessId/amenities
  * Body:
    ```json
    {
          "Free-wifi": 1,
          "Take-out": 1,
          "Dine-in": 1
          "Delivery":1
          "Reservations":1
          "Vegetarian-friendly":1
          "Accepts Credit Cards":1
          "Accepts Apple Pay":1
          "Accepts Android Pay":1
          "Public Restrooms":1
          "Kid friendly":1
          "Outdoor seating":1
          "Large-group friendly":1
          "Offers Catering":1
          "Wheelchair accessible":1
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "Free-wifi": 1,
          "Take-out": 1,
          "Dine-in": 1
          "Delivery":1
          "Reservations":1
          "Vegetarian-friendly":1
          "Accepts Credit Cards":1
          "Accepts Apple Pay":1
          "Accepts Android Pay":1
          "Public Restrooms":1
          "Kid friendly":1
          "Outdoor seating":1
          "Large-group friendly":1
          "Offers Catering":1
          "Wheelchair accessible":1
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }
    ```

### Update Amenities by business Id

Update amenities to a business.

* Require Authentication: true
* Require proper authorization: Business must belong to the current user
* Request
  * Method: PUT
  * URL: /api/business/:businessId/amenities
  * Body:
    ```json
    {
          "Free-wifi": 1,
          "Take-out": 1,
          "Dine-in": 1
          "Delivery":1
          "Reservations":1
          "Vegetarian-friendly":1
          "Accepts Credit Cards":1
          "Accepts Apple Pay":1
          "Accepts Android Pay":1
          "Public Restrooms":1
          "Kid friendly":1
          "Outdoor seating":1
          "Large-group friendly":1
          "Offers Catering":1
          "Wheelchair accessible":1
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "Free-wifi": 1,
          "Take-out": 1,
          "Dine-in": 1
          "Delivery":1
          "Reservations":1
          "Vegetarian-friendly":1
          "Accepts Credit Cards":1
          "Accepts Apple Pay":1
          "Accepts Android Pay":1
          "Public Restrooms":1
          "Kid friendly":1
          "Outdoor seating":1
          "Large-group friendly":1
          "Offers Catering":1
          "Wheelchair accessible":1
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }

## FEATURE 3: REVIEWS

### Get all Reviews by Business Id

Returns all reviews by Business

Returns all the reviews that belong to a Business specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/business/:businessId/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "businessId": 1,
          "review": "This was an awesome Business!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "Images": [
            {
              "id": 1,
              "reviewId": 1,
              "url": "image url"
            }
          ],
        }
      ]
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Review for a Business based of business id

Create and return a new review for a Business specified by id

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/businesses/:businessId/reviews
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "This was an awesome Business!",
      "stars": 5,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "businessId": 1,
      "review": "This was an awesome Business!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "review": "Review text is required",
        "stars": "Stars must be an integer from 1 to 5",
      }
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Review from the current user already exists for the Business
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already has a review for this Business",
      "statusCode": 403
    }
    ```


### Edit a Review


Update and return an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: PUT
  * URL: /api/reviews/:reviewId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "This was an awesome Business!",
      "stars": 5,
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
      "userId": 1,
      "businessId": 1,
      "review": "This was an awesome Business!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "review": "Review text is required",
        "stars": "Stars must be an integer from 1 to 5",
      }
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Review

Delete an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/reviews/:reviewId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

### Add an Image to a Business based on the Businesses' id

Create and return a new image for a business specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/businesses/:businessId/images
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "image url",
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }
    ```

### Add an Image to a Review based on the Review's id

Create and return a new image for a review specified by id.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: POST
  * URL: /api/reviews/:reviewId/images
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "image url",
    }

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "reviewId": 1,
      "url": "image url",
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Cannot add any more images because there is a maximum of 10
  images per resource
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Maximum number of images for this resource was reached",
      "statusCode": 403
    }
    ```


### Delete an Image by Id

Delete an existing image.

* Require Authentication: true
* Require proper authorization: Image must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/images/:imageId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find an Image with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Image couldn't be found",
      "statusCode": 404
    }
    ```
