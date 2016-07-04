JSON for directly importing: [try-find-pet.json](https://github.com/TIBCOSoftware/flogo-web/raw/docs/test/try-find-pet/try-find-pet.json) (Right click and save as)

Try to find a pet, if exist, delete it, if not exist, add one.

- add trigger `tibco-rest`
- add activity `tibco-log`
    - rename to `log start`
    - set `message` to `Start logging…`
    - set `flowInfo` to `True`
    - set `addToFlow` to `True`
    - save
- add activity `tibco-rest`
    - rename to `query a pet`
    - set `method` to `GET`
    - set `uri` to `http://petstore.swagger.io/v2/pet/:petId`
    - set `pathParams` to `{"petId":"222"}`
    - save
- add activity `tibco-log`
    - rename to `log pet query`
    - set `flowInfo` to `True`
    - set `addToFlow` to `True`
    - save
- add `transform` to `log pet query`

    ```json
    [ {
      "type": 1,
      "value": "query-a-pet.result",
      "mapTo": "message"
    } ]
    ```

    - save
- add a branch from `query a pet`
    - set condition to `query-a-pet.result.code == 1`
- add activity `tibco-rest`
    - rename to `create the pet`
    - set `method` to `POST`
    - set `uri` to `http://petstore.swagger.io/v2/pet`
    - set `content` to

        ```json
        {
          "id": 222,
          "category": {
            "id": 0,
            "name": "string"
          },
          "name": "222 ux doggie",
          "photoUrls": [ "string" ],
          "tags": [ {
            "id": 0,
            "name": "string"
          } ],
          "status": "available"
        }
        ```

    - save
- add activity `tibco-log`
    - rename to `log create pet`
    - set `flowInfo` to `True`
    - set `addToFlow` to `True`
    - save
- add `transform` to `log create pet`

    ```json
    [ {
      "type": 1,
      "value": "create-the-pet.result",
      "mapTo": "message"
    } ]
    ```

    - save
- add a branch from `query a pet`
    - set condition to ` query-a-pet.result.id == 222 `
- add activity `tibco-rest`
    - rename to `delete the pet`
    - set `method` to `DELETE`
    - set `uri` to `http://petstore.swagger.io/v2/pet/:petId`
    - set `pathParams` to `{"petId":"222"}`
    - save
- add activity `tibco-log`
    - rename to `log delete pet`
    - set `flowInfo` to `True`
    - set `addToFlow` to `True`
    - save
- add `transform` to `log delete pet`

    ```json
    [ {
      "type": 1,
      "value": "delete-the-pet.result",
      "mapTo": "message"
    } ]
    ```

    - save
- run from trigger
- run from trigger (again)
