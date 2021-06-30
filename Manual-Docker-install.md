## Manual Install of SELKS on docker

If the ``.easy-setup.sh`` script failed, we suggest you try installing SELKS manually.
Don't worry, It won't be long

### Prerequisites

Make sure that git, curl and time are installed on your system

### 1. Install Docker

[How to install docker](https://docs.docker.com/engine/install/)

[Make docker available to the user](https://docs.docker.com/engine/install/linux-postinstall/)

#### Test docker
```bash
docker run --rm hello-world
```

### 2. Installing Docker-Compose

[How to install docker-compose](https://docs.docker.com/compose/install/)


### 3. Install Portainer (optional)

```bash
docker volume create portainer_data
docker run -d -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce --logo "https://www.stamus-networks.com/hubfs/stamus_logo_blue_cropped-2.png"
```

### 4. Install SELKS

#### Download SELKS
```bash
git clone https://github.com/StamusNetworks/SELKS.git
cd SELKS/docker/
```

#### Prepare environement variables for docker-compose
```bash
echo "COMPOSE_PROJECT_NAME=SELKS" > .env
echo "INTERFACES= -i eth0 -i eth1" >> .env
```

#### Generate django key and add it to env variables
```bash
output=$(docker run --rm -it python:3.8.6-slim-buster /bin/bash -c "python -c \"import secrets; print(secrets.token_urlsafe())\"")
echo "SCIRIUS_SECRET_KEY=${output}" >> .env
```

#### Generate SSL certificates
```bash
docker run --rm -it -v ./containers-data/nginx/ssl:/etc/nginx/ssl nginx openssl req -new -nodes -x509 -subj "/C=FR/ST=IDF/L=Paris/O=Stamus/CN=SELKS" -days 3650 -keyout /etc/nginx/ssl/scirius.key -out /etc/nginx/ssl/scirius.crt -extensions v3_ca && echo "SUCCESS" || echo "ERROR"
```

#### Pulling and building docker images
```bash
docker-compose pull
docker-compose build
```

#### Starting SELKS
```bash
docker-compose up -d
```