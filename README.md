# Tweets Backend API
- This is a layered Node.js/Express.js REST API Built using Node.js,Express.js,MongoDB,Mongoose,Zod Validator for validating request body,Cloudinary+Multer for media upload

- It's developed around CRUD operations of Tweets Module only for practicing purpose
- I have read,updated And deleted Tweets using ID
- I have also done the API Versoning by dividing api route in v1 and v2 routes
## Tech Stack
- **RunTime & Framework** : Node.js,Express.js
- **Database & ODM** :  MongoDB,Mongoose
- **Media uploads** : Cloudinary+Multer
- **Validation** : Zod Validator
- **Other Tools**: Git,GitHub,VS Code,Postman

## Architecture
- I divided logic of This API into multiple layers like(Routes,Validator,Controller,Service,Repository)to separately handle the HTTP request & response ,business logic and database operations
- The typical flow of this API is
`Routes(v1/v2)->Validator(Zod Validator)->Controller->Service->Repository->Mongoose Model->Database`

## The Reason Behind Choosing Layered Architecture:
- Instead of writing everything in controller. I write business logic in Service layer and Database operations in Repository layer so controller remains light and it only  handles HTTP Request & Response. 

- The Layered Architecture makes it easy to find bug or error and fix it and it makes it easy to manage and update code

## Key Features
- **Mongoose Schema** :  Created mongoose schema with fields body and images with proper constraint applied on body like (required,trim,maxlength) and images default to null (Note :images field is a string field so it can store only one image url in Database)
- **Zod Validator** : Validated Request Body through Zod Validator using Zod Schema 
which apply constraint like Request Body must be an object it must include body field which must accept value as a string and string must be 1 to 200 character long

- **Image Upload** : Uploaded image to cloudinary Using Cloudinary+Multer
- **Centralized Response** : created responses.js file in utils folder and defined success response and error response function in it and used that responses in all the files (mostly in controller files) that can send error aur success response to client and it gives consistent API responses for all end points 

## Getting Started

**Prerequisites**
- [Node.js](https://nodejs.org/) (download latest for better future use)
- MongoDB (local instance or MongoDB Atlas)
- create free account on Cloudinary to test image upload

1. **Clone git repository**
```bash
git clone https://github.com/Mayur1822/Twiter_app_2026.git
```
2. **Install dependencies**
```bash
npm install
```
3. **Create .env file**
```env
PORT=3000
MONGO_URL=your_mongodb_connection_string
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```
4. **Start Server**
```bash
npm start
```