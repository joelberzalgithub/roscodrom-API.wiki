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
- **userScores**: Array containing the scores each of the players obtained during the match
- **startDate**: The timestamp when the match started.
- **endDate**: The timestamp when the match ended.

***

### Actions
- **actionId**: Unique identifier for actions.
- **actionTypeId**: Identifier referencing the type of action performed.
- **userId**: Identifier referencing the user who performed the action.
- **matchId**: Identifier referencing the match associated with the action.
- **timestamp**: Date and time when the action occurred.
- **actionData**: Additional data related to the action.

### Action Types
- **actionTypeId**: Unique identifier for action types.
- **name**: Name of the action type.
- **description**: Description of the action type.
