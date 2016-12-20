Round about very 20 seconds or so ferret writes/updates a file called `last_run.html` during a build, which
you can open in your web browser. It looks like this when building ferret.

![last_run.html](images/last_run.png)

It makes checking compile errors much easier than trying to follow the
output on the console. Especially when building with multiple processors. Hit the reload
button once in a while. On the top of the page you'll find links to the compile or
link calls that failed or have warnings.

In this case when the are no errors/warnings it is not that useful. It makes much
more sense in the case when there are errors/warnings. So I am planning an option,
to switch off output from successful compiler/linker calls, and show only those calls
with errors or warnings.
