# UML Design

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