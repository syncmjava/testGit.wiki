<pre>
<code> <mirror>
      <!--This sends everything else to /public -->
      <id>nexus</id>
      <mirrorOf>*</mirrorOf> 
      <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
    </mirror>
</code>
</pre>

* 
***
```
mvn --settings .settings.xml package -pl spring-cloud-zookeeper-sample
```