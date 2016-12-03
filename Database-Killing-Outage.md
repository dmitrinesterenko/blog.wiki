12/03/2016
==========
* Ran make deploy and destroyed the application
* docker rm blog killed the database
* However the PID was still running and the Postgres process was still running so restarting the database did not work.
* Had to kill the PID by docker-machine ssh aws01 and then sudo su and then kill PID
* After this could start up the postgres manually by `docker run -d -p 5432:5432 -e POSTGRES_USER=phoenix_blog --name blogphoenix_db_1 postgres:9.4`
* After this altered restore.sh to use the aws01 IP and the phoenix_blog user. 
* Ran the ./scripts/database/restore.sh
