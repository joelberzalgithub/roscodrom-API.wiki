# Data Persistence

## MongoDB Collections Preview

### Users
This collection stores registered user's data.
Follow's the following structure:

![image](https://github.com/joelberzalgithub/roscodrom-API/assets/145363069/2c7606c5-9890-4fbb-a984-a672227fc1e6)

Where:
- **avatar**: Is the user's avatar image in base64.
- **api_key**: The user's key to interact with the API.
- **uuid**: The user's unique identifier.

***

### Dictionaries
This is the collection that stores the different language dictionaries.

![image](https://github.com/joelberzalgithub/roscodrom-API/assets/145363069/5cec9d33-18f4-4ab5-863f-fcc800f46a93)

***

### Matches
This is the collection that stores each match data.

![image](https://github.com/joelberzalgithub/roscodrom-API/assets/145363069/cea96fd1-19d0-44d1-a777-31bc356559fd)

Where:
- **userScores**: Array containing the scores each of the players obtained during the match.
- **startDate**: The timestamp when the match started.
- **endDate**: The timestamp when the match ended.

***

### Actions
Stores information about each of the API related actions done by a user.

![image](https://github.com/joelberzalgithub/roscodrom-API/assets/145363069/13362e77-017c-4216-91f7-6af7d9c13529)

Where:
- **actionType**: References the actionTypes collection, which stores detailed information about each of the actions that can be done using this API.
- **actionData**: Contains relevant information about the action when needed.

***

### Action Types
Defines each of the actions the user's can perform using this API.

![image](https://github.com/joelberzalgithub/roscodrom-API/assets/145363069/d97ed7a3-0126-488f-ac80-09913e08da35)

***
