1. Setup a web server (I recommend Apache2) with MySQL database (as there are many ways to do this, I'm not going to provide a tutorial here - but they are fairly easy to find online).

2. Connect to your MySQL database as `root` user.

3. Create a database named `revisioncards` and execute the commands in the `database.sql` file.

4. Create a new user to access the `revisioncards` database. <br/>
`CREATE USER '<USERNAME>'@'%' IDENTIFIED BY '<PASSWORD';` <br/>
`GRANT SELECT, UPDATE, INSERT, DELETE ON revisioncards.* to '<USERNAME>'@'%';`

5. Flush the privilege table to finalise the creation of the database and user <br/>
`FLUSH PRIVILEGES;` 

6. Clone this repository onto your web server <br/>
`git clone https://github.com/RM220507/OnlineRevisionCards.git`

7. Edit the variables within `credentials.php` to be your username, password and server address.