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

You can get output from R by typing math in the console:

```r
3 + 5
```

```output
[1] 8
```

```r
12 / 7
```

```output
[1] 1.714286
```

### Assigning values to objects

However, to do useful and interesting things, we need to assign *values* to *objects* and name them through *variables*.

A *value* is a piece of information that we want to store and retrieve at some later time, i.e. a number, a sequence of numbers, or even collections of data, for now we will start with numbers and later move onto collections of numbers which in R are called *vectors*.

An *object* is programming speak for a thing with known properties.
You can think of an object as a box with a label, holding the value inside.

A *variable* is a name that refers to an object.
You can use any name such as `x`, `current_temperature`, or `subject_id` but we recommend keeping object names explicit and not too long.

To create an object, we need to give it a name followed by the assignment operator `<-`, and the value we want to give it:

```r
weight_kg <- 55
```

`<-` is the assignment operator.
It assigns values on the right to objects on the left.
So, after executing `weight_kg <- 55`, the value of `weight_kg` is `55`.
The arrow can be read as 55 **goes into** `weight_kg`.

### What is my object?

Once an *object* is created there are two ways we can get information about that object:

1. Environment tab -- In the Environment tab in the top right of RStudio, 'weight\_kg' has the type numeric length 1 and value 55.
Make sure to keep an eye on the other values that appear here when using RStudio to understand what objects you have.
This tab is great for small variables, when inspecting larger or more complicated objects it is better to use more advanced methods we will cover later on.

2. Print command -- When assigning a value to an object, R does not print anything.
You can force R to print the value by using parentheses or by typing the object name:

```r
weight_kg <- 55    # doesn't print anything
(weight_kg <- 55)  # but putting parenthesis around the call prints the value of `weight_kg`
weight_kg          # and so does typing the name of the object
```

## Load Data

[Gapminder](https://gapminder.org) provides data to help people better understand global macrotrends.
We'll use a subset from the [gapminder](https://jennybc.github.io/gapminder) package that contains six variables:

| Column      | Description              |
|:------------|:-------------------------|
| country     |                          |
| year        |                          |
| pop         | total population         |
| continent   |                          |
| lifeExp     | life expectancy at birth |
| gdpPercap   | per-capita GDP           |

We are going to use the R function `download.file()` to download the CSV file that contains the gapminder data.
Lets investigate the `download.file()` function.

In the R console type `help( download.file )` and then look at the help view that will open on the bottom right.
We can see a description and a list of arguments.
We need the first two, `url` and `destfile`.

- url: A character string giving a source URL for the data we use
  "<https://swcarpentry.github.io/r-novice-gapminder/data/gapminder_data.csv>".
- destfile: A character string (or *vector*) denoting the
  destination and name for the downloaded data we use
  "gapminder\_data.csv".

```r
download.file(url = "https://swcarpentry.github.io/r-novice-gapminder/data/gapminder_data.csv",
              destfile = "gapminder_data.csv")
```

You are now ready to load the data!
We use `read.csv()` to load the content of the CSV file as an object of class `data.frame`, we can again use `help( read.csv )` to learn about the arguments.
This time we just need the first argument `file` which we give the location of the file i.e. `destfile` from before.

```r
gapminder <- read.csv( "gapminder_data.csv" )
```

This statement doesn't produce any output because, as you might recall, assignments don't display anything.
If we want to check that our data has been loaded, we can check the environment pane in RStudio.

To check the top (the first 6 lines) of this data frame we use the function `head()`:

```r
head( gapminder )
```

```output
      country year      pop continent lifeExp gdpPercap
1 Afghanistan 1952  8425333      Asia  28.801  779.4453
2 Afghanistan 1957  9240934      Asia  30.332  820.8530
3 Afghanistan 1962 10267083      Asia  31.997  853.1007
4 Afghanistan 1967 11537966      Asia  34.020  836.1971
5 Afghanistan 1972 13079460      Asia  36.088  739.9811
6 Afghanistan 1977 14880372      Asia  38.438  786.1134
```

Quickly explore the dataset using the `summary()` function:

```r
summary( gapminder )
```

```output
   country               year           pop             continent        
 Length:1704        Min.   :1952   Min.   :6.001e+04   Length:1704       
 Class :character   1st Qu.:1966   1st Qu.:2.794e+06   Class :character  
 Mode  :character   Median :1980   Median :7.024e+06   Mode  :character  
                    Mean   :1980   Mean   :2.960e+07                     
                    3rd Qu.:1993   3rd Qu.:1.959e+07                     
                    Max.   :2007   Max.   :1.319e+09                     
    lifeExp        gdpPercap       
 Min.   :23.60   Min.   :   241.2  
 1st Qu.:48.20   1st Qu.:  1202.1  
 Median :60.71   Median :  3531.8  
 Mean   :59.47   Mean   :  7215.3  
 3rd Qu.:70.85   3rd Qu.:  9325.5  
 Max.   :82.60   Max.   :113523.1  
```

:::::::::::::::::::::::::::::::::::::::: keypoints

- Choosing which and when to use Generative AI tools require thoughtful goal-setting
- R and RStudio provide a reasonable entry point with a large and welcoming community
- The Gapminder dataset contains global metrics for data analysis

::::::::::::::::::::::::::::::::::::::::::::::::::
