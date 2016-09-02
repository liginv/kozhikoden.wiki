# Deployment instructions from *nix systems
1. Download and install [heroku command line tools](https://devcenter.heroku.com/articles/heroku-command-line) :arrow_down:  
2. Check heroku is correctly install by doing `heroku --version` :white_check_mark: 
3. Git clone the [kozhikoden app] (https://github.com/liginv/kozhikoden).
4. Do a `cd kozhikoden`
5. Login with your heroku credentials by `heroku login` :unlock: 
6. To initialize the app in your heroku account do `heroku create` :point_right: this will create 
    a heroku app with some fancy name eg: _falling-wind-1624_ :dash: 
7. Verify the heroku git remote by doing a `git remote -v` :white_check_mark: 
8. Finally deploy the app in heroku with `git push heroku master` :cloud: 

### Issues:
If heroku deployment fails with error _heroku config:set DEBUG_COLLECTSTATIC=1_ :x: 

1. `heroku config:set DISABLE_COLLECTSTATIC=1` :bow: 
2.  Try `git push heroku master` again and it should work :+1: 

Feel free to comment or open issues if something is not clear. :information_desk_person: 