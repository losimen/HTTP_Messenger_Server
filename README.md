# HTTP Messenger Server

The server of a desktop messenger, written in C++ by a team of four at SoftServe IT Academy in 2021 (August to November). The original repo is [ita-social-projects/HTTP_Messenger_Server](https://github.com/ita-social-projects/HTTP_Messenger_Server); this is my fork.

It runs as a Windows service, takes JSON requests over HTTP (cpprestsdk), keeps the data in MS SQL Server through ODBC, and hands requests to a pool of worker threads.

## What I built

About a quarter of the commits are mine. My part was the layer between HTTP and the database:

- **`HandlerRequest`**: the HTTP listener that routes each request to its handler, with logging.
- **The `IRequests` hierarchy**: one class per operation, all with the same interface. 18 of them: sign up, log in, log out, session check, find users, get a user's chats, change login or password, delete user, create a chat, add a person, leave, rename, get participants, send and get messages, and update a user or chat picture.
- **Pictures**: log-in, user search and chat participants return profile pictures; two requests update them.
- **Threading fixes** in `ThreadWorker`: a bug in how it deleted a thread's `ThreadInfo`, and safer use of shared state between threads.
- **The installer**: an Inno Setup script (`server.iss`) and the Jenkins step that builds it.

## Layout

```
main.cpp                 starts the Windows service
Service/                 service start and stop
HandlerRequest*          HTTP listener and routing           (mine)
IRequests/User|Chat|Messages   one class per request         (mine)
ThreadWorker             request queue and worker threads
Database/                MS SQL Server over ODBC, config file
server.iss, Jenkinsfile  installer and CI
```

## Build

Windows only. Needs cpprestsdk, OpenSSL and an ODBC driver for SQL Server (for example through vcpkg), then:

```sh
cmake .
cmake --build .
```

On first start the server writes a config file with the database connection settings; fill it in and restart the service.
