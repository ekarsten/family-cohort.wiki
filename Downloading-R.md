# What is R?

R is an object-based full-feature functional programming language intended for statistics. It is open source, and users are able to build packages with helpful tools to accomplish specialized tasks.

For more information: see the R project website [here](https://www.r-project.org/about.html)

# What is RStudio?

Rstudio is a friendlier, more intuitive graphic user interface for R.

For more information: see the RStudio website [here](https://www.rstudio.com/about/)

# Tasks to do
For our cohort, you will nedd to download both of these pieces of software.

1. Download R: Click on [this link](https://cran.cnr.berkeley.edu/)
   * Select the version of R appropriate to your operating system from the set of three links at the top of the page
      * PC USERS
         - Select the link that says "base"
         - Select the link at the top that says Download R [version number] for Windows
      * MAC Users
         - Select the top link in the column of links that end with ".pkg"
   * Open the downloaded file and follow system prompts to install R
      - There will be a series of setup windows, click next to advance

2. Download RStudio at [this link](https://www.rstudio.com/products/rstudio/download/#download).
   * Scroll to the part of the page that says "Installers for Supported Platforms"
   * Select either the first link for Windows computers or the second link for Mac computers
   * Open the downloaded file and follow system prompts to install R Studio

3. Open Rstuido. On a Mac, find it by searching in spotlight. On a PC, find it by searching from the start menu.

4. Understanding the Rstudio Environment
   * In the upper left corner of Rstudio click on the icon with the green plus
   * Click R script
   * Your screen should now be roughly divided into four quadrants.
      - **The upper left quadrant** contains all of the files you currently have open. Right now, that should just be an R script. This is where you write a series of commands that you want to run in R. It is essentially a text document of tasks that you want to do.
      - **The lower left quadrant** of your screen is the R console. This is where you actually run commands and where the output of the commands you run is displayed. Try it out by typing `1+10` and then hitting enter.
      - **The upper right quadrant** has two relevant tabs:
         - The environment tab stores objects that you have named and stored by running R code. These objects include data tables, functions, variables, and more. In the console, try this out by typing `a <- c("Apples", "Oranges", "Peaches")` and hitting enter. This assigns to the letter a, a vector (ordered list of values) containing three text entries which are each pieces of fruit. You should see the object "a" pop up in the environment.
         - The History tab is a list of all of the commands that you have run in your R console. The bottom command is the most recent. Unlike the console, this only shows the commands that you have run and not their output.
      - **The lower right quadrant** has two relevant tabs as well
         - The files tab is a way of browsing files that you want to open in Rstudio. These will often be R scripts.
         - The Help tab is a way to find out more about commands in R. Let's learn more about the + command. Type `?sum` into the the R console to pull up the help page for the sum command in the help tab.