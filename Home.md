# Spark

## Resources
* Nice Spark intro: http://mlwhiz.com/blog/2015/09/07/Spark_Basics_Explained/

### To install and work with Python
* Install scala (not sure if necessary -- I had scala before)
* Download spark from their website (any hadoop will do) [http://spark.apache.org/downloads.html](http://spark.apache.org/downloads.html)
* pip install py4j
* add the following to the .bashrc

    ````bash
    export SPARK_HOME=/usr/local/spark
    export PYTHONPATH=$SPARK_HOME/python
    