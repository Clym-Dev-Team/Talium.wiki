This file lists all things that are needed to get the Bot up and running for development.

> [!NOTE]
> This list has a TLDR and a Longform section, if you want more information on any specific topic, look at the longer version. 

# TLDR
## Editor
Whatever you like! 
Make sure to not leak IDE specific files into the repo, and if you use something different from InteliJ you might have to figure out some things for yourself.
Longform version [here](#editor-1).
## Version Control
Git and GitHub
Take a look at our current branching strategy [here](#branching)
## DB
An SQL Database, MariaDB recommended.
MariaDB docker compose in [long form section](#db-1).
If you use something different from MariaDB you need to update `spring.datasource.driver-class-name` and `spring.jpa.database-platform` in application.properties
## Docker
Not strictly necessary for development, but strongly encouraged because Docker will be the first targeted release platform. 
Docker Setup in [long from section](#docker-1).
## Config/Credentials
- Entrypoint: `main.Application`
- Java: `Java 17 SDK`
- Build Tool: `Maven`
- Webserver Port: `80` || `server.port` in `application.properties`
- Spring Config: `application.properties`
### ENVs: 
| ENV name |  description | links |
|-------------|--------------|------|
| db_pass | primary database password |
| db_user | database user with permissions for the schema |
| db_url | URL to DB: `[IP]:[PORT]/[schemaName]`
| twitchApp_ID | Twitch App Client-ID | [dev.twitch.tv](https://dev.twitch.tv) [Twitch App](#twitch-app) 
| twitchApp_Secret | Twitch App Client-Secret | [dev.twitch.tv](https://dev.twitch.tv) 
| tipeee_apiKey | Optional. TipeeeStream API Key. No way to get this key yet. Leave Empty (""), to avoid Spring Errors
| tipeee_channel | Twitch Channel Tipeee should subscribe to | |

# Longform
## Editor 
Whatever you like, **but!** and examples in here are InteliJ (Ultimate/Community) specific. If you are using a different dev Environment, you might need to adapt it for your IDE on your own. (If the version for your IDE is short, we can maybe include it here, but we won't be able to cover every IDE)

**If you are using a different IDE, make sure that IDE specific things do not leak into the repo.** 
This applies to all IDEs, but specifically to people using something different. 
## Branching
The general branching strategy for now will be one main and multiple feature branches.
The main/master branch should be (almost) always working.
New features should be implemented via a feature branch and rebase merged onto main via a pull request.
Releases/Deployments are done from main/master branch via a GitHub release. 
## DB
I use a MariaDB instance in docker, because that works the best for me. 
You can use something different, but you will have to change the `spring.datasource.driver-class-name` and `spring.jpa.database-platform` in application.properties
This is an example for a MariaDB docker compose: 
```
version: '3.3'
services:
  db:
    image: mariadb:11.1.2
    #restart: always
    environment:
      MYSQL_DATABASE: 'javaBot'
      # So you don't have to use root, but you can if you like
      MYSQL_USER: 'test-db-user'
      # You can use whatever password you like
      MYSQL_PASSWORD: 'password'
      # Password for root access
      MYSQL_ROOT_PASSWORD: 'password'
    ports:
      # <Port exposed> : <MySQL Port running inside container>
      - 3307:3306
    expose:
      # Opens port 3306 on the container
      - 3306
      # Where our data will be persisted
    volumes:
      - ./db/data:/var/lib/mysql
      - ./db/backups:/home/mods/maria/backup
```
## Docker
The primary target will be docker, so we will need to test the bot in docker from time to time. 
It sometimes is a bit cumbersome to install docker, but I would advise you to do so, because it will make it significantly easier to update the DB version and configure additional needed services if they are needed in the future. 
To install docker, follow the official installation guide for your OS: 
 - [Windows](https://docs.docker.com/desktop/install/windows-install/)
 - [Linux](https://docs.docker.com/desktop/install/linux-install/)

> [!WARNING]
> Make sure virtualisation is enabled in the bios
> And Read the Docs closely to avoid other such pitfals

## Credentials
- Entrypoint: `main.Application`
- Java: `Java 17 SDK`
- Build Tool: `Maven`
- Webserver Port: `80` || `server.port` in `application.properties`
- Spring Config: `application.properties`
### ENVs: 
| ENV name |  description | links |
|-------------|--------------|------|
| db_pass | primary database password |
| db_user | database user with permissions for the schema |
| db_url | Url to DB: `[IP]:[PORT]/[schemaName]`
| twitchApp_ID | Twitch App Client-ID | [dev.twitch.tv](https://dev.twitch.tv) [[Dev Setup#Longform#Credentials#Twitch App|Twitch App]] 
| twitchApp_Secret | Twitch App Client-Secret | [dev.twitch.tv](https://dev.twitch.tv) 
| tipeee_apiKey | Optional. TipeeeStream API Key. No way to get this key yet. 

### Twitch App
1. go to -> [dev.twitch.tv](https://dev.twitch.tv)
2. log in with your Twitch Account (you may need to authorise access to your Twitch Account)
3. go to your console
4. on the right side, under `applications` register a new Application
5. add a name, this is just an identifier for you, and select the category
6. add the redirect URL to the bots endpoint: `localhost:80/` (TODO)
7. copy the clientID and clientSecret, these are the credentials you will need for the bot