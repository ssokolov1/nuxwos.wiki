Nuxeo needs the following software to be installed:

* JDK 11

```sh
sudo apt-get install openjdk-11-jdk
```

* ffmpeg

```sh
sudo apt-get install ffmpeg
```

* imagemgk

```sh
#ubuntu
sudo apt-get install imagemagick
``` 

* libre office

```sh
sudo apt-get install libreoffice
```

* exiftool

```sh
sudo apt-get install libimage-exiftool-perl
```

* ccextractor

```sh
sudo apt-get install ccextractor
```

* mongodb (optional)
```sh
sudo apt-get install mongodb
```

* kafka (optional)
```sh
wget https://downloads.apache.org/kafka/3.4.0/kafka_2.12-3.4.0.tgz
```

# Nuxeo Source Code

Clone these git repositories to get access to nuxeo source code. 

It is very helpful especially when customizing user interface

```
#General UI package
git clone git@github.com:nuxeo/nuxeo-web-ui.git

#Some additional UI elements
git clone https://github.com/nuxeo/nuxeo-ui-elements
```