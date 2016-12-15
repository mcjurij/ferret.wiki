Round about very 20 seconds or so ferret writes/updates a file called `last_run.html` during a build, which
you can open in your web browser. It looks like this when building ferret.

![last_run.html](images/last_run.png)

It makes checking compile errors much easier than trying to follow the
output on the console. Especially when building with multiple processors. Hit the reload
button once in a while. On the top of the page you'll find links to the compile or
link calls that failed or have warnings.
