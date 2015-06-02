# General information


amsl is an [OntoWiki](https://github.com/AKSW/OntoWiki)-based ERM tool that provides support for many ERM-related workflows. For general installation issues see the [official wiki](https://github.com/AKSW/OntoWiki/wiki/GetOntowikiUsers).
# Requirements 

To run amsl you need to make sure you have the following software installed:

* Operating system 
	* Linux 
	* OSX
	* Windows (OntoWiki, the system amsl is based on, runs on Windows, however it has not been tested with the amsl-specific changes thus far)
* HTTP Server
	* Apache HTTP Server
	* Nginx
* PHP

The following software requirements will be explained in detail in the course of this wiki: 

* PHP/ODBC configuration
* Database: Virtuoso Triple Store


# Installation on Ubuntu Linux > 14.04

The following section covers the installation on an Ubuntu 14.04 machine. If you want to use a different Linux distribution you have to find

## PHP5/ODBC on Apache2

### Prerequisites

* Apache2 webserver
* PHP

### Installation

To enable ODBC the following packages have to be installed: 

	$ sudo apt-get install php5-odbc libapache2-mod-php5

### Configuration

Now some adjustments have to be made. Open the `php.ini` (locate with `locate php.ini`) and change the following parameters:

	max_execution_time = 120
	memory_limit = 512M
	upload_max_filesize = 128M 
	post_max_size = 256M
	short_open_tag = On

## Virtuoso Triple Store

There are multiple ways of installing Virtuoso. For a productive environment we recommend installing it by using the repository or building it from source. If you want to try amsl or install it on a developer machine we recommend using Docker.

We recommend using the latest version 7.x, however 6.1.8 also works.

### Installation

#### Using the repository

Virtuoso can be installed by using the repository. 

	$ sudo apt-get install virtuoso-opensource

Installing it from the repository also linkes the application as a service. You can now check if Virtuoso is running:

	$ sudo service virtuoso-opensource-6.1 status

Also Virtuosos Conductor GUI should be accessible at [http://localhost:8890/](http://localhost:8890/) 



#### Building from source

The official OntoWiki wiki provides instructions how to compile Virtuoso from source [here](https://github.com/AKSW/OntoWiki/wiki/VirtuosoBackend#compiling-virtuoso).

#### Using the Docker container

To install docker see the [official documentation](https://docs.docker.com/installation/#installation). We provide a ready-to-go docker container that can be found [here](https://github.com/amsl-project/docker-virtuoso/tree/7.2.0.1). All instructions how to run the container can be found there as well.

### Configuration


# Installation on OSX 10.10 Yosemite

## General

* we recommend to use [Homebrew](http://brew.sh/) to install most of the software requirements
* OSX comes with a built-in Apache2 webserver, however, our tests showed that a fresh nginx installation via *Homebrew* provides a more lightweight, faster and more reliable webserver. [Here](http://www.robertmulley.com/tutorial/nginx-install-and-setup-mac-os-x-yosemite/) is a good tutorial how to install both nginx and php on OSX.
* the configurations made in the section above are also applicable for OSX (like the `php.ini` changes)
* since Virtuoso is not available in *Homebrew* we recommend using our docker image as mentioned above.