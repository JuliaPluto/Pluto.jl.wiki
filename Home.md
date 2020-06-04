# _Frequently Asked Questions_
Welcome to the Pluto.jl FAQ!

<br >

## 💡 Choosing Pluto.jl
How is Pluto.jl different from Jupyter?
> Pluto.jl was built from the ground up to be a fresh new notebook system, written in Julia. The main differences are that Pluto noteboks are **reactive**, and that your notebooks are stored as **executable `.jl` files**. 

<br >

What's the deal with **reactivity**?
> You use cells to define variables and functions to be used later. In a **reactive** notebook, changing a variable or function will _automagically_ re-evaluate all other cells that use it. _Just like a speadsheet editor!_ See [this gif](https://github.com/fonsp/Pluto.jl/raw/master/demo/plutodemo.gif) for a demo.
> 
> Programming is hard sometimes. Even more so when you need to keep track not only of your code, but also of your session's hidden state. Pluto gives you confidence that the code you see exactly matches the variables you're working with, eliminating bugs before you even knew you had them.

<br >

Will all cells be re-evaluated when I change something?
> No. Pluto.jl figures out the _dependency graph_ between cells, and knows exactly which cells to re-evaluate, in which order. A cell never executes twice.

<br >

Will my code be **slower**?
> Nope - Pluto.jl analyses your code, and then executes the code **without modifications**. Variables and functions are not wrapped in special objects. After analysis, your code will run on its own.

<br >

Can I use **`Plots`**!
> Yes you can! All plotting back-ends should work right away. 

<br >

Can I use **`[my favourite package]`**?
> Yes you can! (Probably!) Your code is evaluated as-is, so if it works in the REPL or in Jupyter, it will work in Pluto.jl. The only exceptions are packages that are made specifically for the REPL or Jupyter.
> 
> Calls to external functions are not tracked by the reactivity fairies.

<br >

## 💻 UI
How do I **save** my notebook?
> Your notebook is auto-saved every time that you run a cell. Keep in mind that changes to a cell's code _are not saved until you run that cell_.

<br >

Can I open **multiple notebooks** at the same time?
> Yes! Click on the Pluto.jl logo to go back to the welcome screen. You can use your browser tabs to see multiple notebooks simultaneously.

<br >

What are the **keyboard shortcuts**?
> `Ctrl+Enter` - run cell
> 
> `Shift+Enter` - run cell and add cell below
> 
> `Ctrl+Shift+Delete` - delete cell
>
> `Tab` - show autocomplete
> 
> `Ctrl+Shift+?` - show keyboard shortcuts

<br >

What are the **export formats**?

> Pluto currently supports:
> - **PDF** - You can use your browser's **print** function to generate a PDF (`Ctrl+P`). Pluto will hide all UI elements in print mode.
> - **Julia** - Your notebook file _is_ a Julia script. The funky looking comments inside the file are used by Pluto to know which code belongs to which cell, and how cells should be ordered. Notebooks are saved every time you run a cell.
> - **HTML** - (_partial support_) Right click on the page and select "Save Page As..." or "Save As...". _Styles might not get exported correctly._

<br >

Can I export a notebook with `@bind` as a **standalone interactive document**?
> No. Your notebook runs _Julia code_ in response to interactivity, and therefore needs a connected Julia process to work. For creating interactive web visualisations, we recommend [observablehq.com](observablehq.com). You can try to export your Julia model into a static dataset with precomputed results, and access it from JavaScript. If this is not possible, you can rent a VPS and use one of the Julia web frameworks.
>
> _We might do something cool in this area at some point. Get in touch if you want to collaborate!_

<br >

Can I use Pluto **remotely**?

> You can run Pluto _on a server_, and use the browser on your own computer as user interface. For this, you need to set up an _SSH tunnel_. First, log in to your server using SSH and start a Pluto server. Then open a local terminal on your own computer and type:
> 
> ```bash
> ssh user@ipaddress -LN 1234:localhost:1234
> ```
> with `user` and `ipaddress` filled in accordingly. You can then go to [`http://localhost:1234/`](http://localhost:1234/) on your own computer to get started! For more info and instructions for Windows, see [this guide](https://medium.com/@apbetahouse45/how-to-run-jupyter-notebooks-on-remote-server-part-1-ssh-a2be0232c533).

## ⚡ Writing and running code

How do I make my variables reactive?

> All global variables are automatically reactive!

<br >

How do I write **multiple expressions** in one cell?

> You can use a `let ... end` block or a `begin ... end` block to wrap multiple expressions into one.

<br >

I used **`print` and `display`** but nothing is happening! Help!
> These functions will still write **to the console** where you started Pluto. To display things in Pluto.jl, you simply **output the value you want to show**.
>
> For example, instead of 

```julia
begin
    x = 25.0
    display(sqrt(x))
end
```

```julia
begin
    y = 0.1
    display(cos(x))
    display(sin(x))
end
```

> you can write

```julia
begin
    x = 0.1
    sqrt(x)
end
```

```julia
begin
    x = 0.1
    cos(x), sin(x)
end
```

> In Julia, _the last subexpression in a block (`begin`, `let`, `if`, etc.) is the output value_. 

<br >

How can I **modify a variable** in a different cell?

> Variables can only be **assigned** and **modified** in a single cell. This is what makes reactivity possible:
> 
> For example, if you have four cells: `"I have $(n) pets"`, `n += 3`, `n *= 2` and `n = 0`, what is supposed to happen?
> 
> Try to write all assignments in one cell, using a `begin ... end` or a `let ... end` block, or try renaming you variables. The example above would become: 

```julia
"I have $(n_today) pets"
```
```julia
begin
    n_today = n_yesterday
    n_today += 3
    n_today *= 2
end
```
```julia
n_yesterday = 0
```

<br >

That doesn't work for me!
> Sometimes a mutable state makes the most sense for your problem.
> 
> In Pluto, assignments to _values_ (e.g. `a = 1`) will 'trigger' reactivity, but assignments to _properties_ (e.g. `a.start = 2` or `a[5] = 3`) will not. This means that you can use a `Ref` ([docs](https://docs.julialang.org/en/v1/base/c/#Core.Ref)) to create 'non-reactive' variables.

<br >

How can I write different methods/specialisations for a function?
> You need to put all definitions in one cell, using a `begin ... end` block.


<br >

Can I use **`@async`** to update values reactively on demand?
> Unfortunately not. Pluto.jl uses _static code analysis_ to determine which cells to run next — it does _not_ use wrappers or a polling mechanism to watch variables in real-time. However, the **`@bind` macro** might be able to do what you want! Have a look at the Interactivity sample inside Pluto. Feel free to open a GitHub issue if this doesn't suit your needs.


## 🙋 Other questions - let us know!

If you see something strange or if you have trouble using Pluto, let us know by [opening a Github Issue](https://github.com/fonsp/Pluto.jl/issues). With your help, we can make Pluto work for everyone 🌈

If you want to quickly share your thoughts, use the quick and easy **feedback form** on the bottom of your Pluto notebook. You have the option to leave your email address, or to do this anonymously.

![feedback form screenshot](https://user-images.githubusercontent.com/6933510/78135402-22d02d80-7422-11ea-900f-a8b01bdbd8d3.png)