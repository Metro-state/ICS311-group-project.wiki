# A versioning solution for your schema
Let us say we have 5 Developers.
Each time a Developer modifies the database (be it adding a column or changing the data),
everyone in the team must also update their database to match his/her.

### Or else,
- other team member's application will break because of not having the latest schema updates to match their codes
- other team member's schema start drifting away from their team

### To provide an efficient mean of versioning the database, Migration is introduced
- to version the schema accordingly
- to generate a version for each time the schema is change

I have written a small and easy-to-use [migration tool](https://github.com/Metro-state/ICS311-group-project/blob/master/migrate.php) (written in PHP) that would allow us to do that.

## The life cycle of schema changes:
- I want to set up the table that records what version of the schema:
  - ```migrate init```
  - this command sets up the table to store the version of the database
- When I want to make changes to the database:
  - I put any modifications of the SQL database into a .SQL file under the /sql directory
  - the convention for .SQL file name that have not been versioned: ```X_<filename>.sql```
  - this convention ensures that the .SQL have not yet been versioned
- When I am ready to upload the SQL file for my peers to update their schemas:
  - ```migrate add X_<filename>.sql```
  - this command renames the file name and replace X with the new version number
  - this command also appends an INSERT statement to the end of the .sql file to update the version
- I then update my database with the following command:
  - ```migrate up```
  - this commands updates the version of the schema to the latest
- Upload the .sql file to the remote repository for team members
  - ```git add <sql>.sql```
  - ```git commit -m "A meaningful message"```
  - ```git push origin <branch>```
- Once the .sql file looks good and has been merged into master, members will pull the changes
  - ```git pull``` to pull the new changes
  - ```migrate up``` to update the schema to the latest version and match other developers

## Commands
| Commands | Description |
| --- | --- |
| `migrate init` | Sets up the versioning schema to keep track of migrations |
| `migrate add X_<filename>.sql` | Adds a versioning to the schema script |
| `migrate up` | Updates the schema to the latest version and applies **ALL** migrations |
| `migrate version` | **(TODO)** Grabs the current version of the Schema |
| `migrate up <version>` | **(TODO)** Selects a specific version to migrate |
| `migrate down <version>` | **(TODO)** Selects a specific version to revert |
| `migrate list-versions` | **(TODO)** Lists all the migrations that have been performed |
| `migrate list-up` | **(TODO)** Lists all the migrations have not yet been performed |

## Requirements
- PHP 7.3.17
- MySQL
- Add PHP path to environment variable