### 1. Create README, setup Dockerfile, and host on Heroku (04/02/2020)

### 2. New account creation, login, and guest/demo login (04/03/2020, 2 days)
* Users can sign up, log in, and log out
* Users can use a demo login to try out the site
* Users can only use splash page and see the creators page without logging in
* Logged in users can't return to the splash page

### 3. Sidebar (04/05/2020, 2 days)
* Displays user information including the mastery points
* Has a reset button where users can reset their mastery points
* List categories so users can select which quiz to take
* Keeps track of answered questions while taking quiz

### 4. Mastery Points (04/07/2020, 2 days)
* Increases by 10 points for each correct question
* Decreases by 10 points for each incorrect question
* Mastery points won't go below zero points even if answered incorrectly
* Resets to 0 when user clicks reset button on sidebar
* Points persists even after closing session
* Points are unique to individual users

### 5. Categories (04/09/2020, 2 days)
* 6 different categories to choose from
* Logged in users can choose a category from homepage or sidebar to take a quiz
* Each category has it's own quiz tracker for the amount of answered questions

### 6. Questions (04/11/2020, 2 days)
* 10 questions per category
* 4 options per question
* Questions and options are shuffled every time a category is selected
* Questions are specific to the category
