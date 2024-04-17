# Data Persistence

In order to persist our application data, we use an embedded MongoDB Docker container.

***

## MongoDB collections preview

### Users
* userId
* nickname
* email
* phoneNumber
* avatar
### Dictionaries
* dictionaryId
* language
* words
### Matches
* matchId
* dictionaryId
* letters
* words
* userScores
* startDate
* endDate
### Actions
* actionId
* actionTypeId
* userId
* matchId
* timestamp
* actionData
### Action Types
* actionTypeId
* name
* description

