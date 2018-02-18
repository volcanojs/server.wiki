1. Create Primary Index for a Bucket

    ```
    CREATE PRIMARY INDEX ON ${BUCKET_NAME} USING GSI;
    ```

2. Select Document by Document ID

    ```
    SELECT * FROM ${BUCKET_NAME} USE KEYS '${DOC_ID}';
    ```

3. Select Nested Key Value

    ```
    SELECT CHILD_KEY.SUB_CHILD_KEY FROM ${BUCKET_NAME} USE KEYS '${DOC_ID}';
    ```

4. Result: Select Anything (*, Key, Key.ChildKey) from Non-existing Document

    ```
    {
      "results": []
    }
    ```

5. Result: Select Non-existing Key from Existing Document

    ```
    [
      {}
    ]
    ```

-----

**Sample Data for 6, 7: Bucket `example`**

    ```
    // document ID: 1
    {
      "content": "this is the 1st document"
    }
    // document ID: 2
    {
      "content": "this is the 2nd document"
    }
    ```

6. SELECT {META(`example`).id:`example`}.* FROM `example`

    ```
    [
      {
        "1": {
          "content": "this is the 1st document"
        },
        "2": {
          "content": "this is the 2nd document"
        }
      }  
    ]
    ```

7. SELECT META(`example`).id,`example`.* FROM `example`
    ```
    [
      {
        "id": "1",
        "content": "this is the 1st document"
      },
      {
        "id": "2",
        "content": "this is the 2nd document"
      }
    ]
    ```

7. 