---
title: "Introducing LLMs as a Tool to Learn Python"
teaching: 10 # teaching time in minutes
exercises: 15 # exercise time in minutes
---

::::::::::::::::::::::::::::::::::::::: objectives

- **Identify** your learning goals
- **Choose** an AI chatbot
- **Understand** the basics of Python
- **Use** Python to load data

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- What do I want to learn?
- What AI chatbots are available to me?
- How do I get started with Python?

::::::::::::::::::::::::::::::::::::::::::::::::::

## Generative AI As A Learning Tool

Generative models and agents, including LLMs, can be used to automate a wide variety of tasks,
at work and in our lives. But automating a task while we are still learning how to do it 
can limit our learning and our ability to build up more complex and creative skill sets.

We can use AI tools to positively support our learning journey instead. In this class we will explore and practice some ways that we can use Large Language Models to inform, challenge and support us as we learn how to write software code to analyse research data.

### Choosing An AI Partner

There are many popular AI models available online, including:

- [ChatGPT](https://chatgpt.com)
- [Claude](https://claude.ai/)
- [Copilot](https://copilot.microsoft.com)
- [Gemini](https://gemini.google.com/app)

In addition, institutions might run their own, local copies of models like such as DeepSeek or Mistral:

:::::::::::::::::::::::::::::::::::::::  challenge

## Challenge : What Tools Do We Have

Do you know what Generative AI tools are available and supported in your environment?

Discuss with each other and with your instructor:

1. What AI tools have you heard of?
2. Which are most often used in your institution/s?
3. Are there any special policies that affect your choice?
4. Can you access your tool of choice right now?

::::::::::::::::::::::::::::::::::::::::::::::::::

Consult with your instructor on which LLMs are appropriate to use today and open a session.

## Getting Started with Python

### Why learn Python?

We'll use Python in this lesson to practice running code and asking an AI chatbot for help.
While we don't aim to provide a comprehensive introduction to Python, there are several reasons why it is a good choice:

- Python does not involve lots of pointing and clicking, and that's a good thing
- Python source code is relatively easy for humans to read
- Python code is great for reproducibility
- Python is interdisciplinary and extensible
- Python works on data of all shapes and sizes
- Python produces high-quality graphics

:::::::::::::::::::::::::::::::::::::: testimonial

### This lesson is built on the work of others

Most of this lesson is adapted from AI Carpentry's [Learning to Code in R with AI Chatbots](https://carpentries-incubator.github.io/coding-with-llms-novice/), much of which in turn was based on [Data Analysis and Visualisation in R](https://southampton-rsg-training.github.io/data-analysis-and-visualisation-r) by Southampton Research Software Group licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0), and [Data Analysis and Visualization in R for Ecologists](https://datacarpentry.github.io/R-ecology-lesson) and [R for Reproducible Scientific Analysis](https://swcarpentry.github.io/r-novice-gapminder).

::::::::::::::::::::::::::::::::::::::::::::::::::

### What is Python?  What is Positron?

The term _Python_ is used to refer to both the programming language and the software that interprets the scripts written using it.

[Positron](https://posit.co/products/ide/positron) is a program designed to make coding for data science easier, with a lot of features supporting Python.
To run your code, Positron needs a working installation of Python, so both need to be present on your computer.

### Knowing your way around Positron

Let's start by learning about Positron, which is an open-source Integrated Development Environment (IDE).

We will use Positron to write code, navigate the files on our computer, inspect the variables we are going to create, and visualize the plots we will generate.

![RStudio Interface.  Clockwise from top left: Source, Environment, Output, Console.](
    fig/positron-annotated.png
){
    alt="Positron interface showing four panes."
}

Positron runs your code using a **Python environment**: a self-contained Python setup with its own packages.
During [setup](../learners/setup.md) you created an environment for this lesson's project folder, and Positron uses it when that folder is open.
The active environment is shown in the **interpreter picker** at the top of the window; clicking it lets you see the environments available to you and switch between them.

The default layout split Positron's interface into four main panes:

- **Source** (centre): where you open and edit your code files. 
  Python code can be written here and saved as a file with a name ending with `.py` so you can re-run it later.
- **Console** (below the editor): a live Python session where you can type a single line of code, run it, and immediately see the result.
  Code typed here is run straight away but is not saved.
  The Console can also contain the output of code run from the Source pane.
- **Session information** (top-right): includes information about the current Python session, e.g. a list of values and datasets, and some details about their contents. 
  This can help us keep track of what we have created.
- **Output** contains previews of plots and other images/files we create with the code that we run.
  Images here can be "popped out" into their own tab in the Editor pane, to view a larger version.

## Python Basics

### Running commands

You can get output from Python by typing math in the console:

```python
3 + 5
```

```output
[1] 8
```

```python
12 / 7
```

```output
[1] 1.714286
```

### Assigning values to objects

However, to do useful and interesting things, we need to assign *values* to *objects* and name them through *variables*.

A *value* is a piece of information that we want to store and retrieve at some later time, i.e. a number, a sequence of numbers, or even collections of data.
For now we will start with numbers and later move onto larger collections of values, such as a table read from a file.

A *variable* is a name that refers to an object.
You can use any name such as `x`, `current_temperature`, or `subject_id` but we recommend keeping object names explicit and not too long.

To create a variable, we write its name, then the assignment operator `=`, then the value we want to give it:

```python
weight_kg = 55
```

`=` is the assignment operator.
It assigns the value on the right to the variable on the left.
So, after running `weight_kg = 55`, the variable `weight_kg` holds the value `55`.
You can read this as _"`weight_kg` is set to 55"_.

### What is my variable?

Once a variable is created, there are two easy ways to see information about it:

1. **The Variable pane:** In the _Variables_ tab of the session information pane, `weight_kg` is listed with the type `int` (short for "integer") and the value `55`.
   This list of variables will update as you work, and can be helpful to keep track of what is happening.

2. **Displaying the value:** Assigning a value to a variable does not produce any output.
To inspect the value of a variable, you can type the variable's name on its own in the Console, or use the `print` function:

```python
weight_kg = 55     # assign the value; no output
weight_kg          # type the variable name in the Console and press Enter to display its value
print(weight_kg)   # display the value of the variable as output from a script
```

## Load Data

[Gapminder](https://gapminder.org) provides data to help people better understand global macrotrends.
We'll use a subset of the Gapminder data, provided as a CSV file, that contains six variables:

| Column      | Description              |
|:------------|:-------------------------|
| country     |                          |
| year        |                          |
| pop         | total population         |
| continent   |                          |
| lifeExp     | life expectancy at birth |
| gdpPercap   | per-capita GDP           |

This data is included in the example files that you downloaded during the workshop setup, inside a folder called `data`.

To begin working with it, we need to import a popular _library_ for data analysis in Python, called **pandas**.
A library is a collection of specialised functionality that can be added to a Python session.

Before a library can be used in a session, it must be installed on the system (once) and *imported* into the session (every time it is needed).

Pandas was installed during the workshop setup, and can now be imported:

```python
import pandas as pd
```

`as pd` allows us to refer to pandas by an abbreviated name, so that we can type `pd` instead of `pandas` each time.
This is an extremely common convention.

Now that is has been imported, we can use pandas to load the data.

```python
gapminder = pd.read_csv("data/gapminder_data.csv")
```

We are using the `read_csv()` function from pandas to read the data from the file and store it in a *DataFrame*: a specialised kind of variable that pandas provides for holding rows and columns of data.

This statement doesn't produce any output because, as you might recall, assignments don't display anything.
If we want to check that our data has been loaded, we can check the Variables pane again in Positron.

To look at the top of the data, we use the DataFrame's `head()` method:

```python
gapminder.head()
```

```output
       country  year       pop continent  lifeExp   gdpPercap
0  Afghanistan  1952   8425333      Asia   28.801  779.445314
1  Afghanistan  1957   9240934      Asia   30.332  820.853030
2  Afghanistan  1962  10267083      Asia   31.997  853.100710
3  Afghanistan  1967  11537966      Asia   34.020  836.197138
4  Afghanistan  1972  13079460      Asia   36.088  739.981106
```

By default, `head()` shows the first five rows.
The numbers down the left-hand side (0, 1, 2, …) are the DataFrame's *index*: a unique number of each row.
You can ask for a different number of rows by putting it in the brackets, for example `gapminder.head(10)`.

Quickly explore the dataset using the `describe()` method:

```python
gapminder.describe()
```

```output
              year           pop      lifeExp      gdpPercap
count  1704.00000  1.704000e+03  1704.000000    1704.000000
mean   1979.50000  2.960121e+07    59.474439    7215.327081
std      17.26533  1.061579e+08    12.917107    9857.454543
min    1952.00000  6.001100e+04    23.599000     241.165877
25%    1965.75000  2.793664e+06    48.198000    1202.060309
50%    1979.50000  7.023596e+06    60.712500    3531.846989
75%    1993.25000  1.958522e+07    70.845500    9325.462346
max    2007.00000  1.318683e+09    82.603000  113523.132900
```

:::::::::::::::::::::::::::::::::::::::: keypoints

- Choosing which and when to use Generative AI tools require thoughtful goal-setting.
- Python and Positron provide a reasonable entry point with a focus on data analysis.
- The Gapminder dataset contains global metrics for data analysis.

::::::::::::::::::::::::::::::::::::::::::::::::::
