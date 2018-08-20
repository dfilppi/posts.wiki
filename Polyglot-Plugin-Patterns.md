For a long time now, I've told those that were interested that plugins for Cloudify don't necessarily have to be written in Python, and then waved my hands about how non-Python plugins could be created. Recently, I was asked from a Go shop whether plugins could be written in Go, and I did my usual 
 assurances and hand waving.  However, this time, I actually went and wrote a Go plugin.  That was so satisfying that I followed it up with a Java plugin.  This post explores those example plugins.  This post is meant mostly for a plugin developer audience.  If you aren't a developer, just retain that you don't have to write plugins in Python.

## Cloudify Plugins Overview

Plugins in Cloudify are the means of adding functionality to blueprints by packaging Cloudify DSL type definitions and associated code.  These plugins are ultimately called by Cloudify as Python modules.  To be clear, a Cloudify plugin is a package consisting of a Python package and a definitions file ( plugin.yaml ) that links the code symbolically to types you might use in a blueprint.

Plugins define operations (among other things), which are just Python functions that get tied to life cycle methods in blueprints.  What those functions do is up to the plugin author.  One of the things an author might do in a plugin is call another language.  Actually plugins do that all the time via REST APIs.  All that is needed for a Go plugin to function is package it correctly in a Python package, associate relevant Go code, and throw in a little glue code.

image: Cloudify -> Plugin defined operation -> Go operations

## The Script Plugin

Consider the Cloudify script plugin. It allows you to run arbitrary shell scripts (or any executable) as type operations.  It does this by 'shelling out' in Python to the requested intepreter and running the script code.  One interesting feature of the script plugin is the context proxy.  This is a way of providing access inside scripts to orchestration context information like the current nodes runtime properties.  This is absolutely a feature needed in a Go (or other language) plugin.  I make use of the context proxy in my plugin examples.

## The Go Plugin 'Template'

### Overview

Relative to the "big three" ( Javascript, Java, and Python), Go is a niche language.  Unlike those other languages, it doesn't use an interpreter (or GIT compiler ) to produce runnable code.  It is 'C', the sequel, and like 'C' requires compilation and linking steps to produce actual runnable platform specific executables.  This is significant when considering a Go plugin, as plugins are ideally portable packages.  

The example Go [plugin](https://github.com/dfilppi/goplugin) is meant to serve as a starting point for developing Go plugins.  It has certain conventions and assumptions built in that hopefully aren't too limiting.  As a Go programmer, you can largely ignore the Python in the project, as it only exists to launch your Go code.  You may even be able to ignore the project structure somewhat, but you can't change its' organization, or the Python packaging mechanism upon which everything relies will be broken.

### Organization

Python packaging is picky about the `setup.py` file which drives the packaging.  As a Golang plugin author, you need to ignore pretty much everything except the metadata attributes, which are self explanatory:
```python
    name='golang-test-plugin',
    version='0.0.1',
    author='dfilppi',
    author_email='dfilppi@gmail.com',
    description='example golang plugin for cloudify',
    license='LICENSE'
...
```
The other entries in the file are related to the packaging of the plugin Go code.  The actual meat of your plugin lives under `golang_adapter/src/plugin` by convention.

### Plugin Authoring Nano-Framework for Go

You may have noticed the `go.py` file under in the `golang_adapter` directory.  This is a little Python shim that wraps the Go code that constitutes the plugin. You normally don't want to touch this.  Let's return to the `golang_adapter/src/plugin` directory.  Here you find 3 files:
* `operations.go` - The actual Go functions that will implement your plugin
* `plugin.go` - The main entry point and operation caller.
* `util.go` - Not meant to be modified.  Currently just provides the deployment proxy client to Go.

The basic operation of runtime of a Go plugin is simple:
* `go.py` is called by Cloudify based on the configuration in `plugin.yaml`.  More on that later.
* `go.py` is passed a function name
* * On the first call to the plugin, the Go code is built
* * The context proxy process is started.  More on that later.
* * The function name is passed to the Go executable as a parameters, along with function parm.
* `plugin.go` maps the function name and arguments to a function in the `operations.go` file.

The `plugin.yaml` file in the plugin root directory is a file that only has meaning to Cloudify.  It is included in Cloudify blueprints, and typically provides types, relationships, and workflow declarations for use with the plugin code.  An aspect of these definitions is the mapping from symbolic YAML names to plugin code.  When you create your own plugin, you will provide you own `plugin.yaml` containing whatever types you want to provide; the contents provided are just for the example.  Look at the example type defined in `plugin.yaml`:
```yaml
  golang.Test:
    derived_from: cloudify.nodes.Root
    properties:
      prop1:
        type: string
      prop2:
        type: integer
    interfaces:
      cloudify.interfaces.lifecycle:
        create:
          implementation: goplugin.golang_adapter.go.callgo
          inputs:
            func:
              description: the go function to call
              type: string
            args:
              description: arg dict to pass
              default: {}
```
