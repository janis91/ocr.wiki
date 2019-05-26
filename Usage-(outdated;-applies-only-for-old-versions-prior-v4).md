# Limitations
Currently the app is not working with any activated encryption, nor is it working with files shared via external storage or federated sharing. This has to be considered. If one wants to process such a file, it must be copied to the local environment.


# Usage
After installation and configuration you can start a OCR process for every supported image or PDF either by clicking on the file actions menu entry or by selecting one or multiple files within the files app and choosing the ocr action in the top bar.

![File selection](https://raw.githubusercontent.com/janis91/ocr/master/screenshots/sc1.png)

A selection popup will appear, that asks for the language of the file(s) and other options like for replacing the original file.

The process will start and a status will be displayed on the top.

![OCR Process](https://raw.githubusercontent.com/janis91/ocr/master/screenshots/sc2.png)

After processing the files are added to the same folder and are named like: `<filename>.*`

Another (rare) possibility is that an error occurred during processing. If this happened, an entry will be added to the personal settings page's ocr section. It will show you more detail of why this error occurred and you are able to delete this entry.

![Personal settings OCR section](https://raw.githubusercontent.com/janis91/ocr/master/screenshots/sc3.png)

As an administrator you will see even more details in the logs.

Enjoy OCR in Nextcloud :)