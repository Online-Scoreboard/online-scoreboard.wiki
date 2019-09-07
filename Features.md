## Key features must-to-have in first public version
* [User authentication system](#user-authentication-system)
* [User dashboard showing basic statistics (games played, games win, etc), User scoreboards (showing active and played games)](#user-dashboard)
* Internal scoring system based on users statistics and interactions
* Ability to generate new scoreboards
* Ability, for the creator of the scoreboard, to start and end the game
* Ability to share the scoreboards with other users
* Ability for other users to view and interact with the scoreboard in real-time
* Ability to create Tournaments or Challenges

### User authentication system
Pretty basic registration form for allowing new users to be signed in to the application.

Sign in a form showing the email address and password and possibly be integrated with Google and Facebook one-click sign in.

### User dashboard
After the authentication form, the user will land on its own user dashboard. The dashboard will display some basic statistics based on previous user interactions.
Example.
```
Welcome, Jack.
You've played 10 games so far but only win 1 match. Keep trying to improve your score.
Your score is 156. The best user matching the same number of played games has a current score of 950 points.
```

The dashboard will also display 2 buttons:
* New scoreboard
* Join game

#### New scoreboard
This will let the user create a new scoreboard

#### Join game
This will ask for a game-id composed of 3 unique memorable words (eg. worried_gray_ferret). 
The name will be unique and only generated after a user clicks on the `Create new scoreboard` and press start inside the game.

**Note:** The name generating system will consume the https://github.com/andreasonny83/unique-names-generator node library. A live example at https://rb1b4yr2r0.execute-api.us-east-1.amazonaws.com/dev/generate