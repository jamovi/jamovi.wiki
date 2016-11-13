In order to begin writing modules for *jamovi*, it is necessary to install the *jamovi-compiler* or *jmc*. *jmc* requires the nodejs to be installed, which is available [here](https://nodejs.org/en/). Any recent version of node will work. Once node is installed, the `npm` tool should be available from the command line (this should be added to the path automatically) and *jmc* can be installed with:

    npm install -g git+https://git@github.com/jamovi/jamovi-compiler.git

Although on Linux or macOS, you will probably want to prefix this with `sudo`:

    sudo npm install -g git+https://git@github.com/jamovi/jamovi-compiler.git

Once *jmc* is installed, you should be able to invoke it with:

    jmc

## jamovi modules

jamovi modules begin as source R packages, but contain an additional `jamovi/` directory. This directory is ignored by the R package install process, and so the R package can be installed and used within R in the usual way. However, with the `jamovi/` directory, the R package can also be compiled into a jamovi module.