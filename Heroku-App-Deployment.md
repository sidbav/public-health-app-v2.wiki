### Heroku Installation:

Install [Heroku command line tool](https://devcenter.heroku.com/articles/heroku-cli#install-with-ubuntu-debian-apt-get)

### Authenticate with Heroku CLI:

Run heroku login and follow the prompts.
For terminal without a browser, follow [these steps](https://devcenter.heroku.com/articles/authentication#logging-in-without-a-browser).
Navigate to your app's root directory.

Create a new app "container" on Heroku using `heroku create <APP NAME>`.

Verify the association by running `git remote show heroku`.

Deploy your app using `git push heroku main`.

Access your app https://<APP NAME>.herokuapp.com.



**Adding the Heroku App to your local copy of the repo (This only needs to be ran once, I think you need to be signed into the Heroku CLI):**
```
heroku git:remote -a healthapp
```

Run these commands after merging changes on to the main branch (After a PR) so that the latest changes can be deployed to Heroku.

```
git checkout main && git pull
```
```
git push heroku main # --> to push the current head of your main branch to Heroku
```
```
heroku run rake db:migrate # --> for database migration on Heroku side of things. 
```
## SEEDING DOES NOT NEED TO BE RAN EVERYTIME WE DEPLOY! This is something that in theory should only be ran ONCE!
```
heroku run rake db:seed # --> for seeding the database on Heroku with required tables. The db/seed.rb file should have tables that are not in the database.
```

Verify your changes and here is the link for the app: https://healthapp.herokuapp.com/

Test out your new feature and MAKE SURE it works as expected, if there are any issues, ROLLBACK to the last working version. Refer to rollback instructions here: https://blog.heroku.com/releases-and-rollbacks#rollbacks 
- I recommend if doing a rollback DO it in the dashboard since it is very user friendly. 