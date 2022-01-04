1. **docker-compose up** --> Start the containers that are configured in docker-compose.yml
2. **docker-compose up -d** --> Start the containers that are configured in docker-compose.yml, -d execute them in the background.
3. **docker-compose up --buid** --> rebuild the images and start the containers that configured in docker-compose.yml
4. **docker-compose down** --> Stop the containers that are configured in docker-compose.yml
5. **docker-compose ps** --> Display the running containers, this command will work only from a directory where docker-compose.yml exists. 