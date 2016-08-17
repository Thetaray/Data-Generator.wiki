#Welcome to the Data-Generator wiki!
Data Generator is a services for creation and visualization data set by user specification.

[Presentation](https://prezi.com/omf8xlbdxkpm/random-data-generate/)



## The Purpose:
Create a random data with a known hidden patterns for simulate big data analysis with ThetaRay system.

## The Idea:
Data composed from Containers that every container belong to a specific cluster.

There are three type of containers:
* RegularContainer - composed from Features
* SphereContainer - samples just on the mantle [TBD in the sphere implantation]
* SobolContainer - the same subpattern but with little change.

There are three type of Features:
* DateFeature - 
* StringFeature - 
* DistributionFeature - according to those [distribution]
(http://commons.apache.org/proper/commons-math/userguide/distribution.html).

## How to use
**create** method
<br/>![](https://github.com/Thetaray/Data-Generator/blob/master/%20how%20to%20use/1.png)
<br/>insert the JSON for creating data and press "Try it out!" button.
<br/>(The result data path will be in the Response Body, under outputFile value.)
<br/>![](https://github.com/Thetaray/Data-Generator/blob/master/%20how%20to%20use/2.png)

**DataVisualization** method
<br/>![](https://github.com/Thetaray/Data-Generator/blob/master/%20how%20to%20use/3.png)
<br/>(The result path is [Server_Path]:[port]/LastRun/index.html)
<br/>![](https://github.com/Thetaray/Data-Generator/blob/master/%20how%20to%20use/4.png)
<br/>You can see examples of json input and the pic result in the Json Examples folder.