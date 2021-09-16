### Deployment instructions for URL shortening service

1. Clone the repository and cd into the _urlshorteningservice_ directory.
2. Run the command _npm run docker_build_dev_. This command combines a few docker commands. It builds the docker image and consequently runs the containerized RESTful server using _nodemon_.
3. There are 2 useful commands people can use. 
* Use _npm run docker_build_dev_ if you want to run the server in the development mode. This command mounts the volume and maps the source code in your local machine to the code inside the container. In other words, the code inside the container is eclipsed by the code in your local directory. Since we are using nodemon to spin up the server, you can edit files on the fly and nodemon will restart the containerized server.
* Use _npm run docker_build_ if you want to run the server without mounting the volumes. I'm refraining from calling it the "production mode" since we are technically still using nodemon to run the containerized server. But since the volumes won't be mounted, any changes you make to the source code won't impact the containerized server.
4. Lastly, when you are done working, you can use _npm run docker_clean_ to stop and remove the container and remove the image.
