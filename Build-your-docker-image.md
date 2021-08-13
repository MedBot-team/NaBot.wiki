# Rasa Medical Chatbot

## Installation guide

### **Clone Rasa branch**
```
git clone https://github.com/arezae/chatbot --branch rasa --single-branch --depth 1
```

### **Directory tree**

To run the Rasa chatbot, we need to run actions-server and chatbot-server separately. So we've separated actions, datasets, and chatbots from each other.

Action-Server will contain actions and datasets, and Rasa-Server will contain the chatbot model and its autocorrect component.

```
production/
├── action-server
│   ├── actions
│   └── docker
├── mysql-server
├── rasa-server
│   ├── autocorrect
│   ├── docker
│   └── rasa
│       ├── data
│       ├── models
│       ├── tests
│       └── train_test_split
└── streamlit-server
    └── streamlit
```

In the rest of the document, we will build separated images for actions and rasa and then run them together.

### **Genrate token**
1. Generate password for MySQL database and token for requests authentication. You can do this manually or use the *urandom* device file.
```
for i in TOKEN MYSQL_ROOT_PASSWORD; do echo $i=$(tr -dc A-Za-z0-9 </dev/urandom | head -c 20); done > production/.env
```

Now add MySQL user, database name, host, and tables name to the `.env` file. For example:
```
printf 'RASA_SERVER_URL=http://rasa:5005/webhooks/rest/webhook\nSQL_USER=root\nHOST=db\nMYSQL_DATABASE=datasets\nDRUG_TABLE=drugs\nLAB_TABLE=labs' >> production/.env
```

Check your token:
```
$ cat production/.env
TOKEN=SOME_RANDOM_STRING
MYSQL_ROOT_PASSWORD=SOME_RANDOM_STRING
RASA_SERVER_URL=http://rasa:5005/webhooks/rest/webhook
SQL_USER=root
HOST=db
MYSQL_DATABASE=datasets
DRUG_TABLE=drugs
LAB_TABLE=labs
```

### **Choose your Dockerfile**

2. Default Dockerfile is Slim-based. But you can choose other Dockerfiles in the `docker` directory. For example for the rasa-based images:

```
cp production/rasa-server/docker/Dockerfile-Rasa production/rasa-server/Dockerfile
cp production/action-server/docker/Dockerfile-Rasa production/action-server/Dockerfile
```

### **Review docker-compose file**

3. In the case of using an old version of docker-compose or docker-engine, you might need to add the `version` key, on top of the `docker-compose.yml` file. For example in the case of the `1.25.0` version of `docker-compose`, you need to add `version: "3.7"` or `version: "3"` on top of your docker-compose file like this:
```
version: "3.7"
services:
  rasa:
    build:
      context: ./rasa-server
      dockerfile: Dockerfile
      args:
        - VERSION=v0.1.0
.
.
.
```

4. Also the version of the **model weights** you want to use, can be assigned by the `VERSION` argument in the docker-compose file. This will download the `VERSION.tar.gz` file from Dropbox while building Docker images.

   Please note that, if you want to use the special version of our bot, you should clone that version alongside assigning that version as the `VERSION` argument in the docker-compose file. you can find out available versions [here](https://github.com/arezae/chatbot/releases)

### **Build an image**

5. Build a *rasa chatbot and action server* images

```
docker-compose -f production/docker-compose.yml build
```

### **Make containers and run images**

6. Run *docker-compose* to start and run the chatbot and its actions together in an isolated environment
```
docker-compose -f production/docker-compose.yml up -d
```
### **Test your chatbot**
7.  with the examples in [Test your chatbot page](https://github.com/arezae/chatbot/wiki/Test-your-chatbot)

### **Monitor the chatbot**

8. Check for errors and warnings in logs
```
docker-compose -f production/docker-compose.yml logs -f -t
```

9. Monitor a live stream of containers resource usage statistics
```
docker stats
```

---

## In removing the chatbot case

10. Stop and remove chatbot containers
```
docker-compose -f production/docker-compose.yml down
```
