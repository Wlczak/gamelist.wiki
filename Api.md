# Formating

To make an api call you first need a properly formated array.
Your call array has to alway have the [requestType] key. This tells the api how to process the api call.

To make an api call you need to make a JSON server request on /api

## Request types



- [string queryType] :
  - "privateList"

## dbQuery - privateList

### request

- [int listId]
- [int accessToken] - user verification

### response

- [string listName]
- [array tasks] :
  - [string taskContent]
  - [int taskPointScore]
