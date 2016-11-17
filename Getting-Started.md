This guide is designed to get you started developing modules for jamovi. Following it is a sequence of examples which guide you through the basics of implementing analyses for jamovi.

jamovi modules are built from source R packages that have extra jamovi-specific files included in them. In order to build an R package into a jamovi module, the package needs to have:

 - `jmvcore` listed as an import in `DESCRIPTION`
 - a `jamovi/` folder in the packages root (i.e. alongside the `DESCRIPTION` file)
 - a `.a.yaml` file inside `jamovi/` for each analysis to be made available in jamovi
 - a `.b.R` file for each analysis to made available in jamovi

Such an R package, can be built into a jamovi module using the *jamovi-compiler*, available from [here](https://github.com/jamovi/jamovi-compiler#readme). Once installed, the jamovi-compiler can be invoked at the terminal with:

    jmc  path/to/package  output/path

This will produce a *packagename*.jmo file in the current working directory. This `.jmo` file is a jamovi module, and can be distributed and sideloaded into jamovi.

To learn more about developing an R package as a jamovi module, we recommend working through the following examples.

[Next >> Example 0](Example 0)