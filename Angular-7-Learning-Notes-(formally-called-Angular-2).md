**Angular JS in Linux- Centos 7**

Angular 7 vs Angular 2 : both are same but Angular 7 is improved version

**Install Node JS**

Node JS would require for Angular CLI

download linux version and follow below instructions to install it.

https://github.com/nodejs/help/wiki/Installation

**Angular CLi**

https://cli.angular.io/

* npm install -g @angular/cli
* ng new my-dream-app (Name as per your requirement)
  1.    Answer questions like do you want routing? y
* cd my-dream-app
* ng serve (To bring up development server).

 http://localhost:4200/ to see the new app run

sudo npm install -g @angular/cli
ng new angularShowCase
? Would you like to add Angular routing? Yes
? Which stylesheet format would you like to use? CSS

[angular@angularmachine Documents]$ cd angularShowCase/
[angular@angularmachine angularShowCase]$ ng serve

**Install Visual Studio code**

yum install libXScrnSaver

download rpm and install in centos linux
rpm -i code-1.34.0-1557958058.el7.x86_64.rpm

**Install Google Chrome in linux (rpm)**
rpm -i google-chrome-stable_current_x86_64.rpm 
warning: google-chrome-stable_current_x86_64.rpm: Header V4 DSA/SHA1 Signature, key ID 7fac5991: NOKEY
error: Failed dependencies:
	/usr/bin/lsb_release is needed by google-chrome-stable-74.0.3729.157-1.x86_64
	libappindicator3.so.1()(64bit) is needed by google-chrome-stable-74.0.3729.157-1.x86_64
	liberation-fonts is needed by google-chrome-stable-74.0.3729.157-1.x86_64
Solution: sudo yum install ./google-chrome-stable_current_x86_64.rpm 
https://www.cyberciti.biz/faq/howto-install-google-chrome-on-redhat-rhel-fedora-centos-linux/
  
google-chrome &


