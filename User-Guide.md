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

※Pending

1. stop service `service gitbucket stop`.
2. get new version warfile from [https://github.com/takezoe/gitbucket/releases](https://github.com/takezoe/gitbucket/releases).
3. move `gitbucket.war` to `/opt/gitbucket/jetty/webapps/ROOT/`
4. extract warfile `sudo -u jetty jar xvf gitbucket.war` (file owner should be jetty).
5. remove warfile `rm gitbucket.war`.
6. start service `service gitbucket start`.