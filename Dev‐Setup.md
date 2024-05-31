This file lists all things that are needed to get the Bot up and running for development.
## DB
I use a MariaDB instance in docker, because that works the best for me in the past. 
You can use something different, but you will have to change the `spring.datasource.driver-class-name` and `spring.jpa.database-platform` in `application.properties`
[Here is a Example Docker Compose for MariaDB](Example%20Compose.md)
## Docker
The primary target will be docker, so we will need to test the bot in docker from time to time. 
It sometimes is a bit cumbersome to install docker, but I would advise you to do so, because it will make it significantly easier to update the DB version and configure additional needed services if they are needed in the future. 
To install docker, follow the official installation guide for your OS: 
 - [Windows](https://docs.docker.com/desktop/install/windows-install/)
 - [Linux](https://docs.docker.com/desktop/install/linux-install/)
> [!WARNING]
> Make sure virtualisation is enabled in the bios
> And make sure to read the official documentation closely
## Config/Credentials
- Entrypoint: `main.Application`
- Java: `Java 21 SDK`
- Build Tool: `Maven`
- Webserver Port: `80` || `server.port` in `application.properties`
- Spring Config: `application.properties`
### ENVs: 
| ENV name         | description                                                                                          | links                                                                                          |
| ---------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| db_pass          | primary database password                                                                            |                                                                                                |
| db_user          | database user with permissions for the schema                                                        |                                                                                                |
| db_url           | URL to DB: `[IP]:[PORT]/[schemaName]`                                                                |                                                                                                |
| twitchApp_ID     | Twitch App Client-ID                                                                                 | [dev.twitch.tv](https://dev.twitch.tv) [Creating a Twitch App](Creating%20a%20Twitch%20App.md) |
| twitchApp_Secret | Twitch App Client-Secret                                                                             | [dev.twitch.tv](https://dev.twitch.tv)                                                         |
| tipeee_apiKey    | Optional. TipeeeStream API Key. No way to get this key yet. Leave Empty (""), to avoid Spring Errors |                                                                                                |
| tipeee_channel   | Twitch Channel Tipeee should subscribe to                                                            |                                                                                                |
| cors             | CORS URL/Pattern, for dev set to `*`                                                                 |                                                                                                |
## Branching Strategy
One Main/master branch with feature branches for each pull request.
The Bot should be working after every merged pull request. Some special exceptions do exist, but nothing concretely defined, just ask if you think it is nessesary.
Pull requests are to be rebased, not merged. No commits should be done directly to main
Releases/Deployments are done from main/master branch via a GitHub release and tag. A special branch may be created for the release if other changes would be conflicting with the target release schedule.