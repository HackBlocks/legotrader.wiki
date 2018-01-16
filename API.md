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
`https://localhost:8080/listins?_id=5a5d4b287a813f83b4332760` GET
returns an array of listings. The results can be filtered by _id, category, zip code, or legoSetCode


#### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| ___id__ |  The id of the listing | String | 5a590b8868bfac731cec4d85 | false |
| __category__  |  The category name from the manufacturer  |  String  | Star Wars | false |
| __zipCode__  |  The zip code of where the lego sets are located  |  String  | 20000 | false |
| __legoSetCode__  |  The Lego set code for the listing  |  String  | P42F36 | false |


#### Request Format to get a specific listing
```JSON
{
  "_id": "5a590b8868bfac731cec4d85"
}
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
{
  "category": "Star Wars"
}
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

## Delete a Listing

`/listings` DELETE

#### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| ___id__ |  The id of the listing to be deleted | String | 5a590b8868bfac731cec4d85 | true |


#### Request Format
```JSON
{
  "_id": "5a590b8868bfac731cec4d85"
}

```
#### Response Format

`status: 201`


