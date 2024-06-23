# Backend requestTypes

## Request types

- [string queryType] :
  - "getList"
  - "removeTask"

## dbQuery - privateList

### request

- [int listId]
- [int accessToken] - user verification

### response

- [string listName]
- [array tasks] :
  - [string taskContent]
  - [int taskPointScore]
