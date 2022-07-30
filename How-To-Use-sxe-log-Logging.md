This page describes the features of the sxe-log logging package. It can be used as a reference, but describes the features in order of how often a programmer will likely use them, and so can also be used as a tutorial.
## How To Log
The simplest functions in sxe-log allow you to log a single line. For example:
```
SXEL2("Hello, world");
```
This logs the message 'Hello, world' at log level 2 (ERROR). The message can be a printf-like format followed by additional arguments. There are 7 possible log levels:
|Level #|Level Symbol|Equivalent Syslog Level|Use|
|-------|------------|-----------------------|---|
|1|FATAL|Critical|Used for abort messages to indicate a fatal error|
|2|ERROR|Error|Used to indicate an external error|
|3|WARN|Warning|Used to warn about unexpected or unusual behavior|
|4|INFO|Notice|Used to note high level behavior|
|5|DEBUG|Informational|Used to give more information|
|6|TRACE|NO EQUIVALENT|Used for entry and exit messages to allow execution to be traced|
|7|DUMP|Debug|Used to dump packets and provide extra information for debugging the code|

Levels 6 and 7 are only compiled into your code if you specify -DSXE_DEBUG=1 when building. This will be the case if you're using the mak build and run 
```
make debug
```
If you want to trace the execution of your code, you use matched pairs of entry and return log functions:
```
{
    SXEE6("(arg1=%d,arg2='%s')", arg1, arg2);
    // The body of the function
OUT:
    SXER6("return %s", retval);
    return retval;
}
```
Beginning the format string of the entry function with '(' causes sxe-log to insert the function name before the '(' in the log line. Every line logged between the entry and the return function will be indented by 2 additional columns, making the log much easier to read. Note that there can only be one return log function, so any internal return points in the function must use a goto to a label like OUT. Mismatching entry and return macros will lead to a compiler error. Entry and exit functions are only available for levels 5, 6, and 7.

To abort a program with a log message, use the SXEA1 or SXEA6 function. SXEA1 will abort if you built without -DSXE_DEBUG=1, but SXEA5 will only abort a debug build.

To dump a packet (or any structure) in hexadecimal/ASCII, use the dump function. For example:
```
SXED6("Hello, world!\nGoodbye.\n", 23);
```
This will produce log output like:
```
48 65 6C 6C 6F 2C 20 77 6F 72 64 21 0A 47 6F 6F Hello, world!.Goo
64 62 79 65 2E 0A                               dbye..
```
There are a few other logging functions. The SXEV6 verify function will assert on failure, but in a non-debug build, the function being tested will still be executed. The SXEL#A6 functions allow logging in a non-debug build on a condition, but asserting in a debug build. The SXEX#I functions allow passing an additional identifier parameter that is displayed in the identifier column of the log. 