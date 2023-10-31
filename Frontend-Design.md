# Pages high-level design
1. **HomePage.js**: includes an introduction brief guidance on our website, and some buttons.
2. **MyFoodPage.js**: includes the user's profile and the list of foods that are posted by the user.
3. **FoodDetail.js**: the detail page of a food.
4. **FoodsPage.js**: the food list page.
5. **EditProfilePage.js**: the page for modifying user info
6. **HistoryPage.js**: it should have two categories, one is a view of giving food and one is a view of getting food.
7. **PasswordForgetPage.js**: the page is for getting back the password
8. **SettingsPage.js**: includes reset password, deactivate the account, and adding other login methods like facebook.
9. **SigninPage.js**: sign in
10. **SignupPage.js**: sign up

## Pages low-level design
###  HomePage
> The HomePage component serves as the landing page for the Food Sharing platform. It provides an introduction to the platform, its purpose, and highlights its key features. The page is designed to be visually appealing and informative to encourage users to join and explore the platform.

* Structure
The HomePage is structured into multiple sections, each focusing on different aspects of the platform. 

The key sections are:

1. Introduction Section:
Description: This section introduces users to the Food Sharing platform, its purpose, and encourages them to join or find available foods.
Components:
Heading: Displays the platform's name and a short introductory message.
Description: Provides a brief description of the platform's purpose.
CTA Buttons: Allows users to either join the platform or find available foods.
Image: Illustrates the section with a relevant image.

2. Features Section:
Description: This section elaborates on the key features of the platform, emphasizing its security, ease of use, efficiency, and wide food variety.
Components:
Feature Cards: Each card represents a feature, providing an icon and a brief description of the feature.
Icons: Icons corresponding to each feature to enhance visual representation.

3. How It Works Section:
Description: This section explains the three-step process of using the platform, including finding food, requesting it, and meeting the owner.
Components:
Step Illustrations: Illustrative icons representing each step.
Step Description: Provides a brief explanation of each step in the process.


### MyFoodPage
> The MyFoodPage serves as a page for managing and displaying food items that are shared by the user. 

The key functionalities  include:

1. Displaying Food Information: The component displays food items with their titles, descriptions, and images
2. Managing Actions: It handles actions like adding, editing, and deleting food items, triggered by user interactions.
3. Snackbar Notifications: It provides snack bar notifications for success and error messages associated with different actions.
4. Integration with Firebase: The component interacts with Firebase to fetch food data and manage food images.

### SigninPage
> The SignInPage defines a React functional component that serves as a sign-in page for users to access the food sharing application. It leverages Firebase authentication services for handling user authentication through various providers, making the login process convenient and efficient.

The key functionalities  include:

1. User Authentication: It provides a sign-in interface for users, allowing them to log in or register.
2. Firebase Authentication: Utilizes Firebase authentication methods, including email and Google authentication, to authenticate users.
3. Redirect After Authentication: Upon successful authentication, the user is redirected to a specified page using signInSuccessUrl.
4. Responsive Design: Utilizes responsive design principles using Material-UI to ensure a seamless experience across devices.


### FindFoodsPage
> The FindFoodsPage serves as a page for looking up all available sharing foods nearby. 

The key functionalities  include:

1. Displaying Food overview information: The component displays food items with their titles, descriptions, distances, and images.
2. Sorting: all foods are sorted by distance in ascending.
4. Integration with Firebase: The component interacts with Firebase to fetch food data.
