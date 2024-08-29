# Prerequisites 
- JDK11 (https://jdk.java.net/archive/)
- Tomcat 9 (https://tomcat.apache.org/download-90.cgi)
- Gradle 7.6 (https://gradle.org/releases/)
- Postgres 16.4 with Command Line Utilities (PSQL) (https://www.postgresql.org/download/)
- MongoDB Community server (https://www.mongodb.com/try/download/community)
- Redis (Docker or WSL2 Required)
- Git & Git Bash
- Nginx

# Steps
1. Clone the project from Github with git clone https://github.com/bookuha/class_schedule
2. cd into the cloned repository
3. Make sure Postgres is up and running
4. Run scripts/restore_backup.sh with DB credentials. Database will be created if does not yet exist.
5. Being inside of the Git Bash session, cd into root directory and set env vars for
5. Being inside the repository directory, run gradle war --stacktrace




