### Formula
The next expected drop feature estimates the hours until the next drop via the below formula:

![f1]

In simpler terms:

![f2]


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{\left(dateUpdated-dateCreated\right)}{TotalAmountOfDrops}-\left(dateNow-dateUpdated\right)=timeTillExpectedDrop
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=hoursPerDrop-timeSinceLastDropInHours


### Why is my estimate negative?
This will happen when the time calculated till the next drop has already passed. This is bound to happen closer to the date estimated, or if the seller is no longer actively updating this listing.