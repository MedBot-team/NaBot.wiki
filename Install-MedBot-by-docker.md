# Install MedBot by docker

1. Install [docker-compose](https://docs.docker.com/compose/install/)

2. Create your token
```
echo TOKEN=$(tr -dc A-Za-z0-9 </dev/urandom | head -c 20) > .env
```

3. Create docker-compose file:
```
$ cat docker-compose.yml

services:
  rasa:
    image: medbot/medbot_server:latest
    container_name: chatbot-server
    restart: always
    ports:
      - 5005:5005
    volumes:
      - ./logs:/rasa-server/rasa/logs
    networks:
      - rasa-netowrk
    env_file:
      - .env
    command: [$TOKEN]
  app:
    image: medbot/action_server:latest
    container_name: action-server
    restart: always
    volumes:
      - ./logs:/action-server/logs
    networks:
      - rasa-netowrk
    expose: 
      - 5055 

networks:
  rasa-netowrk:
    driver: bridge
```

4. Enjoy your chatbot :wink: 
```
docker-compose -f docker-compose.yml up -d
```

5. [Test your chatbot](https://github.com/arezae/chatbot/wiki/Test-your-chatbot)