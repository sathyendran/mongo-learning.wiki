# Data Setup: Using Mongo Shell

In this section, you will learn how to set up data for the Indian Premier League (IPL) dataset using the Mongo shell. You will create a database named "ipl" and import data into the "matches" collection.

## Prerequisites

Before proceeding with the data setup, make sure you have completed the setup steps mentioned in the [Setup Guide](link-to-setup-guide-wiki-page). Ensure that you have a running MongoDB server or container.

## Steps to Set Up Data

Follow the steps below to set up the IPL dataset using the Mongo shell:

1. **Open the Mongo Shell:**

   - Open a terminal or command prompt.
   - Run the following command to start the Mongo shell:

     ```shell
     mongo --host localhost --port 27017 --username <your-username> --password <your-password>
     ```

     Replace `<your-username>` and `<your-password>` with your MongoDB credentials.

2. **Create the "ipl" Database:**

   - In the Mongo shell, run the following command to create the "ipl" database:

     ```shell
     use ipl
     ```

   - This command switches to the "ipl" database. If the database doesn't exist, it will be created.

3. **Create the "matches" Collection:**

   - Run the following command in the Mongo shell to create the "matches" collection:

     ```shell
     db.createCollection("matches")
     ```

   - This command creates an empty collection named "matches" within the "ipl" database.

4. **Import Data into the "matches" Collection:**

   - Make sure you have downloaded the IPL dataset in a format supported by MongoDB (e.g., JSON, CSV).
   - Run the following command in the Mongo shell to import the dataset into the "matches" collection:

     ```shell
     mongoimport --host localhost --port 27017 --username <your-username> --password <your-password> --db ipl --collection matches --file <path-to-dataset-file> --jsonArray
     ```

     Replace `<your-username>` and `<your-password>` with your MongoDB credentials. Also, provide the `<path-to-dataset-file>` which should be the path to the IPL dataset file on your local machine.

   - This command imports the dataset into the "matches" collection within the "ipl" database.

5. **Verify Data Import:**

   - Run the following command in the Mongo shell to query and verify the imported data:

     ```shell
     use ipl
     db.matches.find({}).pretty()
     ```

     This will display the documents in the "matches" collection.
