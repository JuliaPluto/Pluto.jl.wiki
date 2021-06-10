# Pluto's built-in package management

Pluto has a _built-in_ package manager, which means:
1. 🎈 Packages are **automatically installed** when you use `import` or `using`.
2. 🎈 Your package environment is **stored inside the notebook file**. When someone else opens your notebook with Pluto, the exact same package environment will be used, and packages will work on their computer.

> These two features are designed to make it easy to write and share **reproducible notebooks**.

## Basic usage

### Installing and using packages

Pluto will automatically install or remove packages while you work on your notebook. When you import a new package, Pluto will install it:

<img width="461" alt="Schermafbeelding 2021-06-10 om 20 26 10" src="https://user-images.githubusercontent.com/6933510/121577729-1d10a780-ca2a-11eb-884d-34a9e132572b.png">

You can use `import` and `using`, or variants such as
```julia
# import two packages at once
using Plots, PlutoUI
# import a specific function
using Flux.Optimise: update!
```

> 🙋 Most packages will write _installation instructions_ in their documentation: like "Run `julia> ] install Example` to install `Example`". If you are using Pluto, you can skip these instructions, and import the package directly, using `import Example` or `using Example`.

To remove a package, 



# 