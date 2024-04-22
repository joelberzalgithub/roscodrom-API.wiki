# Data Persistence

## MongoDB Collections Preview

### Users
This collection stores registered user's data.
- **userId**: Unique identifier for users.
- **nickname**: User's display name.
- **email**: User's email address.
- **phoneNumber**: User's phone number.
- **avatar**: URL or file path to user's avatar image.

![image](https://github.com/joelberzalgithub/roscodrom-API/assets/145363069/2c7606c5-9890-4fbb-a984-a672227fc1e6)

### Dictionaries
- **dictionaryId**: Unique identifier for dictionaries.
- **language**: Language of the dictionary.
- **words**: Array of words contained in the dictionary.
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
