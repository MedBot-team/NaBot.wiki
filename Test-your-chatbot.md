## Test without authentication
```
curl --location --request POST 'http://localhost:5005/webhooks/rest/webhook' \
--header 'Content-Type: application/json' \
--data-raw '{
    "message" : "Can you give me dosage information of Abilify?",
    "sender" : "default"
}'

```

## Test with authentication token
Use your token instead of SOME_RANDOM_STRING. 

```
curl --location --request POST 'http://localhost:5005/model/parse?token=SOME_RANDOM_STRING' \
--header 'Content-Type: application/json' \
--data-raw '{
    "text" : "Can you give me dosage information of Abilify?"
}'

```

```
curl --location --request GET 'localhost:5005/conversations/default/tracker?token=SOME_RANDOM_STRING' \
--header 'Content-Type: application/json' \
--data-raw '{
    "text" : "Can you give me dosage information of Abilify?"
}'

```