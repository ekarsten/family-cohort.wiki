This tutorial will introduce you to the `tidy` way of dealing with data. Open up a new R script and run the following code to understand the basics of data manipulation.

# How data is structured

A data table has rows and columns. Rows are observations and columns are variables. So consider data about restaurant reservations, each row would be a reservation. Columns might include the date, name on the reservation, the number of people, the time, the phone number of the person making the reservation, whether the person attended the reservation, etc. Rows might be Eric's reservation, Leah's reservation, Joey's reservation, etc.

Another important notion is data types. Columns will each have a data type, and here are some of the common ones:
- Numeric columns
  - The number of people will be stored as integers
  - The duration of the reservation might be stored as a real number because it could be 1.3 hours say or something arbitrary
- Character columns, such as the name on the reservation
- Date/time columns (these are for dates and times and have special properties)
- Boolean columns. These are either True or False. An example might be the column describing whether or not someone attended the reservation.

# Our example data
Below is the code to load in the tidyverse functions (which includes a package called `dplyr`) which we will be using to manipulate data. The code then creates a simple table of fictitious data about some animals.
```
library(tidyverse)

df <-
  tibble(
    Animal = c("Dog", "Cat", "Dog",
               "Raven", "Cat"), 
    Weight = c(100, 40, 80, 16, 50),
    Height = c(23, 18, 40, 3, 16),
    Family = c("Mammal", "Mammal", "Mammal",
               "Bird", "Mammal"))
```
To see the data table we just loaded in, type `df` into the console. Also notice after we created the `df` object that it appears as an environment variable in R studio (see the upper right corner). We assign objects in R using either `=` or `<-`. We will use `<-` for clarity's sake. So we could assign `a` to be `5` by typing either
```
a <- 5
```
or
```
a = 5
```
# Selecting columns
Let's say we only want to know the animal type and its weight, then we would type
```
df %>% select(Animal, Weight)
```
The `%>%` is called piping. This is used to put the output of one function into the input of another. The above code is equivalent to 
```
select(df, Animal, Weight)
```
but for long commands, the first is stylistically preferable.

# Filtering rows
Now let's say we only want to consider data about mammals. We want to filter the rows down to those whose `Family` column is `"Mammal"`, so we type
```
df %>% filter(Family == "Mammal")
```
There are a few different logical statements we could be using to filter rows. For example, we could also filter down to those taller than 10
```
df %>% filter(Height > 10)
```
Logical operators include:
  - `<=`, `>=` less than or equal to, greater than or equal to
  - `<`, `>` less than, greater than
  - `==` equal to
When you are filtering, what you are actually doing is returning only the rows where a logical statement returns true. To see the vector of logical statements, type the following code:
```
df$Height > 10
```
