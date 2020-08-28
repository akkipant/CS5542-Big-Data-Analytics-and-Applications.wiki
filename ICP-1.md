# Introduction
In this ICP we learned how to work with Google Colab Notebook and explored the data.csv.

# Objective
1.	Download the Data from the following link into your google drive.
	a.	https://umkc.box.com/s/y3niwfccpumnzbkyunwyznngb1xtd7a6 
2.	Mount the google drive to Google Colab notebook and read the data using the python Pandas library.
3.	Perform 3 data analysis tasks on the data.  
4.	Create the Github repository.
5.	Save the Colab notebook in your Github repository. 

# Approach/ Methodology

## Mounted the drive
![](https://github.com/akkipant/CS5542-Big-Data-Analytics-and-Applications/blob/master/ICP-1/Documentation/mountDrive.png?raw=true)


### Brief Explanation
1.	Here I have mounted the drive by providing permission to the Colab to access my drive data.

## Loaded the CSV to DataFrame

![](https://github.com/akkipant/CS5542-Big-Data-Analytics-and-Applications/blob/master/ICP-1/Documentation/loadExplore.png?raw=true)

### Brief Explanation
1.	Here I have loaded the data from the CSV file into the DataFrame.

## Map the string into int and found correlation

![](https://github.com/akkipant/CS5542-Big-Data-Analytics-and-Applications/blob/master/ICP-1/Documentation/loadExplore.png?raw=true)

### Brief Explanation
1.	Here I have mapped the string value into int values so the correlation can be found.
2.	After that, I have run the corr() to find the correlation of different columns with each other.
3.	Then I printed the correlation of all the columns with respective of diagnosis in Descending order.

## Distinct count and info()

![](https://github.com/akkipant/CS5542-Big-Data-Analytics-and-Applications/blob/master/ICP-1/Documentation/countInfo.png?raw=true)

### Brief Explanation
1.	Here I have used two different analysis techniques.
2.	One is value_count() which provides us with the distinct count, in this case, the number of 0 and 1's.
3.	Other is info() which provides us with the information of the dataframe and the data stored in it.

# Conclusion
We learned how to use github and google colab and also got a good understanding of pandas dataframes.

## [Youtube Link](https://youtu.be/BnyLK9MP2FE)