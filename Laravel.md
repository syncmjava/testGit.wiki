* composer config -g repo.packagist composer https://packagist.phpcomposer.com
* composer create-project --prefer-dist laravel/laravel laravel-demo
* https://blog.csdn.net/Coder_Chang/article/details/78209160
* php artisan serve --port=9001
* oracle接続設定 
  1. http://hikeshiya.hatenablog.com/entry/2018/03/22/131342
  2. https://github.com/yajra/laravel-oci8
* composer require yajra/laravel-oci8:"5.7.*"
* php artisan vendor:publish --tag=oracle
* artisan migrate
  1. php artisan migrate:refresh
  2. https://blog.sbot.io/articles/12



***

* docker run -d -p 1521:1521 --name oracle_12c registry.aliyuncs.com/helowin/oracle_11g
* docker run -d -p 8080:8080 -p 1521:1521 -v /my/oracle/data:/u01/app/oracle --name oracle_12c sath89/oracle-12c
* docker run -d -p 8080:8080 -p 1521:1521 -v /my/oracle/data:/u01/app/oracle -e DBCA_TOTAL_MEMORY=1024 sath89/oracle-12c


***
* json-api
  1. https://medium.com/@dinotedesco/using-laravel-5-5-resources-to-create-your-own-json-api-formatted-api-2c6af5e4d0e8

***
* running-stored-procedures
1. https://laracasts.com/discuss/channels/general-discussion/running-stored-procedures
2. https://yajrabox.com/docs/laravel-oci8/master/stored-procedure

***

*js datatables
1. https://datatables.net/reference/event/error