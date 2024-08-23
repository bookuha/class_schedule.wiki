# Info
This runbook will help you to get started with the project.

# Prerequisites
Make sure you have Git & Docker Engine installed.

# Steps

1. Clone the project from Github with ```git clone https://github.com/bookuha/class_schedule```
2. cd into the cloned repository
3. Configure environment variables in env folder or leave it as it is.
4. Run ```docker compose up```

At this moment, the database is empty as well as its schema.
To get it ready-to-go you need to run restore_backup script from shell: ```docker exec -it <container_name> /bin/sh -c "restore_backup"```