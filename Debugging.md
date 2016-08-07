###Requirement
iex -S mix test will only allow you to attach to the node if it's started as iex -S mix phoenix.server.

###Challenge:
docker-compose with a shell script that runs up the server will exit with code 1 if you are starting phoenix with `iex -S  mix phoenix.server`. The container exits instead of keeping alive.

###Solution
```$ docker-compose -f docker-compose-development.yml up -d db``` dependencies like the database.
```$ docker build --tag app .```
```$ docker run -it -v $(pwd):/code --link app_db_1:db app /bin/bash```
Now you are in container land run the scripts you wish.
```abced3# ./scripts/container/install.sh``` to install dependencies 
```abced3# ./scripts/container/startup_development``` to start up in development mode
In a separate tmux window I then 
```docker exec -it abced3 /bin/bash``` and ```run iex -S mix test --trace``` there
