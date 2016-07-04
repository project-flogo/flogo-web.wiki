## JSON

[pet.query.json](https://github.com/TIBCOSoftware/flogo-web/raw/docs/test/query-pet/pet.query.json) (Right click and save as)

## Description
Get a pet with given petId with logging (petId is configured in the trigger.)

## Flow
![](https://cloud.githubusercontent.com/assets/7562719/15155643/451c418a-1698-11e6-8191-4cbf1a6f99aa.png)

## Steps
- add trigger `tibco-rest`
    - set `pathParams` to `{"petId":"222"}`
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
    [{
      "type": 1,
      "mapTo": "pathParams",
      "value": "tibco-rest.pathParams"
    }]
    ```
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
- edit `pet query` activity
    - change `pathParams` to `{"petId":"111"}`
    - save
    - run from tile
    - run from trigger
