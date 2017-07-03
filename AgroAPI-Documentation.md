In order to get the full experience of all resources from **AgroAPI**, a **SciCrop Product**, you need to know how our descriptive data modeling works. All of our systems are based on a main object called: **SciCropEntity**.

Here you can find an object example:

`{"authEntity":{},"payloadEntity":{},"actionEntityLst":[],"responseEntity":
 {"id":-1,"epochTime":1498487542148,"returnId":0,"returnMsg":"Success."}}`


Note that it contains 3 other objects and one list.

  * **authEntity:** This object is used to store all the extra information related to system user authentication like IP, session ID, etc.

  * **payloadEntity:** This object contains only lists of objects like farmEntityLst, cropEntityLst, personEntityLst, etc. It is used to transfer information in and out of our API.

  * **responseEntity:** This object is used to set the responses of each action on our API. Success, Expired Session, Database Import Error, etc are examples of returnMsg. Each return message has a specific returnId.

  * **actionEntityLst:** This is a list of ActionEntity objects. It is used to request a specific process execution by the API scheduler.

In order to access SciCrop API we will show an example:

First of all, download and install Advanced REST Client, a Google Chrome Extension.

![Advanced Rest Client](https://github.com/Scicrop/scicrop-engine/blob/master/java-land/scicrop-engine-utm/dist/docs/Screenshot%20from%202017-07-03%2016-21-50.png)

Launch the app, select the method **Post** and then select **Headers form**, as shown below:

At the field **Header name** you should select **Authorization**. On the right field, **Header value**, you have to click on the pencil icon and the app will prompt you to enter your email and password. Enter the email you registered on SciCrop API and then hit the button select, as below.

![select](https://github.com/Scicrop/scicrop-engine/blob/master/java-land/scicrop-engine-utm/dist/docs/Screenshot%20from%202017-07-03%2016-31-53.png)

Click on **Raw Payload** and paste the code below on the blank box. Please note that you should replace **your@email.com** by your login email. Also, you should contact SciCrop through **info@scicrop.com** to request your API ID

`{"authEntity":{"userEntity":{"email":"your@email.com","api_id":"contactSciCropInOrderToGetYourAPIId"}},"payloadEntity":{},"actionEntityLst":[],"responseEntity":{}}`

![payload](https://github.com/Scicrop/scicrop-engine/blob/master/java-land/scicrop-engine-utm/dist/docs/Screenshot%20from%202017-07-03%2016-46-20.png)

After that, click on **data form** and hit the button `USE X-WWW-FORM-URLENCODED` as shown below:

![urlencoded](https://github.com/Scicrop/scicrop-engine/blob/master/java-land/scicrop-engine-utm/dist/docs/Screenshot%20from%202017-07-03%2016-46-25.png)

On the top of the page, you will have to update the **Request URL**. Please insert the following URL: https://engine.scicrop.com/scicrop-engine-web/api/v1/station/scicrop

![request url](https://github.com/Scicrop/scicrop-engine/blob/master/java-land/scicrop-engine-utm/dist/docs/Screenshot%20from%202017-07-03%2016-46-55.png)

Then, hit the button send and you are supposed to get the response 200 ok as shown below:

![response ok](https://github.com/Scicrop/scicrop-engine/blob/master/java-land/scicrop-engine-utm/dist/docs/Screenshot%20from%202017-07-03%2016-47-41.png)

Scroll down until you find the StationLst. There you will find the info regarding all available stations, as shown below:

![stations available](https://github.com/Scicrop/scicrop-engine/blob/master/java-land/scicrop-engine-utm/dist/docs/Screenshot%20from%202017-07-03%2016-47-49.png) 