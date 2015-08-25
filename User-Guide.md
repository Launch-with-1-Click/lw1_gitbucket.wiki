## Amiage GitBucket User Guide

Official User Guide is here [https://github.com/takezoe/gitbucket/wiki](https://github.com/takezoe/gitbucket/wiki).

### How to Login?

https://${public_hostname}

- Default Login: root / ${YOUR_INSTANCE_ID}

### How to manage service?

The gitbucket process under init.d.

```
service gitbucket {start|stop|restart}
```

### How to Upgrade?

1. stop service `service gitbucket stop`.
2. Backup old version. `mv /opt/gitbucket/jetty/webapps/ROOT /tmp/ROOT.gitbucket2.x`. (Don't leave backup under webapps!!)
3. Create new ROOT `install -o jetty -g jetty -d /opt/gitbucket/jetty/webapps/ROOT`
4. get new version warfile from [https://github.com/takezoe/gitbucket/releases](https://github.com/takezoe/gitbucket/releases).
5. move `gitbucket.war` to `/opt/gitbucket/jetty/webapps/ROOT/`
6. extract warfile `sudo -u jetty jar xvf gitbucket.war` (file owner should be jetty).
7. remove warfile `rm gitbucket.war`.
8. start service `service gitbucket start`.

### update jdk from 1.7 to 1.8

use alternatives.

```
sudo yum install java-1.8.0-openjdk-devel
sudo alternatives --config java

---- # type 2
There are 2 programs which provide 'java'.

  Selection    Command
-----------------------------------------------
 + 1           /usr/lib/jvm/jre-1.7.0-openjdk.x86_64/bin/java
*  2           /usr/lib/jvm/jre-1.8.0-openjdk.x86_64/bin/java
```
