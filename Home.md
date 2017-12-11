# **Welcome to the dori-app wiki!**

Here's a list of useful ressources 👍 


## **Frontend**

* [Frontend checklist ](https://github.com/thedaviddias/Front-End-Checklist)

## **Heroku setup**

:white_check_mark: Automatic deploys from  master are enabled

Every push to master will deploy a new version of this app. Deploys happen automatically: be sure that this branch in GitHub is always in a deployable state and any tests have passed before you push.


## **Gems documentation**

* [Devise](https://github.com/plataformatec/devise)
* [Geocoder](https://github.com/alexreisner/geocoder)
* [Typed.js](https://github.com/mattboldt/typed.js)
* [SimpleForm](https://github.com/plataformatec/simple_form) 
* [Capybara (testing)](https://github.com/teamcapybara/capybara)

## **Mobile first, fine but how should I use my device when working on local ?**

1. If your local server is running, kill it.
2. rails s -b 0.0.0.0
3. Settings > Network > Advanced > TCP/IP
4. Have a look to your IPv4 address (something like 10.0.0.206)
5. Open your mobile browser (Safari or Chrome) and type your IPv4 address on the url bar + :3000 after the IP
6. Enjoy the ride !