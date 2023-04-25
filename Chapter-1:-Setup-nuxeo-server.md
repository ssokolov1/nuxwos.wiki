# Chapter 1: Setup nuxeo server

## Registration on Hyland site

Nuxeo is owned by Hyland software. Hyland provides access to certain free resources that users can take advantage.

* [Hyland Nuxeo University](https://university.hyland.com/pages/nuxeo) - there are a lot of free categorized videos that could explain how to implement common use cases using Nuxeo. This [requires registration](https://university.hyland.com/). 


## Registration on Nuxeo site

Another step is to register on nuxeo website. When we are not going to use premium features in this tutorial, some functionality is only unlocked after registration. 

One is the ability to download nuxeo binaries, second is to download addons from the [nuxeo marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace).

Even it says you are registering to studio trial, the trial term only applies to access nuxeo studio that this tutorial is not intend to use. When trial is expired, users can still download binary files and use other resources.

So register and it will let you download nuxeo distribution files. After registration you would need to wait for activation email and then enter your password.

[Registration Page](https://connect.nuxeo.com/register/#/)

## Free resources

After registration you can explore some free resources.

### API Explorer
* [Explorer](https://explorer.nuxeo.com/nuxeo/site/distribution/Nuxeo%20Platform-2021/listExtensionPoints) - list of customizable API endpoints. We will focus on this later in this tutorial. For now just bookmark the site.

### API Playground
[Playground for REST API endpoints](https://try.hyland.com/solutions/nuxeo/nuxeo-api-playground) - at the beginning you might find this tool of a little use as you do not have any particular use case in mind. However as you use nuxeo you might find helpful to visit this site in order to see which REST endpoints are available and align it with your specific use cases. 

When you have your own nuxeo instance running we will add this as an addon and run API playground locally. So you can explore REST endpoints directly against your local Nuxeo instance and its data storage.

### Marketplace

[nuxeo marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace) - this site provides access to free and premium extensions that nuxeo can offer. We will use some right from the start.


## Downloads:

After completing registration please download zip file with Nuxeo LTS 2021. Nuxeo is delivered as a server package that runs standalone. By default it uses H2 embedded database, embedded elasticsearch and chronicle queues.

Later we will explore a use case of running it with MongoDB, full fledged elasticsearch and kafka.

[Nuxeo Server Zip Archive](https://connect.nuxeo.com/nuxeo/site/connect/distributions/view/NX-DISTRIB-681)

If you are into this you might review different installation options [here](https://doc.nuxeo.com/nxdoc/tomcat-server-zip/) but chances are you would not need other than the one explained in this tutorial.


## Tutorial for mac and linux users

The rest of tutorial is focused on mac and linux users. Windows users would need to install git bash tool and use it for Linux like experience.

#### Clone project

```sh
cd ~/projects
git clone git@github.com:ssokolov1/nuxwos.git
```

Feel free to adjust folder names but from this moment let assume that folder “~/projects/nuxwos” is the place where all project files to be stored

#### Unzip nuxeo server

Copy downloaded nuxeo-server-tomcat-2021.1.zip file to folder ~/projects/nuxwos

```sh
cd ~/projects/nuxwos
unzip nuxeo-server-tomcat-2021.1.zip
mv nuxeo-server-tomcat-2021.1 server
cd server
```

Pay attention that file *./gitignore* contains entry for server directory to avoid committing it.

#### Edit nuxeo config file

```
cd ~/projects/nuxwos/server
vi bin/nuxeo.conf
```

As you can see I prefer to use vim but you can use any other editor of your choice. 

Important to note here that nuxeo server configuration is stored inside this file 

```
~/projects/nuxwos/server/bin/nuxeo.conf
```

As we going to work with this file a lot, it might make sense to create a shell alias or a script that when available in path will run the following command when executed in nuxeo server directory. 

```
#!sh
vi bin/nuxeo.conf
```

If you plan to work a lot with nuxeo projects then having shortcuts defined for common nuxeo operations might save you some time.


#### Notes for simple config file

Default nuxeo config file is rather long to explain but let spend some time to review a few essential properties

```
#Enable dev mode 
org.nuxeo.dev=true
```


* Define server URL

Nuxeo config file has a section to define publicly accessible server URL. It is done to let Nuxeo properly generate redirect links.

Default values should work for our simple training case. 

But if you configure nginx or apache servers to provide a web front for nuxeo then you would need to adjust below properties to match to publicly exposed server URLs


```sh
nuxeo.url=http://localhost:8080/nuxeo
nuxeo.virtual.host=http://localhost:8080/
org.nuxeo.ecm.contextPath=/nuxeo
```

But if nuxeo is hidden behind a web server:

```sh
nuxeo.virtual.host=https://nuxeo.domain.com/
nuxeo.url=https://nuxeo.domain.com/nuxeo
```
We will review this use case later.

#### Nuxeo ports

If by some reason you are not able to use default ports [check this document](https://doc.nuxeo.com/nxdoc/ports-usage-and-firewall-considerations/) to configure alternative port usage.

#### Use config file examples

When working in this tutorial we would need to change config properties multiple times. It might be easier to take advantage of provided examples

```sh
#Symlink nuxeo config file from tutorial example
cd ~/projects/nuxwos/server/bin
mv nuxeo.conf ~nuxeo.conf
ln -s ../../configuration/basic/nuxeo.conf ./nuxeo.conf 
```

### Use java 11

Before you start the server ensure you have JAVA_HOME pointing to JAVA 11.

Nuxeo requires this version to run as it the one that contains nashorn library. Alternatively use later version of Java but add [nashorn library to classpath](https://docs.oracle.com/javase/10/nashorn/introduction.htm#JSNUG136).


### Install free UI addon

Download addon from [this page](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-web-ui?version=3.0.3). You should be logged in to be able to download files. 

When you click “Install” on download page system will offer you to install addon using command line script directly from marketplace. This option works for paying customers. As we are trying to use nuxeo for free let just download package into *~/projects/nuxwos/server* and then run the command manually.

```sh
cd ~/projects/nuxwos/server
bin/nuxeoctl mp-install nuxeo-web-ui-3.0.3.zip
```

Let verify that package was installed

```sh
bin/nuxeoctl mp-list
```


It should show 

```sh
Local packages:
 addon     started	nuxeo-web-ui (id: nuxeo-web-ui-3.0.2)
```

#### Optional. Create a script to install addons

```sh
#!sh
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-11.0.10.jdk/Contents/Home

if [ $1 ];
  then
    $printf yes | ./bin/nuxeoctl mp-install $1
fi
```
It will install addon package provided as the first argument.

#### Optional. Reset server to a blank state

Data for H2 database, embedded elasticsearch and queues is stored in folder ./nxserver/data. In case if you want to start over after doing some erronios changes delete this folder

```sh
cd ~/projects/nuxwos/server
rm -rf nxserver/data
```


### Install additional addons

Repeat the previous step for 

* [nuxeo-csv](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-csv?version=2021.1.19)
* [nuxeo-api-playground](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-api-playground)
* [nuxeo-ai-core](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-ai-core?version=3.1.2-2021)

> Notice that some addon require a certain nuxeo version. You can determine your version of nuxeo by running command

```sh
bin/nuxeoctl showconf | grep org.nuxeo.ecm.product.version
```

So if you nuxeo version is 2021.19 then use addon version 2021.19. Sometimes it is not that easy to identify addon compatibility because they might depend on other addons like nuxeo-web-ui. In this case it requires a few tries to figure out which addon version is compatible with the current server version and other addons. 

### Configure log file
nuxeo logging configuration is stored inside file *~/projects/nuxwos/server/lib/log4j2.xml*

```sh
#Symlink logging config file from tutorial example
cd ~/projects/nuxwos/server/lib
mv log4j2.xml ~log4j2.xml
ln -s ../../configuration/basic/log4j2.xml log4j2.xml
```

### Start nuxeo server


```sh
cd ~/projects/nuxwos/server
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-11.0.10.jdk/Contents/Home 
bin/nuxeoctl startbg 
```

> I would suggest to wrap these commands in a script called nx_run. It will make it easier to start server next time

```sh
#!sh
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-11.0.10.jdk/Contents/Home 
./bin/nuxeoctl startbg
```

#### Monitor server log

tail -f ./log/server.log

> Again wrap it into a script nx_log. Will save you some time as checking nuxeo logs is a very common task

```sh
#!sh
tail -f ./log/server.log
```

#### Access web UI

http://localhost:8080/nuxeo/ui/#!/home Administrator:Administrator

Google chrome will warn you about username and password being too simple. 

Visit page http://localhost:8080/nuxeo/ui/#!/admin/user-group-management and create another user with more sophisticated credentials and add to administrators group


