# Requirements
* Docker version 19.03.13
* Docker-compose version 1.27.4
* MongoDB
* Java 11
* RabbitMQ

## Installing JAVA 11 (Ubuntu)
`sudo add-apt-repository ppa:openjdk-r/ppa`

`sudo apt-get update`

`sudo apt install openjdk-11-jdk`

## Installing Gradle 6.6.1 (Ubuntu)
`curl https://downloads.gradle-dn.com/distributions/gradle-6.7-bin.zip --output gradle-6.7.zip`

`sudo mkdir /opt/gradle`

`sudo mv gradle-6.7.zip`

`sudo unzip -d /opt/gradle gradle-6.7.zip`

`sudo export PATH=$PATH:/opt/gradle/gradle-6.7/bin`

## Installing Docker (Ubuntu)
### Set Up the Repository
`sudo apt-get update`

`sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`

### Install
`sudo apt-get update`

`sudo apt-get install docker-ce docker-ce-cli containerd.io`

