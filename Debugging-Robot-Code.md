# 1.3 Debugging robot code 
Debugging is Finding and Fixing unwanted bugs in code. 

Debugging is a natural part of the programming process, but knowing the best way to do it can be a challenge. Mainly because
there isn’t a ‘right way’ to do it.

## Print statements
Print statements allow for quick and dirty debugging. They can be used to determine where in the code execution stops
by placing many of them in succession in code. They can be as simple as printing out the letter ‘A’, then ‘B’ a few
lines later, etc. or you can put in useful statements. This type of debugging is meant to be short-lived, and should be
removed once the problem has been fixed.

## Loggers
Loggers can be used for debugging, but are more long term. Loggers are usually built into the language you’re using
because they require a bit more code than just print statements. Loggers generally include timestamps, as well as
possible stack traces, and can write to files more easily.

## Filters

Filters are also an integral part of logging. They allow you to..well. . . filter what gets logged. This can be used to only
allow logs of certain degrees of severity
Java
C++

## Logger Levels 

Logging levels probably aren't the most exciting thing in this world. But then again, neither is banking. And yet both things are fundamental to the people who use them as a tool. 

ell, put as simply as possible, they're simply a means of categorizing the entries in your log file. But they categorize in a very specific way-by urgency. At a glance, the logging level lets you separate the following kinds of information:

   1.  Hey, someone might find this interesting: we just got our fourth user named Bill.
   2. OH NO SOMEONE GET A FIRE EXTINGUISHER SERIOUSLY RIGHT NOW.

For the most part, this distinction helps in two ways. First, you can filter your log files this way during search. And second, you can control the amount of information that you log.

## Logger Level list 

1. SEVERE
2. WARNING
3. INFO
4. CONFIG
5. FINE
6. FINER
7. FINEST

By filtering out certain level codes, you can have logs that only show the most important info, and therefore you can
sift through them faster, giving you more time to fix any bugs in the code.
