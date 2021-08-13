## Test without authentication
```
curl --location --request POST 'http://localhost:5005/webhooks/rest/webhook' \
--header 'Content-Type: application/json' \
--data-raw '{
    "message" : "Can you give me dosage information of abilify?",
    "sender" : "default"
}'

```

## Test with authentication token
Use your token instead of SOME_RANDOM_STRING. 

```
curl --location --request POST 'http://localhost:5005/model/parse?token=SOME_RANDOM_STRING' \
--header 'Content-Type: application/json' \
--data-raw '{
    "text" : "Can you give me dosage information of abilify?"
}'

```

```
curl --location --request GET 'localhost:5005/conversations/default/tracker?token=SOME_RANDOM_STRING' \
--header 'Content-Type: application/json' \
--data-raw '{
    "text" : "Can you give me dosage information of abilify?"
}'

```

## Chat with UI
Open the following URL in your browser:
```
localhost:8501
```

![MedBot UI](https://user-images.githubusercontent.com/24594649/128654430-b88ba8f1-5568-4fdc-9c8e-6075fc514af8.png)