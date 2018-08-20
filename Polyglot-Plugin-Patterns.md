## Polyglot Cloudify Plugins

For a long time now, I've told those that were interested that plugins for Cloudify don't necessarily have to be written in Python, and then waved my hands about how non-Python plugins could be created. Recently, I was asked from a Go shop whether plugins could be written in Go, and I did my usual 
 assurances and hand waving.  However, this time, I actually went and wrote a Go plugin.  That was so satisfying that I followed it up with a Java plugin.  This post explores those example plugins.

## Cloudify Plugins Overview

Plugins in Cloudify are the means of adding functionality to blueprints by packaging Cloudify DSL type definitions and associated code.  These plugins are ultimately called by Cloudify as Python modules.  To be clear, a Cloudify plugin is a package consisting of a Python package and a definitions file ( plugin.yaml ) that links the code symbolically to types you might use in a blueprint.

Plugins define operations (among other things), which are just Python functions that get tied to life cycle methods in blueprints.  What those functions do is up to the plugin author.  One of the things an author might do in a plugin is call another language.  Actually plugins do that all the time via REST APIs.  All that is needed for a Go plugin to function is package it correctly in a Python package, associate relevant Go code, and throw in a little glue code.

image: Cloudify -> Plugin defined operation -> Go operations

## The Script Plugin

Consider the Cloudify script plugin. It allows you to run arbitrary shell scripts (or any executable) as type operations.  It does this by 'shelling out' in Python to the requested intepreter and running the script code.  One interesting feature of the script plugin is the context proxy.  This is a way of providing access inside scripts to orchestration context information like the current nodes runtime properties.  This is absolutely a feature needed in a Go (or other language) plugin.  I make use of the context proxy in my plugin examples.

## The Go Plugin 'Template'

Relative to the "big three" ( Javascript, Java, and Python), Go is a niche language.  Unlike those other languages, it doesn't use an interpreter (or GIT compiler ) to produce runnable code.  It is 'C', the sequel, and like 'C' requires compilation and linking steps to produce actual runnable platform specific executables.  This is significant when considering a Go plugin, as plugins are ideally portable packages.  

The example Go [plugin](https://github.com/dfilppi/goplugin) is meant to serve as a starting point for developing Go plugins.  It has certain conventions and assumptions built in that hopefully aren't too limiting.  

