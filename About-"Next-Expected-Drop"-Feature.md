### What is it?
This feature guesses when the seller next is expected to drop the price on the item, based on their previous activity on the listing. Note this is an *estimate*, and works best on bigger sellers who typically drop in more expected ways.
### How it is Calculated
The next expected drop feature estimates the hours until the next drop via the below formula:

![f1]

In simpler terms:

![f2]


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{\left(dateUpdated-dateCreated\right)}{TotalAmountOfDrops}-\left(dateNow-dateUpdated\right)=timeTillExpectedDrop
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=hoursPerDrop-timeSinceLastDropInHours


### Why is my estimate negative?
This will happen when the time calculated till the next drop has already passed. This is bound to happen closer to the date estimated, or if the seller is no longer actively updating this listing. If the value is `-30` or below, you will see `"Listing Appears Inactive. Last Update Was {Date}"`