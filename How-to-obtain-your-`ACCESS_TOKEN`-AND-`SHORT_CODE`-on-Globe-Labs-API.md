Welcome to the sample-globeapi-sms-android wiki!

## How to obtain your `ACCESS_TOKEN` AND `SHORT_CODE` Follow these Steps!

### Step 1:

Register on [Globe Labs API](https://developer.globelabs.com.ph/users/sign_up)

***Note: Don't forget to confirmed your registration on your email.**

### Step 2:

After you have register you will be redirected to a page on the bottom part on **Apps Tab**

![](https://github.com/glide143/sample-globeapi-sms-android/blob/master/Screen%20Shot/1.png)

Choose Create App

### Step 3:

You will be redirected to a form that need to filled up

![](https://github.com/glide143/sample-globeapi-sms-android/blob/master/Screen%20Shot/2.png)

**You can use my endpoint/redirectUrl that i made:** https://request-api-key-service.herokuapp.com/code [**HTTP Request**](https://www.tutorialspoint.com/http/http_requests.htm) **used here is a** [**POST**](https://en.wikipedia.org/wiki/POST_(HTTP)) *request*



### Step 4:

After finish all and submit you will be redirect here

![](https://github.com/glide143/sample-globeapi-sms-android/blob/master/Screen%20Shot/3.png)

**In here you will see your basic app credential. And Also Here you can see your `SHORT_CODE`**

### Step 4:

Now, To get the `ACCESS_TOKEN` you can choose either of the following

![](https://github.com/glide143/sample-globeapi-sms-android/blob/master/Screen%20Shot/4_1.png)

**For me i personally choose option 2**

### Step 5:

After Clicking the url, You will be redirect to a page where you will put the phone number.

![](https://github.com/glide143/sample-globeapi-sms-android/blob/master/Screen%20Shot/5.png)

### Step 6:

You will receive a text with a code which will input here

![](https://github.com/glide143/sample-globeapi-sms-android/blob/master/Screen%20Shot/6.png)

### Step 7:

you got redirect and go to a page like this

![](https://github.com/glide143/sample-globeapi-sms-android/blob/master/Screen%20Shot/7.PNG)


**We only need the `code` value here to use later**

Which is this

![](https://github.com/glide143/sample-globeapi-sms-android/blob/master/Screen%20Shot/codeValue.png)

### Step 8:
We will be using an app called [Postman](https://www.getpostman.com/) to send a request to get our `ACCESS_TOKEN`
To do that, First install Postman after installment open the app once open just close the pop up
Now,just copy this link "http://developer.globelabs.com.ph/oauth/access_token" and paste it in the input box

***Note: this is important, choose POST only after that click the Params **

Then just follow what on the image


![](https://github.com/glide143/sample-globeapi-sms-android/blob/master/Screen%20Shot/8.PNG)


Then send. Also forgot some time it will be `Error 404` just retry and retry.

Finally,you will get a response with the value which will be your `ACCESS_TOKEN` and your subscriber phone number

![](https://github.com/glide143/sample-globeapi-sms-android/blob/master/Screen%20Shot/9.PNG) 



