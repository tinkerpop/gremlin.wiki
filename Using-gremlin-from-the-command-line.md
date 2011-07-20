Using the Gremlin REPL
The Gremlin REPL (i.e. terminal) is handy for browsing a graph and scripting. To load the REPL, simply do:
marko$ ./gremlin.sh 

         \,,,/
         (o o)
-----oOOo-(_)-oOOo-----
gremlin> 
Its always handy to add the following to the .bash_profile.
export PATH="/Users/marko/software/gremlin/target/gremlin-1.0-standalone/bin":$PATH
alias gremlin="gremlin.sh"
~$ gremlin

         \,,,/
         (o o)
-----oOOo-(_)-oOOo-----
gremlin>
Evaluating Gremlin Scripts
Gremlin scripts can be executed from the command line. To do so, simply create a Gremlin script file. The current convention is that Gremlin script files have an extension grm. Below is an example script called example.grm.
for(i in 1..3)
  println i
Now you can evaluate the script using gremlin.sh with the parameter for -e being set to the script to execute.
marko$ ./gremlin.sh -e example.grm 
1
2
3
marko$