# Requirements
- this template only supports linux hosts
- you need vagrant installes (http://www.vagrantup.com). Vagrant wil automatically install virtualbox
- you need following vagrant plugins:
* vagrant-hostmanager
* vagrant-bindfs
* vagrant-vbguest

# run the box
just do 'vagrant up' and the script will build a fully functional webserver running php, apache and mysql. The script will install the latest drupal version and import configuration from the config directory. Once provisioning is complete composer will create a lock file with the current version of drupal.

after the provisioning process you can navigate to your drupal installation on http://webserver.intranet to use the site

