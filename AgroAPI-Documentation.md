'In order to get the full experience of all resources from **AgroAPI**, a **SciCrop Product**, you need to know how our descriptive data modeling works. All of our systems is based on a main object called: **SciCropEntity**.

Here you can find an object example:

  * {"authEntity":{},"payloadEntity":{},"actionEntityLst":[],"responseEntity":{"id":-1,"epochTime":1498487542148,"returnId":0,"returnMsg":"Success."}}


Note it contains 3 others objects and one list.

  * **authEntity:** This object is used to store all the extra information related to system user authentication like IP, session ID, etc.

  * **payloadEntity:** This object contains only lists of objects like farmEntityLst, cropEntityLst, personEntityLst, etc. It is used to transfer information in and information out of our API.

  * **responseEntity:** This object is used to set the responses of each action on our API. Success, Expired Session, Database Import Error, etc are examples of returnMsg. Each return message has a specifc returnId.

  * **actionEntityLst:** This is an list of ActionEntity objects. It is used to request specific process to be executed by API scheduler.


In order to access SciCrop API we will show an example:

First of all, download the Advanced REST Client, a Google Chrome Extension.

![Advanced Rest API](https://github.com/Scicrop/scicrop-engine/blob/master/java-land/scicrop-engine-utm/dist/docs/Screenshot%20from%202017-07-03%2016-21-50.png)
