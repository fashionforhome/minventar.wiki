### Requirements
1. [Vagrant](https://www.vagrantup.com/)

You can deploy Minventar on a development or testing environment fast and easy using Vagrant.

Just run `vagrant up` in the root directory to setup the web server and then run `vagrant up` again in the vagrant/mongodb-server directory to setup the MongoDB server.

Et voilà.

Now the project directory on your host is synced with the web root on the web server and you can access Minventar in your browser: http://192.168.1.5/minventar