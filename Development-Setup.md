This page lists the procedure to get the development setup running in your machine (Assuming Ubuntu, if you are using some other distribution please add to this wiki.).
We will to install the following tools:
   * django web delvelopment framework.
   * Postgres DB.


# Installing django web delvelopment framework in a virtual environment.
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




