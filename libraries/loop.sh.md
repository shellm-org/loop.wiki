## Name
**loop.sh** - Control the loops within your scripts (pause/stop them).

- [Description](#description)

## Description
The loop.sh library provides functions to control loops within shells scripts.
When used, it allows to control the execution of already running loops from whatever
location or terminal. It is therefore possible to pause a script from another terminal
without hitting Control-Z in the shell process running the script.

Here is an example of usage in a script:

    #!/bin/bash
    source $(shellm-core-path)
    shellm-source shellm/loop

    loop init &#34;script.loop&#34;

    i=0
    while true; do

      loop control &#34;script.loop&#34;

      echo &#34;$i&#34;
      (( i++ ))
      sleep 1
    done

And the commands used in another shell to control the execution of &#34;my-loop&#34;:

    $ loop pause &#34;script.loop&#34;
    $ loop resume &#34;script.loop&#34;
    $ loop stop &#34;script.loop&#34;

This execution control mechanism can even allow to control several loops and inner loops
(nested loops) at the same time, or make different scripts dependents on each other.
