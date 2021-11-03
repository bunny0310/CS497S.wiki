1. Check out DBSharding-Ishaan branch and pull.
2. Open a terminal window and cd into the project directory. Run `docker service create --name registry --publish published=5000,target=5000 registry:2` This will create a docker image repository on your local machine. Note that this is only for testing purposes. For actual production, we'll deploy all of our container images to a DockerHub repository.
3. Make sure the service is running by doing `docker service ls`. Under **Replicas**, it should say `1/1`.
4. Cd into the PostsService subdirectory and run `docker build -t 127.0.0.1:5000/posts_service:latest -f Dockerfile-Posts .`
5. Once the image is built successfully, run `docker push 127.0.0.1:5000/posts_service:latest`.
6. Once the image is pushed successfully, cd one level up into the **Project** directory and run `sh deployStack.sh locchat-demo`.
7. Once all services are created, check their status by doing `docker service ls`. Three db shards and one posts service should be listed with replicas 1/1.
8. Open PostMan on your computer and send a **POST** request to `http://localhost:5001/api/Posts/Create` with the JSON in the following format:
`{
    "Description": "<some description>",
    "Latitude": <some float point>,
    "Longitude": <some float point>
}`
9. The request should be successful and should return a 200 status code. Tab over to the terminal window and do a `docker logs locchat-demo_posts_service`. It should have a console output saying `abc<shard_number>`. Take note of the shard number.
10. We have 3 DB shards in the production environment. Right now, shard 1 is published on 3306, shard 2 on 3307, and shard 3 on 3308. Use your favorite database IDE to connect to the aforementioned shards. 
11. If everything works successfully, the new post record should only be available the shard in which it was created and not the other shards.