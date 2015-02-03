= Logging =

Do not commit println-statements to the master branch. For debugging and warning messages that you want to keep, instead use the logging mechanisms as described below. In order to log you must mix a class with the trait at.logic.utils.logging.Logger. The logging options (in descending order of logging level) are as follows:
<pre>
def error(msg: => String)
def error(msg: => String, e:Throwable)
def warn(msg: => String)
def warn(msg: => String, e:Throwable)
def info(msg: => String)
def debug(msg: => String)
def trace(msg: => String)
</pre>
We use slfj in order not to commit to any specific logging mechanism. The current default is to use log4j.

To enable logging output using log4j, a log4j.xml configuration file must be added into the classpath. For example, to use logging with the cli.sh script, put a log4j.xml file in the same directory from which you run cli.sh. To use logging when running tests (i.e. using "sbt test"), the log4j.xml file must be put in gapt/src/test/resources.

The following example log4j.xml file (a) logs all output (i.e. "trace" level and above, from all loggers) to the standard output ("console" appender), and (b) logs all output from the "at.logic.transformations.skolemization.skolemize" object (note the "$" at the end of the name!) to the file "/tmp/log-skolemize.txt" (i.e. using the "skolemFile" appender).

<pre>
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE log4j:configuration SYSTEM "log4j.dtd">

<log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">
  <appender name="console" class="org.apache.log4j.ConsoleAppender">
    <param name="Target" value="System.out"/>
    <layout class="org.apache.log4j.PatternLayout">
      <param name="ConversionPattern" value="%-5p %c{1} - %m%n"/>
    </layout>
  </appender>

  <appender name="skolemFile" class="org.apache.log4j.FileAppender">
    <param name="File" value="/tmp/log-skolemize.txt"/>

    <layout class="org.apache.log4j.PatternLayout">
      <param name="ConversionPattern" value="%-5p %c{1} - %m%n"/>
    </layout>
  </appender>

  <root>
    <priority value ="trace" />
    <appender-ref ref="console" />
  </root>
  
  <logger name="at.logic.transformations.skolemization.skolemize$">
    <level value="trace" />
    <appender-ref ref="skolemFile"/>
  </logger>

</log4j:configuration>
</pre>
You can find documentation on this xml format in the [http://wiki.apache.org/logging-log4j/Log4jXmlFormat Log4j XML Configuration Primer].

Please do not add your personal log4j.xml file to the repository, since this file should be changed according to a developer's or user's current needs.
