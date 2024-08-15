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

16. Executed the run command 
->docker run -itd -p 80:80 nginx
![image](https://github.com/user-attachments/assets/76a74834-78f4-48c2-9e35-96222afe0b0f)

17. Executed the inspect command
->docker inspect image_name
This command provides detailed information about an image. Replace image_name with the actual name of the image.
![image](https://github.com/user-attachments/assets/d32825b8-445f-41b6-b8a8-f485faa2c671)

18. Executed the save command
docker save -o myImage.tar myImage
This command saves the Docker image myImage to a tar file named myImage.tar
![image](https://github.com/user-attachments/assets/4cd7b6f8-ef26-4ab4-9c66-ecf212488813)

19. Executed the load commad
docker load -i image_name.tar
This command loads an image from a tar file into Docker.
![image](https://github.com/user-attachments/assets/b9ee4d42-55ab-4d52-b7fa-0dfbf6c4a4b1)

20. Executed the exec command
->docker exec -it mycontainer ls /
![image](https://github.com/user-attachments/assets/953b8123-8af2-43c6-8f5a-1bcda1449784)

21. Executed the inspect command
->docker inspect --type=container container_id 
This command provides detailed information about a running container.
![image](https://github.com/user-attachments/assets/4356bf37-9b6a-47ab-988c-2d59f20d7223)

22. Executed the rename command
->docker rename container_name new_name
![image](https://github.com/user-attachments/assets/e0e1297c-2430-4282-9957-7d5eff8ac57a)

23. Executed the system prone command
->docker system prune
This command removes all unused containers, networks, images, and optionally, volumes.
![image](https://github.com/user-attachments/assets/5c2d9fa0-d112-4bb9-a547-67af9db3ef2f)

24. Executed the history command
->docker history image_name
![image](https://github.com/user-attachments/assets/b04787ef-7627-4526-92ed-ea4910cb490a)

# # DOCKER COMPOSE COMMAND:
25. Executed the compose version
->docker compose version
![image](https://github.com/user-attachments/assets/e1602506-1e19-4f89-88a7-4271f6951304)

26. Executed the compose up command
->docker compose up
![image](https://github.com/user-attachments/assets/230d5f9b-37f6-4d2a-a45a-eafe4f65bc0e)

27. Executed the compose up -d command
->docker compose up -d
![image](https://github.com/user-attachments/assets/60aa7dc7-1c62-439a-8efe-d7ac805dcd26)

28. Executed the stop command
->docker compose stop
![image](https://github.com/user-attachments/assets/5db361d6-3df9-47dc-a439-29938e6e3211)

29. Executed the ps command
->docker compose ps -a
![image](https://github.com/user-attachments/assets/0e299541-83c8-4c7d-b7be-41652eb64e1d)

30. Executed the restart command
->docker compose restart
![image](https://github.com/user-attachments/assets/3f5ee1bf-c862-40fe-9803-2a223c7e9665)

31. Executed the restart command
->docker compose down
![image](https://github.com/user-attachments/assets/65f51311-109c-400a-b980-ede062da1c4f)

32. Executed the logs command
->docker compose logs
![image](https://github.com/user-attachments/assets/ea5e2614-ffe6-41cf-810b-73fea015c1d1)

# CREATION OF SAMPLE FLASK APP AND BUILD AN DOCKER IMAGE
![image](https://github.com/user-attachments/assets/4ede0d5f-adb5-4116-98b2-3e587e733fe9)
![image](https://github.com/user-attachments/assets/760e2260-311e-4710-bc28-6823e05313c2)

#CREATION OF AI_MODEL DOCKER IMAGE
![image](https://github.com/user-attachments/assets/c98a6ad3-b6f4-48ed-806f-3cf0d76a6b2b)
![image](https://github.com/user-attachments/assets/98f5ea3a-fedc-4e99-bdcf-bc5703d7fa31)
