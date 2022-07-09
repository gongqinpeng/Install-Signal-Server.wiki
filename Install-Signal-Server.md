# Install Signal-Server 

## last update 2022-7-9 and Continuous update

The paper is a quickstart for anyone aims to setup Signal-Server

### Environment

VMware  Ubuntu 20.04  jdk17  maven3.8.6

## Installation Steps

The main code could be found here: 

https://github.com/signalapp/Signal-Server

Inter the folder:

`cd Signal-Server`

## Prerequisites:
To be sure to have the latest version of the programmes:

`sudo apt-get update`
`sudo apt-get upgrade`

## Install jdk 17 and Install maven:
this is important! The pom.xml have the `<release>17<release>`

download 'jdk-17.0.3.1_linux-x64_bin.tar.gz'

`sudo mkdir /usr/lib/jvm`

`sudo tar zxvf ./jdk-17.0.3.1_linux-x64_bin.tar.gz  -C /usr/lib/jvm`

### Setting environment variables：

example:

`sudo vim /etc/profile`

then add:

`export JAVA_HOME=/usr/lib/jvm/jdk-17.0.3.1`

`export PATH=${JAVA_HOME}/bin:${PATH}`

`export M2_HOME=/opt/maven/apache-maven-3.8.6`

`export CLASSPATH=$CLASSPATH:$M2_HOME/lib`

`export PATH=$PATH:$M2_HOME/bin`

then test java and maven:

`java --version`
`mvn -v`

you can also change the mirror in maven settings.xml such as: 

`<mirror>`

    `<id>alimaven</id>`

    `<name>aliyun maven</name>`

    `<url>http://maven.aliyun.com/nexus/content/groups/public/</url>`

    `<mirrorOf>central</mirrorOf>`

`</mirror>`


## Install redis:

`sudo apt-get install -y redis-server`

`sudo systemctl start redis-server`

## Install postgresql:

`sudo apt-get install postgresql postgresql-contrib -y`

create user and database :

`sudo -i -u postgres`

`psql`

`createdb accoutdb`

`createdb messagedb`

Remotely access to the postgresql database To open the port 5432 edit your /etc/postgresql/14/main/postgresql.conf and change

`listen_addresses='localhost' to listen_addresser='*'`

and then 
 
`/etc/postgresql/9.*/main/pg_hba.conf`

and add  
 
 `host all all * md5`

Last restart postgresql

`sudo invoke-rc.d postgresql restart`

## Install coturn:

Install and generate certificates

`sudo apt-get install -y coturn`

`sudo openssl req -x509 -newkey rsa:4096 \ -keyout /etc/turn_server_pkey.pem \ -out /etc/turn_server_cert.pem -days 99999 -nodes`

then `sudo vim /etc/turnserver.conf`

`listening-ip=`

`external-ip=`

`use-auth-secret`

`static-auth-secret=`

`user=user1:password1`

`realm=`

`cert=/etc/turn_server_cert.pem`

`pkey=/etc/turn_server_pkey.pem`

`cli-password=`

then start the coturn:

`sudo turnserver -a -o -v -n -u test:test -r 'your realm'`

But the error is "Empty cli-password, and so telnet is disabled! Please set a non empty cli-password!"

Now I'm do this

## Build the main server server jar:

`mvn -X clean install -DskipTests`

you can see five modules success

you will get such as 'service/target/TextSecureServer-2.55.jar'

# I will update the paper soon, thanks! And if you can provide me with help and advice, I'm very grateful!