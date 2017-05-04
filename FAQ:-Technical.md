This page includes frequently asked questions about the technical aspects of Snapp.

[Does Snapp support HTTPS?](https://github.com/Rydion/Snapp/wiki/FAQ:-Technical#does-snapp-support-https)

## Does Snapp support HTTPS?

Currently not. If you want to use HTTPS to connect to your self-hosted version of Snapp you will need some proxy server, like [Apache](https://httpd.apache.org/), to take care of handling HTTPS connections. If you are going to use a proxy server it is also recommended that you use it to manage compression and deactivate Snapp's (by setting **compressStaticFiles** to false in **snapp_conf.json** before starting Snapp).