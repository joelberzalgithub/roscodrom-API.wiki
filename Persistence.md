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
- **matchId**: Unique identifier for matches.
- **dictionaryId**: Identifier referencing the dictionary used in the match.
- **letters**: Array of letters used in the match.
- **words**: Array of words formed during the match.
- **userScores**: Object containing user scores in the match.
- **startDate**: Date and time when the match started.
- **endDate**: Date and time when the match ended.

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
