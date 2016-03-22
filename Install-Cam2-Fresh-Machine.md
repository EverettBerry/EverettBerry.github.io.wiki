### Installing Docker
:warning: These instructions are for Ubuntu but Docker does not care which Linux distro you have a Linux kernel version greater than 3.8.  CHECK THIS with `uname -a`.  If the kernel on your machine is older than 3.8 you MUST upgrade it.  See the [Docker docs](https://docs.docker.com/) for installation instructions for other distros.

Cam2 runs inside a Docker container (you can think of it like a lightweight virtual machine) and in order to build Cam2, we must install Docker.  The following instruction come from the [Docker Ubuntu download page](https://docs.docker.com/installation/ubuntulinux/).

1. Download and Install Docker (it will prompt you for your root password)

  ```bash
  wget -qO- https://get.docker.com/ | sh
  ```
  :exclamation: If this command does not produce any output, try `curl https://get.docker.com/ | sh`

2. For convenience, add yourself to the `docker` group.  This way you will not have to type `sudo` before every Docker command.  

  ```bash
  sudo usermod -aG docker <username>
  ```
3. Log out and log back in. Start the daemon once you are logged in.

  ```bash
  sudo service docker start
  ```

4. You should now be able to run the following command:  

  ```bash
  docker run hello-world
  ```

### Preliminaries
1. Get the code.  If you have followed the [Setting up Your Machine](Development Server Account Setup) instructions, then you should already have the repo checked out.  If not, do  

  ```bash
  git clone -b development github:luyunghsiang/BigData.git
  ```
2. Get the passwords file.  The file which contains the password for the database is not stored under version control.  You can get it from the development server.

  ```bash
  scp -P 23432 <username>@ee220cpc2.ecn.purdue.edu:/home/camcam/BigData/system/cam2/core/util/secret_constants.py $HOME/BigData/system/cam2/core/util/
  ```
2. Get a recent copy of the database.  There should be a recent (June 2015) copy of the development database on the development server.  You can also create one with the most up to date version of the database using `db -b weblocal_db.sql` on the dev server.  

  ```bash
  scp -P 23432 <username>@ee220cpc2.ecn.purdue.edu:/home/camcam/2_8_2016_docker.sql $HOME/BigData/setup/builds/
  ```

4. Install the mysql client on your machine. You will need this for the last steps in this process.


  ```bash
  sudo apt-get install mysql-client
  ```

3. **Production Website Only**  Ensure that the correct SSL files are in the same folder as the Dockerfile and ready to be copied into the container.  Currently these files are `cam2.ecn.purdue.edu.pem`, `cam2.ecn.purdue.edu.key.pem`, and `incommon.crt`. 

### Building Cam2
The following commands are run from the build folder `BigData/setup/builds`.  Docker will copy files from the directory of its Dockerfile and use them in the build.  An example of this is the entrypoint.sh script.  See [Improving the Installation and Build Process](Improving the Installation and Build Process) for more details.

2/27/2016: Note: If you are running into errors with building the image files, but want to get CAM2 up and running quickly, read the alternative steps below on downloading the image files directly from CPC2.

##### Summary
Run these commands (will take about 40 mins). For explanations of their use, see below.
```
docker build -t cam2/base base/
docker build -t cam2/data data/ 
docker build -t cam2/database database/
docker build -t cam2/development development/
```

##### Detailed Steps (Alternative method to get the Docker images is located below)
1.  Build the base image. This installs OpenCV and Python 2.7.9 and may take a while.  

  ```bash
  docker build -t cam2/base base/
  ```
2.  Build the data image. This is where submissions, modules, and database data live.

  ```bash
  docker build -t cam2/data data/ 
  ```
3.  Build the database image. This contains the configuration for MySQL.

  ```bash
  docker build -t cam2/database database/ 
  ```
4.  Build the development image. This is where the application code actually lives.

  ```bash
  docker build -t cam2/development --build-arg uid=$(id -u) development/ 
  ```

##### An alternative method is to directly download pre-built image files from the CPC2 machine. As of 2/27/2016 these are the most recent image files. You can use this method if you are having problems with the above method of building the image files.

1.  Base image
  ```bash
  scp -P 23432 <username>@ee220cpc2.ecn.purdue.edu:/home/camcam/docker-base-image $HOME
  ```

2.  Data image
  ```bash
  scp -P 23432 <username>@ee220cpc2.ecn.purdue.edu:/home/camcam/docker-data-image $HOME
  ```

3.  Database image
  ```bash
  scp -P 23432 <username>@ee220cpc2.ecn.purdue.edu:/home/camcam/docker-database-image $HOME
  ```

4.  Development image
  ```bash
  scp -P 23432 <username>@ee220cpc2.ecn.purdue.edu:/home/camcam/docker-dev-image $HOME
  ```

### Running Cam2 for the first time
These commands start the containers that actually run the Cam2 application. They are all executed from the `BigData/setup/builds` directory. You can think of containers as images that are executing - an image is to a program as a container is to a process.

2/28/2016: Note: If you downloaded the images from CPC2 using the scp command, use the commands in the alternative method section to load the images to your machine.

##### Summary
```
docker run -d --name cam2-data cam2/data
./database/run.sh <CAM2 PASSWORD>
./development/run.sh
```

##### Detailed Explanation
1. Start the data container. This container will actually start and stop and if you run `docker ps` you will not see it running. It is a data-only container which exists to protect **docker data volumes** created by the `cam2/data` image.
  
  ```bash
  docker run -d --name data cam2/data
  ```

2. Now start the database container. Docker best practices says to run heavy duty processes as separate containers; for Cam2 we run the database and the main application separately.

  ```bash
  ./database/run.sh <CAM2 PASSWORD>
  ```
3. Finally we run the development container which starts the necessary processes for the Cam2 application.

  ```bash
  ./development/run.sh
  ```

##### If you downloaded the image files from CPC2,  mount the image files to your machine.
1. Base image

  ```bash
  docker load -i docker-base-image
  ```
2. Data image

  ```bash
  docker load -i docker-data-image
  ```
3. Database image

  ```bash
  docker load -i docker-database-image
  ```
4. Development image

  ```bash
  docker load -i docker-dev-image
  ```

### Starting the Server
1. In order to be able to test the web app you must have access to the database. In order to do this you must load the database dump we just grabbed from the development server into the MySQL database running in the `cam2-database` container. Enter `docker inspect cam2-database` into your terminal and note the `IPAddress` field in the JSON output. Use that address in the command below (the database password is the CAM2 PASSWORD you entered above:

  ```bash
  mysql -u root -p -h <JSON IPAddres> -P 3306 -e "create database cam2;"
  mysql cam2 -u root -p -h <JSON IPAddress> -P 3306 < 2_8_2016_docker.sql
  ```
2. Log in to the running Cam2 container with `docker exec -it cam2-dev bash`. Then run the following command to start the dev server:

  ```bash
  simple_start
  ```
Note: `simple_start` only works from the home directory in the Docker container.

3. Navigate to `localhost:5555` in your browser and you should see the Cam2 home page (with no images) appear.

### Running CAM2 after setup is complete
Once you have completed the above setup process, restarting the application is trivial. The containers have already been created, so unless you modified or deleted them on the way, it is just a matter of restarting the containers themselves. These steps do not have to be executed from your local `BigData/setup/builds` directory, they can be executed anywhere. 

1. Restart the three containers IN ORDER: cam2-data, cam-database, cam2-dev.

    ```bash
    docker start cam2-data
    docker start cam2-database
    docker start cam2-dev
    ```
2. Log into the running CAM2 container:

    ```bash
    docker exec -it cam2-dev bash
    ```

You can now edit files or use `simple_start` to start a dev server instance.