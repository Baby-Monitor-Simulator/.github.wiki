# Initial setup
1. Download the setup-microservices.ps1 file
2. Open Powershell with administrator privileges (windows key + x)
3. Run the script line by line:
> Set-ExecutionPolicy RemoteSigned

> .\setup-microservices.ps1

# Working in a Docker development environment
Here you can find a step by step guide by how to work with development in Docker to prevent issues wih versioning of packages etc.

## Working with Docker Compose

Once initial setup through the bash script is complete, you can begin developing with Docker Compose. Here’s a step-by-step guide on how to do this:

1. Navigate to the Project Directory:
   Open a terminal (PowerShell or Command Prompt) and navigate to the `microservices-dev` folder:
   
   > cd C:\Users\<YourUsername>\Desktop\microservices-dev

2. Start the Docker Desktop application

3. Build the first Dockerfile locally for each project. Go to the directory, either by opening it in intellij or using the terminal. Run the docker command:  
> docker-compose -f docker-compose.dev.yml build 

(if you are running into issues, you can rebuild the image after troubleshooting and using the following command, this makes the docker image download all dependencies again rather than what has already been downloaded previously)

> docker-compose -f docker-compose.dev.yml build --no-cache

4. Start the Services: Use the following command to start the microservices defined in the docker-compose.dev.yml file:
   > docker-compose -f docker-compose.dev.yml up

   The -f flag tells docker-compose to use a specific file. In this case, it's a file solely used for development. You might ask why: This setup of docker points the docker container to the application we're   
   running locally while still using all the dependencies and java version created in the image. This gives us the advantage of steady dependency management but allows us to develop locally and easily share 
   with others.

   This command will build the images (if not already built) and start the containers for each microservice.

5. Accessing services: Each service can be accessed at the port defined in the docker-compose.yml file

6. Hot Reloading: Changes made to the code in all projects will automatically be reflected in the running containers due to the volume mounts defined in the docker-compose.yml file and using the springboot dev tools dependency. This allows for a smoother development experience without needing to rebuild the containers.

## Docker Compose commands:

Shutting down the services can be done by either pressing CTRL + C in the terminal where docker-compose up is running. Alternatively you can use docker-compose down

Viewing the logs can be done using:
> docker-compose logs or docker-compose logs  <service_name>

Running Migrations or Initialization Scripts: If your services require database migrations or any initialization scripts, ensure that these are integrated within the services’ Dockerfiles or handled through entrypoint scripts. You may need to execute these after starting the containers or define specific commands in the docker-compose.yml.

Check status of running containers: 
> docker ps

To access a running containers shell: 
> docker exec -it <container_id_or_name> /bin/sh

## Important details & possible issues

* Make sure the entrypoint.sh and mvnw files are all saved using LF formatting. In intelliJ you see this in the bottom right, CRLF should be changed to LF. LF is the Linux way of formatting linebreaks. When copying these files to the docker file while building using the CRLF formatting, the docker container cannot run the file. This will result in a message saying it cannot find mvnw. 