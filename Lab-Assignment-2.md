                                           
                                                  Lab Assignment 2

### ### ### 1.Spark Programming: Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.

We use Map reduce with apache spark with using Transformations and Actions.

Spark Transformations used are:  Flat map and Filter

FlatMap operations: The input text file is split into each single word.
val fil_input = input.flatMap(line=>{line.split(" ").filter(_.nonEmpty)})

Filter operation: Then each and every single word is filtered out based on "" marks and odd length words are filtered out,
val main_filter = fil_input.filter(e => e.stripPrefix(",").stripSuffix(",").trim.length%2!=0)

Spark Actions used are: Collect by and saveAsTextFile

We provide a text file as input to the scala program.Below are the screen shots 

The input text file:
![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab2/Documentation/Screen%20Shots/Input.png)

Scala programming running on console:
![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab2/Documentation/Screen%20Shots/Execution%20on%20console.png)

Results displayed on console:
![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab2/Documentation/Screen%20Shots/Results_Running.png)

Successful execution of the program.
![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab2/Documentation/Screen%20Shots/Successful_run.png)

Out put of the filtered words:
![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab2/Documentation/Screen%20Shots/Output.png) 

The overall architecture of MapReduce framework is below:
![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab2/Documentation/Screen%20Shots/Mapreduce%20Architecture.PNG) 
