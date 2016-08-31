In order to compile gapt from source, you will need the following software: git, sbt and Java JDK (&gt;= 8). If you do not have these on your system yet, see [[External software]] for how to install them.

```
git clone https://github.com/gapt/gapt.git
cd gapt
sbt console
```

This will take a while the first time. Once it is finished, you are in the GAPT shell.  Take a look in the user's manual inside the `doc` directory, it contains example code that you can try out.

=== MacOS X Specifics ===

The built-in terminal application of MacOS X needs the following environment variable set

```
export JAVA_TOOL_OPTIONS='-Dfile.encoding=UTF-8'
```
in order to compile gapt.
