1. Get the source for the release you want from https://github.com/xtreemfs/xtreemfs

2. Download the Java JDK from http://www.oracle.com/technetwork/java/javase/downloads/index.html

3. Download Ant from http://ant.apache.org/bindownload.cgi

4. Compile the source
    ```
    <path to ant binary> -D"file.encoding=UTF-8" -f java/foundation/build-1.6.5.xml jar
    <path to ant binary> -D"file.encoding=UTF-8" -f java/flease/build-1.6.5.xml jar
    <path to ant binary> -D"file.encoding=UTF-8" -f java/pbrpcgen/build.xml jar
    <path to ant binary> -D"file.encoding=UTF-8" -f java/servers/build-1.6.5.xml jar
    ```

5. Within etc/xos/xtreemfs/ edit the dirconfig.properties, mrcconfig.properties and osdconfig.properties to suit your needs. Read the [XtreemFS Userguide](http://www.xtreemfs.org/userguide.php) for configuration options. (Attention: Use either `\\` or `/` as a path separator e.g. `c:\\data\\dir`)

6. Run the servers with the following commands from the xtreemfs source directory
    ```
    java -cp java/servers/dist/XtreemFS.jar;java/lib/*;java/foundation/dist/Foundation.jar;java/flease/dist/Flease.jar;java/pbrpcgen/dist/pbrpcgen.jar org.xtreemfs.dir.DIR etc/xos/xtreemfs/dirconfig.properties

    java -cp java/servers/dist/XtreemFS.jar;java/lib/*;java/foundation/dist/Foundation.jar;java/flease/dist/Flease.jar;java/pbrpcgen/dist/pbrpcgen.jar org.xtreemfs.osd.OSD etc/xos/xtreemfs/osdconfig.properties

    java -cp java/servers/dist/XtreemFS.jar;java/lib/*;java/foundation/dist/Foundation.jar;java/flease/dist/Flease.jar;java/pbrpcgen/dist/pbrpcgen.jar org.xtreemfs.mrc.MRC etc/xos/xtreemfs/mrcconfig.properties 
    ```
    