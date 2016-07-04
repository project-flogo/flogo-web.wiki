## JSON
[flow.json](https://github.com/TIBCOSoftware/flogo-web/raw/docs/test/query-a-pet-with-log/query-a-pet-with-log.json) (Right click and save as)

## Description
Get a pet with given petId with logging (petId is configured in the activity.)

## Flow
![](https://cloud.githubusercontent.com/assets/7562719/15156091/44148da4-169a-11e6-9950-8d5859e7149f.png)

## Steps
- add trigger `tibco-rest`
- add activity `tibco-log`
    - rename to `log start`
    - set `message` to `Start logging…`
    - set `flowInfo` to `True`
    - set `addToFlow` to `True`
    - save
- add activity `tibco-rest`
    - rename to `pet query`
    - set `method` to `GET`
    - set `uri` to `http://petstore.swagger.io/v2/pet/:petId`
    - set `pathParams` to `{"petId":"222"}`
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
- edit `pet query` activity
    - change `pathParams` to `{"petId":"111"}`
    - save
    - run from tile
    - run from trigger
