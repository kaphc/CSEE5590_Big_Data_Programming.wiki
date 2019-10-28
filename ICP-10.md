## Objectives:
### Part –1:
* [Import the dataset and create data frames directly on import.]()
* [Save data to file.]()
* [Check for Duplicate records in the dataset.]()
* [Apply Union operation on the dataset and order the output by Country Name alphabetically.]()
* [Use Groupby Query based on treatment.]()
### Part –2:
* [Apply the basic queries related to Joins and aggregate functions (at least 2)]()
* [Write a query to fetch 13th Row in the dataset.]()
## Part-1
### Import the dataset and create data frames directly on import.
* Code:
```
object DataFramePart1 {
  def main(args: Array[String]) {
    System.setProperty("hadoop.home.dir", "D:\\winutils")

    val spark = SparkSession
      .builder()
      .appName("Spark SQL")
      .config("spark.master", "local")
      .getOrCreate()

    val df = spark.read.option("header", true).csv("data/survey.csv")

    df.show()
  }
}
```
* Output:

### Save data to file.
### Check for Duplicate records in the dataset.
### Apply Union operation on the dataset and order the output by Country Name alphabetically.
### Use Groupby Query based on treatment.
## Part-2
### Apply the basic queries related to Joins and aggregate functions (at least 2)
### Write a query to fetch 13th Row in the dataset.