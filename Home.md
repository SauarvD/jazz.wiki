# Creating Azure Applications on Jazz

## Overview
Developers can now create their Azure Applications using the Jazz platform. Users are allowed to select azure as deployment platform to deploy services of type function and website. AWS is still the primary deployment platform and AZURE is available as an optional deployment platform.

*Note:* This feature is supported as an extension. Jazz admins will need to apply the extension to an existing Jazz environment.

<br/>

* [Supported Services](#supported-services)
* [Supported Event Sources and Frameworks](#supported-event-sources-and-frameworks)
* [Creating Azure Applications](#creating-azure-applications)
* [Azure Metrics](#azure-metrics)

<br/>

<div id="supported-services">
</div>

## Supported Services

* Azure FunctionApp
* Azure WebApp
<br/>

*Note:* Azure functionApp supports only two runtimes as of now. NodeJS and C#

<img src='https://raw.githubusercontent.com/SauarvD/jazz/develop/misc/wiki/images/azure-func-runtime.png'>

<br/>

<div id="supported-event-sources-and-frameworks">
</div>

## Supported Event Sources and Frameworks

Azure FunctionApp supports following event sources

* Schedule - Cron
* Schedule - Rate
* Cosmos DB
* Event Hub
* Storage
* Service Bus

<br/>

<img src='https://raw.githubusercontent.com/SauarvD/jazz/develop/misc/wiki/images/azure-func.png'>

<br/>

Azure WebApp supports all the existing three websites types

* HTML (static)
* Angular
* React

<br/>

<img src='https://raw.githubusercontent.com/SauarvD/jazz/develop/misc/wiki/images/azure-web.png'>

<br/>

<div id="creating-azure-applications">
</div>

## Creating Azure Applications

### Part 1: Service Type
<br/>

<img src='https://raw.githubusercontent.com/SauarvD/jazz/develop/misc/wiki/images/azure-service.png'>

<br/>

### Part 2: Service Runtime
<br/>

<img src='https://raw.githubusercontent.com/SauarvD/jazz/develop/misc/wiki/images/azure-runtime.png'>

<br/>

### Part 3: Service Details
<br/>

<img src='https://raw.githubusercontent.com/SauarvD/jazz/develop/misc/wiki/images/azure-details.png'>

<br/>

### Part 4: Azure Event Triggers
<br/>

<img src='https://raw.githubusercontent.com/SauarvD/jazz/develop/misc/wiki/images/azure-event-triggers.png'>

<br/>

### List Service
<br/>

<img src='https://raw.githubusercontent.com/SauarvD/jazz/develop/misc/wiki/images/azure-service-list.png'>

<br/>

<div id="azure-metrics"></div>

## Azure Metrics
All Azure services have a storage account associated with it and the metrics data is provided through it.
<br/>

<img src='https://raw.githubusercontent.com/SauarvD/jazz/develop/misc/wiki/images/azure-metrics.png'>

<br/>