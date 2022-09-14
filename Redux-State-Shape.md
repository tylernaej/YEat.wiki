```js
store = {
    session: {
        user: {
            id,
            firstName,
            lastName,
            email,
            phone
        },
    },
    businesses: {
        businessId: {
            businessData,
            Owner: {
                userData of the owner of the business
            },
            Images: [
                array of images uploaded to a group
            ],
            Amenities: {
                amenityData
            }
        }
    },
    reviews: {
        reviewId: {
            reviewData, 
            Business: {
                businessData for the business the review is attached
            },
            Reviewer: {
                userData for the User who created the review
            },
            Images: [
                array of images associated with the review
            ]
        }
    },
}
```