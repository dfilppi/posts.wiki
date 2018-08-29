<img align="right" width="180" height="180" src="https://github.com/dfilppi/posts/blob/master/images/goplugin/plug.png">

In a previous [post](https://cloudify.co/2018/08/23/polyglot-plugin-patterns-creating-go-an-java-plugins-for-cloudify-pt1), I discussed a general approach to writing Cloudify plugins in languages other than Python.  I got as far as discussing the implementation of an example Go plugin, but stopped short of describing a Java plugin, which is the topic of this post.  I encourage you to read the previous [post](https://cloudify.co/2018/08/23/polyglot-plugin-patterns-creating-go-an-java-plugins-for-cloudify-pt1) for context, as this post assumes you have that background.

### A Quick Recap

A cloudify plugin is a Python package containing Cloudify DSL definitions (typically types, relationships, and/or workflows) that permits easy re-use across blueprints.  Since a plugin is a Python package, there needs to be a "bridge" of sorts between Python and the target language (Java in this case).  This "bridge" takes two forms in my examples; the "operation" bridge - a small "shim" of Python code that executes a process, and the "context" bridge - a small HTTP server that permits the foreign language code to access the Cloudify [context](https://docs.cloudify.co/4.4.0/developer/writing_plugins/plugins-common/) which is crucial for logging and setting and getting runtime properties.

In the case of Go code, which must be built for each target architecture, the source code itself was bundled in the plugin [project](https://github.com/dfilppi/goplugin/tree/post1).  When first accessed, an executable is built which is then executed by the plugin Python "shim".

### The Java Plugin Approach

With all approaches, a non-Python plugin needs an executable to run.  In the case of Java, this is an executable jar.  Unlike Go, Java doesn't need to be built per-architecture, so it can be built in advance and the resulting jar packaged with the [plugin](https://github.com/dfilppi/javaplugin/tree/post2).  By convention, this plugin is named `plugin.jar`.  