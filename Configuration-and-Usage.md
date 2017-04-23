# Introduction
## General
The workflow of this app is like the following:
The nextcloud ocr app is installed within nextcloud via the app installation page. After the installation it will integrate in the files app: In the Nextcloud file list the OCR action is registered as a fileaction like the delete or download action. It will only show, if a file is selected that is compatible to ocr.

_Please consider, that sometimes after uploading the site has to be refreshed before processing of the newly uploaded files will work (Exception: "Wrong path parameter.")._

One can click on the ocr action button and a overlay option menu will appear (if everything is installed correctly. e.g. tesseract languages). It will give the option to select a language. Tesseract will process the file with the chosen language after one clicked "process".

**Depending on the filesize, especially when processing a pdf, the ocr process is a long running process (tested with 120KB -> 10s). It is absolutely recommended to do nothing with the files which are processed in nextcloud until processing finishes.**

## Detailed workflow
In detail (see picture below) the app will send a message via the message queueing capabilities of php in the background and adds it to a message queue (also called 'message channel'). Nothing else. The ocr processing will not be triggered as long as there is no OCRWorker up and running (For details see [usage](https://github.com/janis91/ocr/wiki/Configuration-and-Usage#configuration)). You can run as much OCRWorkers as you want to (it will give you parallelism capability in order to process big load faster). The worker waits for messages by the nextcloud ocr app on the message queue. The worker will start the ocr process for a specific file (information given by the message of the nextcloud ocr app). The worker will call ocrmypdf or tesseract, inform nextcloud via occ command that the ocr result is available and after finishing it will wait for the next message in order to do the same again.

![Message Queue](http://www.enterpriseintegrationpatterns.com/img/MessageChannelSolution.gif)

The app constantly checks for the status of the process and will notify the user on the nextcloud once the process finished.

# Configuration
## Manual Command / Cronjob
After you have installed all dependencies and the app itself, you will have to get the OCRWorker running in a seperate process (beside your server / nginx / apache). The worker is located in the *worker* directory of the ocr app directory (*server/apps/ocr/worker*). The user of the webserver (which is running nextcliud) has to start the file *OCRWorker.php* with the *php* command like follows:

``php OCRWorker.php``

**Please make sure, that you start this command with the user of your webserver (the one that runs nextcloud).**

*Also have in mind that you could use something like a cronjob for reinitialization after restart and `nohup` for executing still after you leave the shell or logout. Example:*

``sudo -u www-data nohup php /var/www/nextcloud/apps/ocr/worker/OCRWorker.php >/dev/null 2>&1 &``

## Usage with Supervisor
This is an example of a Supervisor configuration. Add it to your Supervisor configuration file (E.G. `/etc/supervisor/conf.d/ocrworker.conf`).

````
[program:ocrworker]
command=php **/path/to/server/**apps/ocr/worker/OCRWorker.php
numprocs=12
process_name=%(program_name)s_%(process_num)02d
user=www-data
autostart=true
autorestart=true
````

**Make sure, that your OCRWorker.php is executable (``chmod +x /path/to/server/apps/OCRWorker.php``).**


## Usage with systemd
Instead of running supervisor, [morph027](https://github.com/morph027) has added this to systemd:

``/etc/systemd/system/nextcloud-ocr-worker.service``:

````
[Unit]
Description=OCRWorker for Nextcloud OCR
After=apache2.service
JoinsNamespaceOf=apache2.service

[Service]
User=www-data
Group=www-data
ExecStart=/usr/bin/php APP_PATH/ocr/worker/OCRWorker.php
Nice=19
PrivateTmp=true
Restart=always

[Install]
WantedBy=multi-user.target
````

**Please consider:** Like @stweil stated in [this issue](https://github.com/janis91/ocr/issues/63#issue-209408113), the OCRWorker should be started by systemd like the apache service in order to work on Debian Stretch. (Thank you for figuring this out btw!)