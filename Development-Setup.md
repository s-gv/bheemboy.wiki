This page lists the procedure to get the development setup running in your machine (Assuming Ubuntu, if you are using some other distribution please add to this wiki.).
We will to install the following tools:
   * django web delvelopment framework.
   * Postgres DB.


### Installing django framework in a virtual environment.
1. sudo apt-get update
2. sudo apt-get install python-pip
3. sudo apt-get install python3-pip
4. sudo pip install virtualenv
5. sudo pip3 install virtualenv
6. mkdir ~/courseRegrWebSite
7. cd ~/courseRegrWebSite
8. virtualenv courseRegrEnv
9. source courseRegrEnv/bin/activate
10. pip install django

### Installing, creating and configuring the Postgres DB for the project.
1. sudo apt-get install python-pip python-dev libpq-dev postgresql postgresql-contrib
2. sudo su - postgres
3. psql
4. CREATE DATABASE courseRegrAppDB;
5. CREATE USER admin WITH PASSWORD 'BazzingA!';
6. ALTER ROLE admin SET client_encoding TO 'utf8';
7. ALTER ROLE admin SET default_transaction_isolation TO 'read committed';
8. ALTER ROLE admin SET timezone TO 'UTC';
9. GRANT ALL PRIVILEGES ON DATABASE courseRegrAppDB TO admin;
10. \q
11. exit. 





