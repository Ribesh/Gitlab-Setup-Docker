# GITLAB in RHEL (Docker)

## Pre-requities for DOCKER

### Install Docker

#### Uninstall Older Version
```bash
sudo yum remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-engine
```

#### Install using RPM Repository
```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

#### Install Docker Engine, Containered, Docker Compose
```bash
sudo yum install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

#### Start & Enable Docker
```bash
sudo systemctl start docker
sudo systemctl enable docker
```

#### Verify Docker installation successful 
```bash
sudo docker version

sudo docker run hello-world
```

### Install Docker Compose
```bash
sudo dnf install -y curl unzip

sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose
```


#### Verify Docker Compose Version
```bash
sudo docker compose version
```


## Pre-requities for Gitlab

### Export GITLAB_HOME Variable
```bash
vi ~/.bashrc

#Change location as per need
export GITLAB_HOME=/home/ribesh/gitlab  

source ~/.bashrc
echo $GITLAB_HOME
```

## Docker Compose for Gitlab Community Edition
```bash
vi gitlab-ce.yml
```
```bash
version: '3.6'
services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab
    restart: always
    hostname: 'gitlab.casinternalad.local'  #Change as required
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        # Add any other gitlab.rb configuration here, each on its own line
        external_url 'https://gitlab.casinternalad.local'  # change as required

    ports:
      - '80:80'
      - '443:443'
      - '2222:22'           #Change PORT to 2222 since PORT 22 is used for ssh
      - '5050:5050'         #Container Registry Port

    volumes:
      - '$GITLAB_HOME/config:/etc/gitlab'
      - '$GITLAB_HOME/logs:/var/log/gitlab'
      - '$GITLAB_HOME/data:/var/opt/gitlab'
    
    shm_size: '256m'
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

#### Run the Compose file
```bash
sudo -E docker compose -f gitlab-ce.yml up -d
```

## Docker Compose for Gitlab Runner
```bash
vi gitlab-runner.yml
```

```bash
version: "3.5"

services:
 dind:
   image: docker:20-dind
   restart: always
   privileged: true
   environment:
     DOCKER_TLS_CERTDIR: ""
   command:
     - --storage-driver=overlay2
   volumes:
     - ./data/dind/docker:/var/lib/docker

 runner:
   restart: always
   image: gitlab/gitlab-runner:alpine
   container_name: runner
   volumes:
     - ./config:/etc/gitlab-runner:z
     - ./data/runner/cache:/cache
       ###- /var/run/docker.sock:/var/run/docker.sock
   environment:
     - DOCKER_HOST=tcp://dind:2375
   extra_hosts:
     - "gitlab.cas.com.np:172.17.0.1"
```

#### Run the Compose file
```bash
sudo -E docker compose -f gitlab-runner.yml up -d
```

## Update Configurations in gitlab.rb file
```bash
vi /gitlab/config/gitlab.rb
``` 

### FOR URL
```bash
# For URL
external_url 'https://gitlabcbs.ebl.com.np'
```

### FOR Container Registry
```bash
# For Container Registry
registry_external_url 'https://gitlabcbs.ebl.com.np:5050'
```

### TO Disable KAS
```bash
# Disable KAS
gitlab_kas['enable'] = false
```

### Disable Prometheus
```bash
# To completely disable prometheus, and all of it's exporters, set to false
prometheus_monitoring['enable'] = false
```
### Apply Changes
```bash
# Run the below command
docker exec -it gitlab gitlab-ctl reconfigure
```

## Certificates
### SSL Certificates
- Copy the Certificates of extension ```.crt``` and ```.key``` in ```/gitlab/config/ssl``` location
- Rename the Certificates to ```gitlab.crt``` and ```gitlab.key```
- Update the ```gitlab.rb``` file in ```/gitlab/config/``` location
 
```bash
nginx['ssl_certificate'] = "/etc/gitlab/ssl/gitlab.crt"
nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/gitlab.key"
```

#### Apply changes
```bash
docker exec -it gitlab gitlab-ctl reconfigure
```

## ISSUES Troubleshooting
### Error 1
While registering a runner


![Screenshot_1](images/Issue1.png)


- Copy the ```ca.crt``` certificate in the gitlab-runner container
- Go to path ```/gitlab/config```

```bash
cd /gitlab/config
```

NOTE - docker cp local-folder <container_id>:/<location>

```bash
docker cp ssl gitlab-runner:/etc/gitlab-runner/

docker exec -it gitlab-runner bash

cp /etc/gitlab-runner/ssl/ca.crt /usr/local/share/ca-certificates/

update-ca-certificates
```

### Error 2
Container Registry

![Screenshot_2](images/Issue2.png)


```bash
vi /etc/docker/daemon.json

{ 
"insecure-registries": ["gitlabcbs.ebl.com.np:5050"] 
}

sudo systemctl restart docker
```

### Error 3
Gitlab.rb

For container registry to be secure:

![Screenshot_2](images/solution3.png)


###  Error 4

Problem
![Issue_Screenshot_4](images/issue4.jpg)

Solution

![Screenshot_2](images/solution4.png)



