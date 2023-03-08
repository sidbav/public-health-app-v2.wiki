This wiki is specifically for windows, but for mac you can follow the [this medium article](https://medium.com/geekculture/ruby-on-rails-switch-from-sqlite3-to-postgres-590009645c25) for initial installation (to be able to run step 3 successfully)and other steps are same.

Steps to shift to Postgres for local development:
1. Install PostgreSQL for windows using this [installer](https://sbp.enterprisedb.com/getfile.jsp?fileid=1258320), during installation it will ask for superuser password (set it to something simple and remember it)
2. Add the environment variable path for PostgreSQL [refer this](https://sqlbackupandftp.com/blog/setting-windows-path-for-postgres-tools)
3. You can now check in command prompt and run 'psql --version' it should display 'psql (PostgreSQL) 15.2' if correctly installed and path is mentioned
4. Pull the latest commit for shifting to PostgreSQL locally and change the password in database.yml to your superuser passowrd. (Dont know for sure same database.yml file would work or not)
5. Open terminal in your app, run the following commands in vscode terminal:
   1. 'rails db:setup'
   2. 'rails db:rollback STEP=10000'
   3. 'rails db:migrate'
   4. 'rails db:seed'

5. Install the PostgreSQL extension in VS code by Chris Kolkman and follow the gif given in description.
6. To view any database: go to PostgresSQL Explorer from lefthand side toolbar, and right-click on the table you want and select the top 1000 rows. Alternatively you can run any query by 'New Query' option, write some sql query and selecting all the statements, right click select run query.

Done!!

For MacOS, pretty much just install this app -> https://postgresapp.com/, and keep it running, and essentially just follow the steps from 4 - 6 and you it should work. 
