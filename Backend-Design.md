# NoSQL Database Design
> The Cloud Firestore NoSQL database for the food sharing application is designed to store information about available food items that users are willing to share. This document provides an overview of the database structure, key fields, and their respective data types.

## Collection: foodItems
The food items collection stores individual food items shared by users. Each document within this collection represents a food item and contains the following fields:

- address (String): The address where the food is available.
- bestBeforeDate (Timestamp): The best before date of the food item.
- createDate (Timestamp): The date and time when the food item was created.
- description (String): A description of the food item being shared.
- imageBucket (String): The URL of the image associated with the food item, stored in Google Cloud Storage.
- pickupBeforeDate (Timestamp): The date and time by which the food item should be picked up.
- title (String): The title or name of the food item.
- uid (String): The unique identifier of the user who shared the food item.

## Sample Document
Here's a sample document structure representing a food item:
```{
  "address": "6043 S Para Way, Los Angeles, CA 90094",
  "bestBeforeDate": "2023-12-01T00:00:00Z",
  "createDate": "2023-10-15T19:17:58Z",
  "description": "Five boxes of premium pasta. These pasta boxes are very close to their expiration date, and I'd like to share them to ensure they are utilized and enjoyed before that time.",
  "imageBucket": "gs://food-sharing-16423.appspot.com/tybzTgbrJBMcXH7NtVVQ8Hyyxrj1/2023-10-15T19:17:58Z.jpg",
  "pickupBeforeDate": "2023-10-31T21:01:00Z",
  "title": "Pasta",
  "uid": "tybzTgbrJBMcXH7NtVVQ8Hyyxrj1"
}
```
## Usage
To use this database structure, developers can interact with the foodItems collection to retrieve, create, update, or delete food items shared by users. This structured approach ensures efficient management and sharing of food items within the application.


# UML
![UML](http://www.plantuml.com/plantuml/png/ZL5DQzj04BthLmmw9Mrow5MK49V8gI2uL9OBFOwqOtjXF-Jzi16b_xsxbhouSg7nmPgFcVVclNss3etpKcHxpWX8zcu0IR8bOxEi4sWjR2mP-9L1-7q47vAA5M2TuMftLLGeQLRkm_P9c_aqIUHYLjjoOztg5aBWlykwGyUrAk1jYgukQOO-p6-cQ6gWTtjIZeTfYgsx-m9QhGNXPLNmG4Lesc6fDRkxfNW0WunxMy1MQ7JteHDMFiVff-ptnQsO9hSSTs9-EvUu8pijLp5vcZgCR6Tu7xdczWJGKTRo72LP1uyga0m5SEN-PmxJIflHcKibk570I_XF0j9I4Y4mC7X6a-x4edP_bHF0cj1q---Up90m3Z5xvoCccnCkAI-JyWbpMM-gPdqEVvIlPRFuybQEwMkzg5PZ-BAewf_dw5lpjQmZLbGF-QSS7XyX_v2FxrL0hwsp3q2Cny-HqybciHN7aYF1PGjuH2wm5GJXk6TIp4ln1m00)



 key elements in the UML diagram:

1. **User Class**:
    - Represents a user of the surplus food-sharing website.
    - Attributes include **`userId`**, **`username`**, **`password`**, **`email`**, **`firstName`**, **`lastName`**, **`location`**, and **`userType`**.
    - Contains methods such as **`authenticateUser()`** for user authentication and **`listNearbyFood()`** for finding nearby food listings.
2. **Food Class**:
    - Represents a food listing posted by a user.
    - Attributes include **`title`**, **`images`**, **`description`**, **`foodType`**, **`quantity`**, **`location`**, **`donor`**, and **`date`**.
    - The **`images`** attribute is a list of images associated with the food listing.
    - The **`donor`** attribute represents the user who posted the food.
3. **Location Class**:
    - Represents a geographical location with attributes **`latitude`** and **`longitude`**.
4. **SearchQuery Class**:
    - Represents a search query for finding nearby food listings.
    - Contains attributes **`query`** (search text), **`location`** (a Location object), and **`radius`** (search radius).
5. **Enum FoodType**:
    - An enumeration representing different types of food, including "FRUITS," "VEGETABLES," "GRAINS," "DAIRY," and "OTHER."