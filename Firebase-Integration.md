# Purpose
To provide a scalable, secure, and efficient backend service for the "Food Sharing" application.

# Components:

1. Authentication: Utilizes Firebase Authentication for user sign-in and registration processes. Supports multiple authentication providers and manages user sessions.
2. Firestore Database: A NoSQL database for storing and retrieving application data in real-time. It handles food item listings, user profiles, and other dynamic data.
3. Storage: Manages the storage and retrieval of files, especially for user-uploaded images of food items.
4. Cloud Functions: Serverless functions that run backend code in response to events triggered by Firebase features and HTTPS requests.
Security Rules:

Firestore and Storage have custom security rules to ensure data privacy and authorized access.
Data Structure:

# Detailed schema:

## Users
### Represents registered users of the application.

### Fields:

- userId (string): Unique identifier for the user.
- username (string): User's chosen username.
- email (string): User's email address.
- profilePicture (string, optional): URL to the user's profile picture.
- joinedDate (timestamp): Date the user joined the platform.
- location (geopoint, optional): Geographical location of the user.

## Food Items: 
### Represents food items posted by users.
### Fields:
- foodId (string): Unique identifier for the food item.
- userId (string): ID of the user who posted the item.
- title (string): Title or name of the food item.
- description (string): Description of the food item.
- category (string): Category of the food (e.g., fruits, vegetables, dairy).
- quantity (number): Quantity of the item available.
- expiryDate (timestamp, optional): Expiry date of the food item.
- imageURL (string, optional): URL to the image of the food item.
- postedDate (timestamp): Date when the item was posted.
- location (geopoint): Geographical location where the item is available.