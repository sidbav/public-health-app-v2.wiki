Run these commands after merging changes on to the main branch so that it can be deployed to heroku.

* git checkout main
* git pull
* git push heroku main --> to push the current head of your main branch to Heroku
* heroku run rake db:migrate  --> for database migration

Verify your changes and here is the link for the app: https://healthapp.herokuapp.com/