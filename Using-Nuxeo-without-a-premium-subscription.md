# Using Nuxeo Without Studio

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
* [Explorer][https://explorer.nuxeo.com/nuxeo/site/distribution/Nuxeo%20Platform-2021/listExtensionPoints] - list of customizable API endpoints. We will focus on this later in this tutorial. For now just bookmark the site.

### API Playground
[Playground for REST API endpoints](https://try.hyland.com/solutions/nuxeo/nuxeo-api-playground) - at the beginning you might find this tool of a little use as you do not have any particular use case in mind. However as you use nuxeo you might find helpful to visit this site in order to see which REST endpoints are available and align it with your specific use cases. 

When you have your own nuxeo instance running we will add this as an addon and run API playground locally. So you can explore REST endpoints directly against your local Nuxeo instance and its data storage.

### Marketplace

[nuxeo marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace) - this site provides access to free and premium extensions that nuxeo can offer. We will use some right from the start.


## Downloads:

After completing registration please download zip file with Nuxeo LTS 2021. Nuxeo is delivered as a server package that runs standalone. By default it uses H2 embedded database, embedded elasticsearch and chronicle queues.

Later we will explore a use case of running it with MongoDB, full fledged elasticsearch and kafka.

https://connect.nuxeo.com/nuxeo/site/connect/distributions/view/NX-DISTRIB-681

If you are into this you might review different installation options here but chances are you would not need it.

https://doc.nuxeo.com/nxdoc/tomcat-server-zip/ 

Mac Users

Create project directory

cd ~/projects
mkdir nuxwos
cd nuxwos

Feel free to adjust folder names but from this moment let assume that folder “~/projects/nuxwos” is the place where all project files to be stored

Unzip nuxeo server

Copy downloaded nuxeo-server-tomcat-2021.1.zip file to folder ~/projects/nuxwos

cd ~/projects/nuxwos
unzip nuxeo-server-tomcat-2021.1.zip
mv nuxeo-server-tomcat-2021.1 server
cd server



Edit nuxeo config file

cd ~/projects/nuxwos/server
vi bin/nuxeo.conf

As you can see I prefer to use vim but you can use any other editor of your choice. 

Important to note here that nuxeo server configuration is stored inside this file ~/projects/nostudio/server/bin/nuxeo.conf

As we going to work with this file a lot, it might make sense to create a shell alias or a script that when available in path will run the above command. 

If you plan to have a lot of nuxeo projects going then having shortcuts defined for common nuxeo operations might save you sometime.



#!sh
vi bin/nuxeo.conf



Notes for simple config file

Default nuxeo config file is rather long and let focus on some essential properties

```
#Dev mode to true
org.nuxeo.dev=true
```


#### Server URL

Nuxeo config file has a section to define publicly accessible server URL. It is done to let Nuxeo properly generate redirect links.

Default values should work for our simple training case. 

But if you configure nginx or apache servers to provide a web front for nuxeo then you would need to adjust below properties to match to publicly exposed server URLs

nuxeo.url=http://localhost:8080/nuxeo
nuxeo.virtual.host=http://localhost:8080/
org.nuxeo.ecm.contextPath=/nuxeo
# If nuxeo is hidden behind a web server:
# nuxeo.virtual.host=https://nuxeo.domainone.com/
# nuxeo.url=https://nuxeo.domainone.com/nuxeo


If by some reason you are not able to use default ports[, use this document](https://doc.nuxeo.com/nxdoc/ports-usage-and-firewall-considerations/) to configure other ports.

#### Install free UI addon

Download addon from [this page](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-web-ui). You should be logged in to be able to download files. 

When you click “Install” on download page system will offer you to install addon using command line script directly from marketplace. This option works for paying customers. As we are trying to use nuxeo for free let just download package into ~/projects/nostudio/server and then run the command manually.



cd ~/projects/nostudio/server
bin/nuxeoctl mp-install nuxeo-web-ui-3.0.21.zip

Let verify that package was installed

bin/nuxeoctl mp-list



It should show 

Local packages:
 addon     started	nuxeo-web-ui (id: nuxeo-web-ui-3.0.21)



#### Optional. Reset server to a blank state

H2 database, embedded elasticsearch and queues are stored in folder ./nxserver/data. In case if you want to start over after doing some problematic changes delete this folder

cd ~/projects/nuxwos/server
rm -rf nxserver/data

#### Start server

Before you start the server ensure you have JAVA_HOME pointing to JAVA 11. Nuxeo requires this version to run

cd ~/projects/nuxwos/server
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-11.0.10.jdk/Contents/Home 
bin/nuxeoctl startbg 

#### Monitor server log

tail -f ./log/server.log

#### Access web UI

http://localhost:8080/nuxeo/ui/#!/home Administrator:Administrator

Google chrome will warn you about username and password being too simple. Visit page http://localhost:8080/nuxeo/ui/#!/admin/user-group-management and create another user with more sophisticated credentials and add to administrators group

### Using resources provided with this tutorial

#### Checkout git project

```sh
cd ~/projects/nuxwos
git clone git@github.com:ssokolov1/nuxwos.git
```

#### Use config file examples

When working in this tutorial we would need to change config properties multiple times. It might be easier to take advantage of provided examples

```sh
#Symlink nuxeo config file from tutorial exmample
cd ~/projects/nuxwos/server/bin
rm -rf nuxeo.conf
ln -s ../../nuxwos/configuration/basic/nuxeo.conf ./nuxeo.conf 
```