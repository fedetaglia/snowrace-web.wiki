# API Version 1

Api for snowrace application

* [Create Race](#create-race)
* [Races List](#races-list)


##Create Race

Posts races to server.

**URL**

*POST*
``` 
http://....herokuapp.com/api/1/races
```

**Params**
```json

{ 
  "race" : { 
    "user_app_id" : "bla10",
    "race_result" : "dsadasdas da sjdiasd"
  }
}

```

**Response**

```
{
  "response": {
    "user_app_id": "bla10",
    "race_result": "dsadasdas da sjdiasd"
  }
}
```

## Races List

Get races list for specific user

**URL**

*GET*
``` 
http://....herokuapp.com/api/1/user/app_id/races
```
