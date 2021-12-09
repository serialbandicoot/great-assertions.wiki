One of the main difference with Great Expectations (GE) and Great Assertions (GA) is that GA is super light-weight and if required due to production security access can easily be converted to a single python script.

Test or Monitoring files can be written in the same way, you can create standard test classes. However when called from XMLRunner, the xml output can be used to measure the quality of data.

GA does not allow for tolerance in the same way as GE, which is where GA has several really powerful methods for data quality and can provide early warning if there are issues around the data.

The first is `expect_column_value_counts_percent_to_be_between`, this method will allow a test of the percentage of expected results. If analysis tells you that overall a field of data should have an allocation of certain data, then you can use this function to confirm.

For example if you have a Male/Female and you expect in a particular instance that Male is generally 75%, then you can add a range change to just this value, e.g. 70%-80%. By building up data metrics you can validate the quality of production data and raise potential issues before an issue manifests in a more detrimental way.

Another example is `expect_column_mean_to_be_between`, this method allows a statistical check on a column mean value. If you're expecting an Age field to be approx 30 then you can set a 25-35 limit.

## Why use this type of data monitoring?

There are several good reasons:

1. We know that data changes over time and this type of monitoring can provide early feedback
2. If a release goes ahead then this method will allow a quick way to check the data and its tolerances
3. Running this type of check is very easy 

