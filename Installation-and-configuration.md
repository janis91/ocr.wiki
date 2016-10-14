# Installation
## Tesseract
In order to install Tesseract (which delivers the core OCR capabilities) on Ubuntu or Debian you can just install it via apt-get:

``sudo apt-get install tesseract-ocr``

After the installation of tesseract you only will have the english language available. If you want to have more options, you can install an additional language package like follows:

``sudo apt-get install tesseract-ocr-deu``

For further information look on:
- [Compilation](https://github.com/tesseract-ocr/tesseract/wiki/Compiling)
- [Pre-built package](https://github.com/tesseract-ocr/tesseract/wiki)

**Please consider that the ocrmypdf as well as the tesseract command have to be available for the webserver user.**

## OCRmyPdf
For detailed process information regarding the installation look [here](https://github.com/jbarlow83/OCRmyPDF#installation).

**Please consider that the ocrmypdf as well as the tesseract command have to be available for the webserver user.**

# Configuration / Administration
## Manually usage
After you have installed all dependencies and the app itself, you will have to get the OCRWorker running in a seperate process (beside your server / nginx / apache). The worker is located in the *worker* directory of the ocr app directory (*server/apps/ocr/worker*). The user of the webserver (which is running nextcliud) has to start the file *OCRWorker.php* with the *php* command like follows:

``php OCRWorker.php``

**Please make sure, that you start this command with the user of your webserver (the one that runs nextcloud).**

*Also have in mind that you could use something like a cronjob for reinitialization after restart and `nohup` for executing still after you leave the shell or logout. Example:*

``sudo -u www-data nohup php /var/www/nextcloud/apps/ocr/worker/OCRWorker.php >/dev/null 2>&1 &``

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