The SRTX Configurability and Adaptability Language Extensions (SCALE) provide an interface to the [Lua][1] scripting language.

Which [[tasks|Tasks]] are run and their parameters (rate, priority, etc…) can be specified through a SCALE/Lua script. Because the configuration file is a script, it can contain variables, functions, and calculations. The configuration script specifies which tasks are started and stopped and in what order. It is trivial to control which tasks run by simply editing the configuration file.

The [Lua][1] debug function allows a command line shell interface.

[[Tasks]] can provide additional functions that are callable from a scale script or debug shell. You can watch a 3-axis robotic arm being controlled from the shell in [this video](https://www.youtube.com/watch?v=6yJ5ZyaC1Bs)

SCALE scripts can also be run from within a SRTX task.

[1]: http://lua.org
