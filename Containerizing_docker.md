1. Created GitHub, LinkedIn and Docker Hub accounts.

2. Installed the docker desktop.
![image](https://github.com/user-attachments/assets/f9616ad0-8e7b-4996-9767-e36e864be49f)

3. Installed the vs code and also installed python Interpreter.
![image](https://github.com/user-attachments/assets/c7f0325f-e939-4277-a0a2-9d9536c91468)

DOCKER GENERAL COMMAND:
4. open the command prompt and executed the command
→docker version
![image](https://github.com/user-attachments/assets/09922e40-76c9-4770-a1a9-90b3c30d318d)
5. Executed the command
→docker info
→docker system info
Both command perform similar steps
![image](https://github.com/user-attachments/assets/dc025053-2e14-4f29-9c12-e722410c6b22)
![image](https://github.com/user-attachments/assets/51760dcc-864a-4412-8b05-675d109ccb39)

6. Executed the command
→docker —help
![image](https://github.com/user-attachments/assets/07979c45-6965-4a90-82b2-c3d60bd5386f)

DOCKER REGISTRY COMMAND:
7. Executed login and logout command.
→docker login
→docker logout
![image](https://github.com/user-attachments/assets/78d115ce-508f-41db-81aa-1d3104538ae1)
8. Executed docker search nginx(This command searches the Docker Hub for images related to Nginx)
![image](https://github.com/user-attachments/assets/770c84e4-3cc7-4a40-9076-e07a81a53ac1)

9. Executed the command
→docker images(list command list all docker images)
![image](https://github.com/user-attachments/assets/0aedc449-6e2e-45ec-ab8c-a59cdde62f63)

9. Executed the command
->docker ps -a(list all containers. Find stopped container to remove it)
->docker ps(list running container)

10. Executed the command
->docker rm container_id
![image](https://github.com/user-attachments/assets/511a8dd4-de31-4965-8718-fd8d4cca8e64)

11. Executed the command
->docker rmi image_name
![image](https://github.com/user-attachments/assets/b6c58875-8412-4dc2-a5a8-7e98ac5d562f)

12. Basic Docker Run Options
-i (Interactive): Keeps STDIN (Standard Input) open, allowing you to interact with the container.
-t (TTY): Allocates a pseudo-TTY (teletypewriter), which is basically an interface to the terminal.
-d (Detached): Runs the container in the background (detached mode).
-p (Port Mapping): Maps a port on the host to a port on the container.

13. Running nginx container
→docker run -itd -p 80:80 nginx
Automatic Image Pulling: Docker will first check if the nginx image is available locally. If not, it will pull the image from Docker Hub (the default image registry).
Container Creation: Once the image is pulled, Docker will create a new container using that image.
Port Mapping: The -p 80:80 option maps port 80 on your host machine to port 80 on the container, making the NGINX web server accessible via http://localhost or http://your-ip-address.
Detached Mode: The -d option runs the container in detached mode, meaning it will run in the background.
![image](https://github.com/user-attachments/assets/95cb2b9f-26a9-4295-b05c-454a4325cb86)

14. Executed the command
→docker stop container_id (stop the container)
→docker restart container_id (Stops and then starts the container again)
→docker start container_id(Starts a container that is currently stopped)
![image](https://github.com/user-attachments/assets/4230438c-fbf6-4851-ab1d-ae19dadf7d78)

15. Executed the log command
->docker logs
This shows the output that the container has logged to STDOUT
![image](https://github.com/user-attachments/assets/4814fdff-4799-4703-8b48-432d36f4e97a)

docker run -itd -p 80:80 nginx
docker run -itd -p
FROM create new build stage from a base image
LABEL Add meta data to an image
MAINTAINER – Specify the author of an image
to create container docker run -itd -p 80:80 nginx
docker inspect image_name
docker save -o myImage.tar myImage
docker load -i http.tar
docker exec -it mycontainer/bin/bash
docker inspect --type=container container_id 
docker run -dt nginx
docker ps
docker exec -it mycontainerid/bin/bash
how to come out from container exit
docker rename container name new name
docker system prune
docker history image_name
docker compose version
docker compose up
docker compose up -d
docker compose stop
docker compose ps
docker compose restart
docker compose down
docker compose logs
docker compose version