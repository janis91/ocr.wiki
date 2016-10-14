# Introduction
The workflow of this app is like the following:
The nextcloud ocr app is installed within nextcloud via the app installation page. After the installation it will integrate in the files app: A menu item is added to each file's action menu, as well as to the top bar, if a file is selected that is compatible to ocr. One can click on the ocr action button and a overlay option menu will appear (if everything is installed correctly. e.g. tesseract languages). It will give the option to select a language. Tesseract will process the file with the chosen language after one clicked "process".

In detail (see picture below) the app will send a message via the message queueing capabilities of php in the background and adds it to a message queue (also called 'message channel'). Nothing else. The ocr processing will not be triggered as long as there is no OCRWorker up and running (For details see [usage](https://github.com/janis91/ocr/wiki/Configuration-and-Usage#usage--configuration)). You can run as much OCRWorkers as you want to (it will give you parallelism capability in order to process big load faster). The worker waits for messages by the nextcloud ocr app on the message queue. The worker will start the ocr process for a specific file (information given by the message of the nextcloud ocr app). The worker will call ocrmypdf or tesseract, inform nextcloud via occ command that the ocr result is available and after finishing it will wait for the next message in order to do the same again.

![Message Queue](http://www.enterpriseintegrationpatterns.com/img/MessageChannelSolution.gif)

The app constantly checks for the status of the process and will notify the user on the nextcloud once the process finished.

# Usage / Configuration
After you have installed all dependencies and the app itself, you will have to get the OCRWorker running in a seperate process (beside your server / nginx / apache). The worker is located in the *worker* directory of the ocr app directory (*server/apps/ocr/worker*). The user of the webserver (which is running nextcliud) has to start the file *OCRWorker.php* with the *php* command like follows:

``php OCRWorker.php``

**Please make sure, that you start this command with the user of your webserver (the one that runs nextcloud).**

*Also have in mind that you could use something like a cronjob for reinitialization after restart and `nohup` for executing still after you leave the shell or logout. Example:*

``sudo -u www-data nohup php /var/www/nextcloud/apps/ocr/worker/OCRWorker.php >/dev/null 2>&1 &``

# Usage with Supervisor
This is an example of a Supervisor configuration. Add it to your Supervisor configuration file (E.G. `/etc/supervisord.conf`).

````
    [program:myworker]
    command=php /path/to/server/apps/OCRWorker.php start --daemon=false
    numprocs=12
    autostart=true
    autorestart=true
````

**Gearman is not longer supported and used**