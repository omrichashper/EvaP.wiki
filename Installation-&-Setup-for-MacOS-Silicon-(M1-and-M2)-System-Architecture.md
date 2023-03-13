# Overview

As EvaP was a project before the release of the new Macs, certain components and instructions regarding installation and set-up of the project don't work/apply for the new Apple Macs with the M1/M2 Chips. This document is formulated as a step-by-step instruction guide that can be followed by potential contributors that want to run the project locally on their newer Macs.

To successfully install and set up the project locally, you will be utilizing:
* Docker Desktop App/Docker Compose
* Vagrant
* apt

## Prerequisites

If you haven't already, please follow the instructions below and run the corresponding commands:

1. Install Vagrant: `brew install hashicorp/tap/hashicorp-vagrant`
2. Fork the EvaP Repository
3. Clone your forked EvaP Repository: `git clone --recurse-submodules {your repo link}`

## Installation and Setup Instructions

_Please be sure not to skip any of the following steps._

### Local Setup

1. From your terminal in the home directory, run the command: `vagrant plugin install vagrant-docker-compose`
2. Enter the directory with your project and run the following command, to make sure it downloaded successfully: `vagrant plugin list`
3. Install the Docker Desktop App with Apple Silicon from the following link: [Docker Desktop App Installation for Macs](https://docs.docker.com/desktop/install/mac-install/)
4. Now enter the following command to create the Docker container: `vagrant up --provider docker`
5. Once that is complete, open your Docker app and confirm that a container was created with EvaP in the name. Next, run the command: `vagrant provision`
6. Once that terminates, run the following command to enter the virtual environment: `vagrant ssh`

### Setting up the Virtual Environment

_All steps from here-on-out must be done in the Virtual Environment_

To install apt, simply run the following commands:

1. `sudo apt update`
2. `sudo apt install software-properties-common`
3. `sudo apt update`

_Instructions taken from: [PhoenixNAP](https://phoenixnap.com/kb/add-apt-repository-command-not-found-ubuntu)_

Continue by entering the following commands:

1. `sudo add-apt-repository ppa:deadsnakes/ppa`
2. `sudo apt-get update`
3. `sudo apt-get install python3.7 python3.7-dev apache2-dev`

Enter the /opt/evap/ directory and run the proceeding commands:

1. `cd /opt/evap/`
2. `python3.8 -m venv env`
3. `env/bin/pip install mod_wsgi`

Now you need to add an apache configuration file. 

1. Enter the command: `cat > apache.conf`
2. Paste the contents in the [apache.conf File](files/apache.conf "apache.conf File") to the terminal and enter `Ctrl + D` to save the document.
3. Confirm the document was saved by entering the command: `less apache.conf`

Now we need to enable the wsgi module for Debian and for Ubuntu. The steps we took have already done so for Ubuntu, so for Debian, enter the following commands:

1. `sudo apt-get install libapache2-mod-wsgi-py3`
2. `sudo a2enmod wsgi`

Finally, there are a few more things that you need to install in the virtual environment, before you can actually run your files. Please execute the following commands:

1. `sudo apt install chromium-browser`
2. `npm install typescript`

## Running EvaP

Now that you have finished installing and setting up everything that you need, you are ready to run your project.

1. Enter the following command to run your server: `python3 manage.py run`
2. Visit [localhost](https://localhost:8000)

To log in, use the following credentials:

1. UN: evap@institution.example.com
2. PW: evap

After logging in, you should now see the EvaP Home Page!