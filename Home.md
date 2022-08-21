# Installation of Docker ERPNext CustomApps
# Let's get Start

**Configure A records:**
* Add A record for portainer.excelbd.com pointing the public IP
* Add A record for traefik.excelbd.com pointing the public IP
* Add A record for erp.com pointing the public IP
* Add A record for rma.excelbd.com pointing the public IP
* Add A record for warranty.excelbd.com pointing the public IP

**Install Ubuntu Server with Docker Swarm Mode**

```
//Use root user 
sudo su
apt update && apt upgrade -y
apt install openssh-server
ufw allow ssh
systemctl status ssh
init 6
```
**Starting the docker swarm installation**
```
export USE_HOSTNAME=docker.excelbd.com
echo $USE_HOSTNAME > /etc/hostname
hostname -F /etc/hostname
apt update && apt upgrade -y
apt install curl
curl -fsSL get.docker.com -o get-docker.sh
CHANNEL=stable sh get-docker.sh
rm get-docker.sh
docker swarm init
docker ps
//Post-installation steps for Linux: Manage Docker as a non-root user
sudo groupadd docker
sudo usermod -aG docker $USER
//Log out and log back in so that your group membership is re-evaluated.
```
**Traefik Proxy with HTTPS**
```
docker network create --driver=overlay traefik-public
export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
docker node update --label-add traefik-public.traefik-public-certificates=true $NODE_ID
export EMAIL=admin@example.com
export DOMAIN=traefik.excelbd.com
export USERNAME=admin
//AVOID all sorts of characters [~!@#$%, etc.] as a pass
export PASSWORD=Admin123
export HASHED_PASSWORD=$(openssl passwd -apr1 $PASSWORD)
//Deploy the stack
curl -L dockerswarm.rocks/traefik-host.yml -o traefik-host.yml
docker stack deploy -c traefik-host.yml traefik
docker stack ps traefik
```

**Portainer web user interface**
```
export DOMAIN=portainer.excelbd.com 
export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
docker node update --label-add portainer.portainer-data=true $NODE_ID
//Create the Docker Compose file
curl -L dockerswarm.rocks/portainer.yml -o portainer.yml
//Deploy the stack
// to update/install the portainer to the community edition, edit the yaml and change portainer image tag to portainer/portainer-ce and deploy the stack.
docker stack deploy -c portainer.yml portainer
docker stack ps portainer
```

# Login to portainer\[setup password\]. Follow the rest of the steps using Portainer console.

**Deploy MariaDB**

Stacks > Add Stacks > `mariadb`

Add mariadb configuration from [mariadb.yaml](https://github.com/excel-azmin/ERP-Next-V13-Production-Setup/wiki/mariadb.yaml)

**Deploy ERP Next v13**

Stacks > Add Stacks > `erpnext-v13`

Add erpnext configuration from [erpnext-v13.yaml](https://github.com/excel-azmin/ERP-Next-V13-Production-Setup/wiki/erpnext-v13.yaml)


# Now you can see some of container are `ready` `asigned` and `restarting`

**Let's Solve this first**

* Go to backend container console & connect with `root`

![image](https://user-images.githubusercontent.com/92359442/185776847-90d52297-2ce1-4c24-847a-c16aad73251a.png)

* After Connect with root you will be redirect to this path `root@49290287e8dd:/home/frappe/frappe-bench/sites#`

* Now Run this command one by one

```
apt update
apt install sudo
apt install nano
```

* Create a new file `common_site_config.json` with this name 
* `nano common_site_config.json`
* Past this on `common_site_config.json` file
```
{
  "db_host": "mariadb_db",
  "redis_cache": "redis://redis-cache:6379",
  "redis_queue": "redis://redis-queue:6379",
  "redis_socketio": "redis://redis-socketio:6379"
}
```
* Then save and exit from console

**Yeah! Can you see? All container are now running fine. Let's move forward**

# ERPNext Install

Once all stacks are running then go to `backend` container console & connect  without `root`

![image](https://user-images.githubusercontent.com/92359442/185776847-90d52297-2ce1-4c24-847a-c16aad73251a.png)

**Before move forward make sure that you are in `frappe@49290287e8dd:~/frappe-bench/sites$` this directory**

**Create new site**
```
bench new-site dev-erp.arcapps.org --mariadb-root-password admin2022 --admin-password admin2022 --force
```

**Install ERPNext**

```
bench --site dev-erp.arcapps.org install-app erpnext
```

**Install Excel ERPNext**

```
bench --site dev-erp.arcapps.org install-app excel_erpnext
```










