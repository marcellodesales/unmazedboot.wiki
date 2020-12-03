Welcome to the unmazedboot wiki!

# Linker - JDeps 

* Automate the process to find the modules dependent by an app

> https://livebook.manning.com/book/the-java-module-system/d-analyzing-a-project-s-dependencies-with-jdeps/v-10/15

```console
$ jdeps --list-deps --ignore-missing-deps --recursive --compile-time  \
        --add-modules=ALL-MODULE-PATH -recursive --class-path 'BOOT-INF/lib/*' \
        --ignore-missing-deps build/libs/parking-plus-service-1.0.0-SNAPSHOT.jar
   java.base
   java.logging

$ jdeps --list-deps --ignore-missing-deps --recursive --compile-time \
        --add-modules=ALL-MODULE-PATH -recursive --class-path 'BOOT-INF/lib/*' 
        --ignore-missing-deps build/libs/dependencies/spring-boot-2.3.5.RELEASE.jar
   java.base
   java.desktop
   java.logging
   java.management
   java.naming
   java.sql
   java.xml

$ $ jdeps --list-deps --ignore-missing-deps --recursive --compile-time \
          --add-modules=ALL-MODULE-PATH -recursive --class-path 'BOOT-INF/lib/*' 
          --ignore-missing-deps build/libs/dependencies/spring-boot-2.3.5.RELEASE.jar \
          | awk '{print $1}' | paste -s -d, -
java.base,java.desktop,java.logging,java.management,java.naming,java.sql,java.xml
```

# Current Problems

* TODO: Find a solution for https://stackoverflow.com/questions/64066952/jdeps-module-not-found-exception-when-listing-dependancies

```console
$ jdeps --list-deps --ignore-missing-deps --recursive --compile-time  \
        --add-modules=ALL-MODULE-PATH -recursive --class-path 'build/libs/dependencies/*' \
        --ignore-missing-deps build/libs/dependencies/tomcat-embed-websocket-9.0.39.jar
Exception in thread "main" java.lang.module.FindException: Module org.apache.tomcat.embed.core not found, required by org.apache.tomcat.embed.websocket
	at java.base/java.lang.module.Resolver.findFail(Resolver.java:894)
	at java.base/java.lang.module.Resolver.resolve(Resolver.java:191)
	at java.base/java.lang.module.Resolver.resolve(Resolver.java:140)
	at java.base/java.lang.module.Configuration.resolve(Configuration.java:422)
	at java.base/java.lang.module.Configuration.resolve(Configuration.java:256)
	at jdk.jdeps/com.sun.tools.jdeps.JdepsConfiguration$Builder.build(JdepsConfiguration.java:564)
	at jdk.jdeps/com.sun.tools.jdeps.JdepsTask.buildConfig(JdepsTask.java:603)
	at jdk.jdeps/com.sun.tools.jdeps.JdepsTask.run(JdepsTask.java:557)
	at jdk.jdeps/com.sun.tools.jdeps.JdepsTask.run(JdepsTask.java:533)
	at jdk.jdeps/com.sun.tools.jdeps.Main.main(Main.java:49)
```