# Introduction
Nextcloud OCR (optical character recognition) processing for images and PDF with tesseract-ocr and OCRmyPDF brings OCR capability to your Nextcloud.
The app uses a docker container with tesseract-ocr, OCRmyPDF and communicates over redis in order to process images (png, jpeg, tiff) and PDF asynchronously and save the output file to the source folder in nextcloud. That for example enables you to search in it. (Hint: currently not all PDF-types are supported, for more information see [here](https://github.com/jbarlow83/OCRmyPDF))

# Limitations
Currently the app is not working with any activated encryption, nor is it working with files shared via external storage or federated sharing. This has to be considered. If one wants to process such a file, it must be copied to the local environment.

# Setup
The OCR app consists of two main parts: The **Nextcloud app** and the **OCR worker**.

In order to setup these parts to get them working together, you can basically read through the wiki pages.
Moreover you can setup the environment in two somehow different ways that are described in the following sections.

## Cloud / Docker setup (preferred way)
The cloud or Docker setup is the preferred way to get things together. It's much easier as Docker will put everything you need for the OCR worker in the right place and you can configure everything much easier. In order to build this environment you need the following dependencies:
 - **[Nextcloud 12](https://nextcloud.com/)**. For older versions take an older major version of this app.
 - **Linux** server as environment. (tested with Debian 8, Raspbian and Ubuntu 14.04 (Trusty))
 - **Docker** is used for processing files. tesseract-ocr and OCRmyPDF reside in a docker container.
 - **php-redis** is used for the communication and has to be a part of your php.

Please read this [documentation](https://github.com/janis91/ocr/wiki/Installation-and-Configuration-(Cloud---Docker-setup)) if you want to follow the suggested way.

## Local setup (not suggested)
This way of setting things up is not suggested because you could also setup the Docker environment locally and do not have to be inside a cloud environment necessarily. But you also have the possibility (mainly because of backwards compatibility reasons), to install the [Tesseract](https://github.com/tesseract-ocr/tesseract), [OCRmyPDF](https://github.com/jbarlow83/OCRmyPDF), [NodeJS](https://github.com/nodejs/node) (for the worker) and Redis locally and run the node script `start` like the php worker for version < 3.x. If you want to setup the environment like that you can find the documentation for installation at the corresponding github repositories (and a little bit [here](https://github.com/janis91/ocr/issues/119#issuecomment-325323656)). For the installation part you can also have a look into the Dockerfile of the worker, but without warranty. For the configuration part you can read [this](https://github.com/janis91/ocr/wiki/Installation-and-Configuration-(Cloud---Docker-setup)#configuration).