## Install the Openshift command line tools

If you do not have the Openshift command line tools installed, please follow the steps below.

* From the LAS Openshift site, click the question mark icon in the header and select **Command line tools**.
* Download the correct package for your operating system
* Run the installer to install the command line tools

## Setup port forwarding and connect to the database

Before connecting to the database, you must set up port forwarding to access the database from your local device. This must be done every time you connect to the database.

* From the LAS Openshift site, click the question mark icon in the header and select **Command line tools**.
* Click on the **Copy login command** button
* Click *Display token**
* Copy the text under **Log in with this token**
* Run this command in your local terminal while in the same directory as the `oc` command line tool program
* Run `oc get pods` to list the pods in the OKD application. You want to look for the one that mentions SQL.
* Run `oc port-forward (database pod name) (local-port):(5432)`. This will forward the SQL server from the remote port to whichever local port you specify. You can then connect to the database using pgAdmin or the command line by connecting to `localhost:PORT`, where `PORT` is the port that you previously specified.
* You can use the default `postgres` account with no password to connect, since you have already authenticated with your Okta account.


