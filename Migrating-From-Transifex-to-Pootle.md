Welcome to the wg-a-team wiki!


## 1. What is Pootle
Pootle is an open source translation service that allows its projects an easy / cooperated way to localize(translate) their products. It currently supports more than 40 languages & counting - it also has a huge community of translators that contribute to the localization of projects.

## 2. What is Yendex.
Pootles Translating community has translated many words in different languages, this will make your projects translations fast.
Unfortunately, they haven't translated each and every word - Thats where Yandex comes in, to translate the words Pootle cannot translate

Yandex is an  online machine translation service that supports more than 90 languages and can translate separate words or complete texts.( Access to Yandex's API will allow out pootle server to get its Yandex services).
https://tech.yandex.com/translate/

## 3. Setting Up Pootle
Let's setup the pootle server to start on our translations.

## 1. Setup the requirements `{ Redis Server }`
- https://medium.com/@petehouston/install-and-config-redis-on-mac-os-x-via-homebrew-eb8df9a4f298

## 2. Create a directory `{mkdir pootle}` ## where we will setup our virtual env
- setup the virtual env and activate it `{ pootle supports python version = 2.* }`
- Install pootle with all its dependencies using `{ pip install --process-dependency-links Pootle }`
- Innitialize pootle to create a config file using `{ pootle init }`

## 3. Run an RQ Worker
 -  In a different terminal using the same virtual env, run an rq worker `{ pootle rqworker & }`

##  4. Populate the Pootle Db
- `{ pootle migrate }`
- `{ pootle initdb }` - this takes some time to innitialise the database

## 5. Create a super user
- create a superuser to manage the pootle server using - `{ pootle createsuperuser }`
- verify the user to start accessing the server using - `{ pootle verify_user admin }` 

## 6. Run The server
- Start and run the pootle server using this command - { pootle runserver --insecure }

- For more Info Follow - [Link](http://docs.translatehouse.org/projects/pootle/en/stable-2.8.x/server/installation.html#installation)


## 7. Create a project
- By now you have logged in and viewed most of the pootle functionality.

- Follow this guide to add your django application to the pootle server for translations - [Guide](http://docs.translatehouse.org/projects/pootle/en/stable-2.8.x/server/project_setup.html)



- At the point of setting the project settings/details - ensure that your Pootle setup has the very same entry options as the ones in the provided documentation. if they aren't consider installing again making sure you have installed the right Pootle (2.8) version.

Below is an example of some of the entries to make...
***


- File type => Gettext PO
- project Tree style => Django style
- path/url => ~/Users/code/wger `{point to your django project }`
- the rest of the settings are probably just fine


- Update the Pootle stores using `pootle update_stores --project=project-name`

- To update Pootle translations in the database `pootle update_stores --project=my-project --language=templates`

## Yendex

- At this point I would advise to add Machine Translations like using google translate or yandex translate. Note that yendex is completely free to use unlike google and can get it's api key from `https://tech.yandex.com/keys/get/?service=trnsl`

- From the Pootle main dashboard page, select the application and go on to select the language and then select continue translation.
    After translating, to sync your files  run `pootle fs sync project_name`
