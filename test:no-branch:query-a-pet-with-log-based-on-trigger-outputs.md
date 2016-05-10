Get a pet with given petId with logging (petId is configured in the trigger.)

- add trigger `tibco-rest`
    - set `pathParams` to `{"petId":"111"}`
- add activity `tibco-log`
    - Rename to `log start`
    - set `message` to `Start logging…`
    - set `flowInfo` to `True`
    - set `addToFlow` to `True`
    - save
- add activity `tibco-rest`
    - Rename to `pet query`
    - set `method` to `GET`
    - set `uri` to `http://petstore.swagger.io/v2/pet/:petId`
    - save
- add `transform` to `pet query`

    ```json
    [ {
      "type": 1,
      "mapTo": "pathParams",
      "value": "tibco-rest.pathParams"
    } ]
    ```

    - save
- add activity `tibco-log`
    - Rename to `log pet`
    - set `flowInfo` to `True`
    - set `addToFlow` to `True`
    - save
- add `transform` to `log pet`

    ```json
    [ {
      "type": 1,
      "mapTo": "message",
      "value": "pet-query.result.name"
    } ]
    ```

    - save
- run from trigger
- edit the trigger
    - change `pathParams` to `{"petId":"222"}`
    - save
    - run from trigger