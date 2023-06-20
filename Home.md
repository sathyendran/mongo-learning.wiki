# Setup Guide: MongoDB with Docker, Mongoshell, and Compass

Welcome to the Setup Guide wiki page for MongoDB using Docker, Mongoshell, and Compass! In this page, you will find step-by-step instructions to set up your development environment and start working with MongoDB using these tools.

## Prerequisites

Before getting started, ensure that you have the following prerequisites installed on your system:

1. Docker: Docker allows you to run MongoDB in a containerized environment.
2. Mongoshell: Mongoshell is the MongoDB command-line interface for interacting with the MongoDB server.
3. MongoDB Compass: MongoDB Compass is a graphical tool to explore and manipulate MongoDB data.

## Setup Steps

Follow the steps below to set up MongoDB using Docker, Mongoshell, and Compass:

1. **Install Docker:**

   - Visit the official Docker website: [https://www.docker.com/](https://www.docker.com/)
   - Follow the instructions specific to your operating system to download and install Docker.

2. **Pull the MongoDB Docker Image:**

   - Open a terminal or command prompt.
   - Run the following command to pull the MongoDB Docker image:

     ```shell
     docker pull mongo
     ```

3. **Start a MongoDB Container:**

   - Run the following command to start a MongoDB container:

     ```shell
     docker run -d --name mongo -p 27017:27017 \
                -e MONGO_INITDB_ROOT_USERNAME=<your-username> \
                -e MONGO_INITDB_ROOT_PASSWORD=<your-password> \
                -v <path-to-data-volume>:/data/db \
                mongo

     ```

     This command starts a MongoDB container named `mongodb-container` and maps port `27017` on your local machine to port `27017` within the container.

4. **Install Mongoshell:**

   - Visit the MongoDB website: [https://www.mongodb.com/try/download/shell](https://www.mongodb.com/try/download/shell)
   - Download and install the appropriate version of Mongoshell for your operating system.

5. **Connect to the MongoDB Container using Mongoshell:**

   - Open a terminal or command prompt.
   - Run the following command to connect to the MongoDB container:

     ```shell
     mongo --host localhost --port 27017
     ```

     This command connects Mongoshell to the MongoDB server running on `localhost` at port `27017`.

6. **Install MongoDB Compass:**

   - Visit the MongoDB website: [https://www.mongodb.com/try/download/compass](https://www.mongodb.com/try/download/compass)
   - Download and install the appropriate version of MongoDB Compass for your operating system.

7. **Launch MongoDB Compass:**

   - Open MongoDB Compass after installation.
   - Use the default connection settings (localhost:27017) or specify the connection details if necessary.
   - Click "Connect" to establish a connection to the MongoDB server.

Congratulations! You have successfully set up MongoDB using Docker, Mongoshell, and Compass. You can now start working with MongoDB and perform various operations on your Indian Premier League (IPL) dataset.

Feel free to explore the dataset, run sample scripts, and dive into the world of MongoDB with the IPL dataset.

Remember to create the wiki page on your GitHub repository and paste the generated content there.
