Welcome to the numbers wiki!
### Heroku
[Getting Started on Heroku with Python](https://devcenter.heroku.com/articles/getting-started-with-python)
## New instance
```
heroku create  
git push heroku master  
heroku ps:scale web=1  
heroku open  
heroku addons:create heroku-postgresql:hobby-dev
```

## Attach
`heroku git:remote -a [APP]`

## Deploying code
```
git push heroku master
```

### Database
Total guide [here](https://devcenter.heroku.com/articles/heroku-postgres-import-export)
In short:
`pg_dump -Fc --no-acl --no-owner -h localhost -U postgres Numbers >  Numbers.dump
upload to s3
heroku pg:backups:restore  URL DATABASE_URL
`
