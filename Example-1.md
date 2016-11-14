This example is from the `Rjamovi-examples` package (or `jmvexamples`) which implements an independent samples t-test. We recommend you download from its GitHub page [here](https://github.com/jamovi/Rjamovi-examples). 

In the root of each jamovi R package is a `jamovi/` folder, containing `.a.yaml` files describing each analysis. For this example, the relevant file is `Rjamovi-examples/jamovi/Example01.a.yaml` which contains:

```
---
name:    Example01
title:   Example 01
version: "1.0.0"
jmc: "1.0.0"
description: >
  Example 1

options:
    - name: data
      type: Data

    - name: dependent
      title: Dependent variable
      type: Variable

    - name: group
      title: Grouping variable
      type: Variable

    - name: equVar
      title: Equal variances
      type: Bool
      default: true
```

The format of this file is YAML (more information about YAML can be found [here](http://yaml.org/), but it's pretty self explanatory).

The important parts here are the `name`, which will correspond to the name of the R function in the package, and the options. The options form the arguments that the R function will receive. In this case, the first argument is called `data`, and it's type of `Data` means that it will expect an R data.frame. The second and third arguments are `dependent` and `group` and are of type `Variable`. These arguments will expect a character vector of length one, which will name a column in the `data` data.frame. The fourth argument `equVar`, is of type `Bool` and will accept the values TRUE or FALSE. As we will see, these options will also correspond to UI elements in jamovi.

To build this example we will use the [jamovi-compiler](https://github.com/jamovi/jamovi-compiler) which you should already have installed.

From the terminal, navigate to the directory containing the Rjamovi-examples folder, and build it with the command:

    jmc Rjamovi-examples

This will build `jmvexamples.jmo`, which is a jamovi module that can be loaded into jamovi. Install this into jamovi (`Modules ...` -> `Sideload` ... -> select the `.jmo` file), and a new menu entry should appear listing each of the examples.

Select `Example 01` from this list, and you should be greeted by a user interface that you can interact with.

