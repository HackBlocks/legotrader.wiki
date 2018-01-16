# API

## New Listing

`/listings` POST

#### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| __title__  |  The title of the listing  |  String  | City Scapes | true |
| __description__  |  The description of the listing  |  String  | A beautiful set from the latest collection... | false |
| __condition__  |  The condition of the listing  |  String  | Used | false |
| __category__  |  The category of the listing  |  String  | Batman | true |
| __username__  |  The name of the user creating the listing  |  String  | Gerty Smith | true |
| __email__  |  The email address of the user that created the listing  |  String  | me@example.com | true |
| __zipCode__  |  The zip code of where the lego set is located  |  String  | 20000 | true |
| __legoSetCode__  |  The Lego set code for the listing  |  String  | P42F36 | false |
| __imageUrl__  |  An image URL of the listing  |  String  | http://aws.com/bucket/images/listing/1/1.jpg | false |
#### Request Format
```JSON
{
    "title": "Star Wars Boba Fett",
    "description": "Brand new. My kid wanted Batman.",
    "condition": "New",
    "category": "Star Wars",
    "username": "SuburbanDad",
    "email": "bob@bob.com",
    "zipCode": "52645",
    "legoSetCode": "4D1F56",
    "imageUrl": "http://aws.com/bucket/images/listing/1/3.jpg"
}

```
#### Response Format

`status: 200`
```JSON
{ 
    "_id" : "5a5d4b287a813f83b4332760",
    "title" : "Batman Beyond",
    "description" : "Batman Beyond set",
    "condition" : "used",
    "category" : "batman",
    "username" : "Gerty Smith",
    "email" : "gerty@bestbuds.com",
    "zipCode" : "55105",
    "legoSetCode" : "13452",
    "imageUrl" : "",
    "createdAt" : "2018-01-16T00:45:28.919Z",
    "__v" : 0 
}
```


## Get Listings
/listings GET returns an array of listings. The results can be filtered by _id, category, zip code, or legoSetCode


#### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| ___id__ |  The id of the listing | String | 5a590b8868bfac731cec4d85 | false |
| __category__  |  The category name from the manufacturer  |  String  | Star Wars | false |
| __zipCode__  |  The zip code of where the lego sets are located  |  String  | 20000 | false |
| __legoSetCode__  |  The Lego set code for the listing  |  String  | P42F36 | false |


#### Request Format to get a specific listing
```JSON
"http://localhost:8080/listings/?_id=5a5d4b287a813f83b4332760"
```

#### Response Format

`status: 200`
```JSON
[
    {
        "_id": "5a590b8868bfac731cec4d85",
        "title": "Star Wars Boba Fett",
        "description": "Brand new. My kid wanted Batman.",
        "condition": "New",
        "category": "Star Wars",
        "username": "SuburbanDad",
        "email": "bob@bob.com",
        "zipCode": "52645",
        "legoSetCode": "4D1F56",
        "imageUrl": "http://aws.com/bucket/images/listing/1/3.jpg",
        "__v": 0,
        "createdAt": "2018-01-12T19:24:56.463Z"
    }
]
```

#### Request Format to get listings from a category
```JSON
"http://localhost:8080/listings/?category=Star+Wars"
```

#### Response Format

`status: 200`
```JSON
[
    {
        "_id": "5a590b8868bfac731cec4d85",
        "title": "Star Wars Boba Fett",
        "description": "Brand new. My kid wanted Batman.",
        "condition": "New",
        "category": "Star Wars",
        "username": "SuburbanDad",
        "email": "bob@bob.com",
        "zipCode": "52645",
        "legoSetCode": "4D1F56",
        "imageUrl": "http://aws.com/bucket/images/listing/1/3.jpg",
        "__v": 0,
        "createdAt": "2018-01-12T19:24:56.463Z"
    },
    {
        "_id": "5a590b4868bfac731cec4d84",
        "title": "Star Wars Luke's Island",
        "description": "Brand new. My kid wanted Batman.",
        "condition": "New",
        "category": "Star Wars",
        "username": "SuburbanDad",
        "email": "bob@bob.com",
        "zipCode": "52645",
        "legoSetCode": "444F56",
        "imageUrl": "http://aws.com/bucket/images/listing/1/2.jpg",
        "__v": 0,
        "createdAt": "2018-01-12T19:23:52.845Z"
    }
]
```


## To Deploy the app
1. In the root directory of your app run ```npm install```
2. Sign up for a SendGrid account and take note of the username and password that you used to login to the site.
3. Sign in to Amazon Web Services. Locate and take note of your (IAM) credentials (API key and secret).
4. Create a bucket on AWS S3 with public read access. Keep track of the bucket name. Make sure you set up CORS permissions (https://devcenter.heroku.com/articles/s3-upload-node).
5. Sign up for a free Heroku account.
6. Create an empty app on Heroku (https://devcenter.heroku.com/articles/deploying-nodejs).
7. Add the mLab MongoDB add-on to Heroku (https://elements.heroku.com/addons/mongolab).
8. In the root of your app change the name of config.example.js to config.js. You can update your local variables here.
9. Set Heroku environment variables (from the Heoku CLI) for the following variables:
- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
- S3_BUCKET
- SENDGRID_PASSWORD
- SENDGRID_USER
- MONGODB_URI (this should've already been added by the mLab add-on).
10. (This is a hack) Run ```npm run react-server```. Stop the server by pressing Ctrl + C. This will create a bundle.js file.
11. Commit and push your app code to Heroku (https://devcenter.heroku.com/articles/deploying-nodejs)
## To run the app locally
1. In the root directory of your app run ```npm install```
2. Sign up for a SendGrid account and take note of the username and password that you used to login to the site.
3. Sign in to Amazon Web Services. Locate and take note of your (IAM) credentials (API key and secret).
4. Create a bucket on AWS S3 with public read access. Keep track of the bucket name. Make sure you set up CORS permissions (https://devcenter.heroku.com/articles/s3-upload-node).
5. In the root of your app change the name of config.example.js to config.js. You can update your local variables here.
6. Start the React server by running ```npm run react-server```
7. Start the node server by running ```npm run server-dev```

## Next Phase Features
* User Login
* User Account management
* OAuth via Passport
* Allow users to create, read, update, delete listings
* Dynamic searching 
* Page refresh capability
* Allow multiple categories for a listing
* Use mapping API to utilize location information 
* Chat 
* “Build” meetups
* Enhanced UI
* More robust form validation

