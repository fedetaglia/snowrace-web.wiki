# API Version 1

Api for snowrace application

* [Create Races](#create-race)
* [Races](#orders)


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
    "user_app_id" : "123123",
    "race_result" : "dsadasdas da sjdiasd"
  }
}

```