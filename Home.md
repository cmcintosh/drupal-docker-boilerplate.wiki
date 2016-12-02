Step by Step procedure on Setting up Drupal on Docker.

1. Clone this repository on your machine.
2. Create a **drupal-docroot** folder inside the folder of the directory cloned (**drupal-docker-boilerplate**).
3. Then download the Drupal platform you wish to install.
4. Copy/Extract the files from the Drupal platform you downloaded, inside the **drupal-docroot** folder.
5. Go to the cloned project, then open the **docker-compose.yml** file, (Automatically creates database)

`environment:`

   `- MYSQL_ROOT_PASSWORD=root`

   `- MYSQL_DATABASE=drupal`

  - Insert the code above under **mysql:**
  - If you wish to change the database name, just change **MYSQL_DATABASE** value.

6. Open the **Docker Quickstart Terminal**, then go to the directory of the cloned repo.
7. Run **docker-compose up**.
8. Then open the Docker App **(KITEMATIC APP)**, click the container of the **mysql** then click the **EXEC** button to create your database.
9. Now click the container for the **web** then go to **Settings** tab,  then **Ports**, and click the **MAC IP:PORT** provided.
10. Then you'll be able to see drupal on your browser, and Configure it to install.