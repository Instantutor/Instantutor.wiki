# API Redesign

## GET Route(s)

### Get requests

A multipurpose route to get requests that can filter by the status and state. Optionally can get a specified number of requests, can choose requests only made by a certain user, and can send an abbreviated version of the request.

```
@route: GET api/request/
@access Public
@desc:  Gets a request, optionally can have query strings
    number (the number of requests you want to retrieve)
    abbreviated (boolean flag to say only certain data)
    user (requests made by a certain user)
@requires: Request body is of the following format
    {
        state: [
             String
        ],
        status: [
             String
        ]
    }
Must have a state field, and a status field within request body. Both fields must be a list of strings which are valid status and states.
@returns: A list of requests specified by the query string
    [
         {request A},
         {request B},
         ...
    ]
@throws: 400 if the statuses and states are invalid/not string/don't exist in the request body
```

## POST Route(s)

## PUT Route(s)

## DELETE Route(s)