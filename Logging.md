Please do not commit `println`-statements to the master branch. For debugging and warning messages that you want to keep, instead use the logging mechanisms as described below. In order to log you must mix a class with the trait [`Logger`](https://logic.at/gapt/api/#at.logic.gapt.utils.logging.Logger).

If you want to customize logging, copy the `logback.xml` file to `core/src/main/resources/logback-test.xml`, this file overrides the default configuration and the is also ignored by git so you cannot commit it accidentally.  (If you want to customize logging with the `gapt.sh` script, put a logback.xml file in the same directory from which you run `gapt.sh`.)  The configuration format is described in the [logback user manual](http://logback.qos.ch/manual/configuration.html).

The following example `logback.xml` file (a) logs all output (i.e. `trace` level and above, from all loggers) to the standard output, and (b) logs all output from the `at.logic.gapt.provers.escargot.impl.EscargotState` object file `escargot.txt`.
```
<configuration>
  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <pattern>%-5level %logger{0} - %msg%n</pattern>
    </encoder>
  </appender>

  <appender name="escargot-output" class="ch.qos.logback.core.FileAppender">
    <file>escargot.txt</file>
    <encoder>
      <pattern>%msg%n</pattern>
    </encoder>
  </appender>

  <logger name="at.logic.gapt.provers.escargot.impl.EscargotState">
    <appender-ref ref="escargot-output"/>
  </logger>

  <root level="trace">
    <appender-ref ref="STDOUT" />
  </root>
</configuration>
```