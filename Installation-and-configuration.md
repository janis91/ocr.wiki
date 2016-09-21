# Installation
## Tesseract
## OCRmyPdf
# Configuration / Administration
## Manually usage
After you have installed all dependencies and the app itself, you will have to get the OCRWorker running in a seperate process (beside your server / nginx / apache). The worker is located in the *worker* directory of the ocr app directory (*server/apps/ocr/worker*). The user of the webserver (which is running nextcliud) has to start the file *OCRWorker.php* with the *php* command like follows:

``php OCRWorker.php``

The worker and the client (your nextcloud server) are configured for the server address 127.0.0.1 port 4730 (this is the standard configuration for gearman-job-server).

**Please make sure, that you start this command with the user of your webserver (the one that runs nextcloud).**

*Also have in mind that you could use something like a cronjob for reinitialization after restart and `nohup` for executing still after you leave the shell or logout.*

## Usage with Supervisor
This is an example of a Supervisor configuration. Add it to your Supervisor configuration file (E.G. `/etc/supervisord.conf`).

````
    [program:myworker]
    command=php /path/to/server/apps/OCRWorker.php start --daemon=false
    numprocs=12
    autostart=true
    autorestart=true
````

**Gearman is not longer supported and used**