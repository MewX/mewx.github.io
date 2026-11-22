---
ref: 2015-03-26-hadoop-java-api-run-with-command-line
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Compiling and Running Hadoop Java API Programs from the Command Line"
subtitle: "Who needs a bloated Eclipse or IDEA anyway!"
---

We have a Hadoop course this semester, so I've been working on lab assignments for it lately.

My new machine has dual drives, and since Linux is installed on the mechanical HDD, I haven't really been using it much. I've been sticking to Windows 8.1—honestly, the design of Win 8.1 is awesome!

So naturally, I didn't have Eclipse installed for the lab sessions—just the official Hadoop-2.6.0 package with its bundled JAR libraries. Still, compiling without an IDE is definitely a hassle.

After poking around a bit, I found that all of Hadoop's libraries live under `share/hadoop`.

I wrote a quick test program, and after searching the exceptions online, I finally got the compile and run commands working.

----

**Test Program**

    import java.io.InputStream;
    import java.net.MalformedURLException;
    import java.net.URL;
    import java.net.URLConnection;
    import org.apache.hadoop.fs.FsUrlStreamHandlerFactory;
    import org.apache.hadoop.io.IOUtils;

    public class TestRead {
      public static final String HDFS_PATH = "hdfs://localhost:9000/20150324/test20150324.txt";

      public static void main( String[] args ) throws Exception {
        URL.setURLStreamHandlerFactory( new FsUrlStreamHandlerFactory( ) );
        URL url = new URL( HDFS_PATH );

        final InputStream in = url.openStream();

        IOUtils.copyBytes( in, System.out, 1024, true );

      }
    }

----

**Compile & Run Arguments**

    javac -cp /home/mewx/Programs/hadoop-2.6.0/share/hadoop/common/hadoop-common-2.6.0.jar $1.java
    java  -cp /home/mewx/Programs/hadoop-2.6.0/share/hadoop/common/*:/home/mewx/Programs/hadoop-2.6.0/share/hadoop/common/lib/*:/home/mewx/Programs/hadoop-2.6.0/share/hadoop/hdfs/hadoop-hdfs-2.6.0.jar:. -Djava.protocol.handler.pkgs=org.apache.hadoop.util.protocols $1

----

**A Few Notes**

- `-cp` specifies the classpath, followed by the classpath entries. When running the program, you need to append `:.` to include the current directory alongside the default JRE runtime libraries. The colon is the Linux path separator, the same one you see all the time in `.bashrc`.
- `-Djava.protocol.handler.pkgs=org.apache.hadoop.util.protocols` registers the HDFS protocol handler; otherwise, `URL` won't recognize `hdfs://`.
- The commands above are wrapped in a bash script—just run the script with the class name as an argument to compile and execute it in one go.
- If you're writing a complex program, I'd still recommend using an IDE like Eclipse—auto-imports alone make life way easier!
