The **m2e-android** project uses [Travis](http://travis-ci.org/) to continuously integrate its code. To help diagnose issues with Travis, we have added a [Vagrant](http://www.vagrantup.com/) image and provisioning script that simulates a Travis CI build.

To use this please follow these steps:

1. Install [Vagrant](http://www.vagrantup.com/downloads.html).
2. Execute `vagrant up`.

You can then get screenshots by logging into a stalling instance as follows:

```
$ vagrant ssh
$ sudo apt-get install imagemagick`
$ cd /vagrant
$ import -display :99 -window root screenshot.png
```