The next expected drop feature estimates the hours until the next drop via the below method:

![f1]

In simpler terms:

![f2]


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{\left(dateUpdated-dateCreated\right)}{TotalAmountOfDrops}-\left(dateNow-dateUpdated\right)=timeTillExpectedDrop
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=hoursPerDrop-timeSinceLastDropInHours