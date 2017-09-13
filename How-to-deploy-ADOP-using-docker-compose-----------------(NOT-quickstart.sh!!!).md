
Credits to  racquel.n.soberano@accenture.com  for doing the Proof of Concept on Azure.





    
==========================


# **Lessons from ADOP**


-  disable iptables, firewalld, and selinux (/etc/sysconfig/selinux ) services/daemon
-  assuming you installed  docker-compose and docker service/daemon are already installed
-  assuming you already cloned the repo 
                   (git clone https://github.com/Accenture/adop-docker-compose)


## **fix environment variables first:**


source env.config.sh
   
source platform.secrets.sh.example   (must be done first ,  before credentials***)  must be spurced first before editing this file.

source credentials.generate.sh

cat platform.secrets.sh

vim platform.secrets.sh     (edit the INITIAL_ADMIN_USER value)

source platform.secrets.sh     (sourced)

source credentials.generate.sh  (sourced)



# **BUILD**

docker-compose -f compose/elk.yml up -d  (ELK stack containers must be created before anything else)

export CUSTOM_NETWORK_NAME="<variable_name>"  (due to error that variable was missing)

docker network create <variable_name>    (tell docker to create a new network using the variable set in previous)

docker-compose -f compose/elk.yml up -d  (ELK stack containers started w/o errors)

vim docker-compose.yml (to remove TCP characters under proxy and jenkins blocks of the file)

docker-compose -f docker-compose.yml -f etc/volumes/local/default.yml up -d   
   		(make sure  that no other daemons are using ports  80 and 443)   
   		(the default.yml file is used to provide names for the docker volumes)
   		(ignore warnings for DOCKER_HOST and DOCKER_TLS_VERIFY)


docker ps -a  (check if all containers are running)  (ignore  RESTARTING for "registry")


curl ifconfig.co   (checking if the TARGET HOST variable is defined)

export TARGET_HOST=52.165.226.253  (export the target host variable)

docker-compose -f docker-compose.yml -f etc/volumes/local/default.yml up -d     (RUN again to pickup the PUBLIC IP)




## **TO REMOVE containers:**

	 docker rm -f `docker ps -a --format {{.Names}}`


## **TO REMOVE VOLUMES**


        docker volume ls | awk {'print $2'}      (lists second column of docker VOLUME list)

        docker volume rm `docker volume ls | awk {'print $2'}`      (actual DELETE of volumes)



======================



