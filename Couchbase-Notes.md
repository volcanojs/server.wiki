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