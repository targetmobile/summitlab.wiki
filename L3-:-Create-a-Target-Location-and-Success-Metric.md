In this lesson, we are going to create a Target location and track a success metric in the app that you just downloaded. Think of this as a template that you can reuse in different A/B tests to show different offers. 


### Create a Target Location

1. Open Xcode and navigate to **ViewController.m**

![](https://github.com/targetmobile/summitlab/blob/master/L327-Images/L327-L3-navigation-call.png)

2. Scroll down to the method with the name - (void)welcomeMessageCampaign. The code to create a Target Location is already in place. This snippet makes a call to the Target server and gets the content for that particular location. 

In this step you have to do two things

a. Uncomment the code. 

![](https://github.com/targetmobile/summitlab/blob/master/L327-Images/L327-L3-create-location-before.png)

b. Change the target location name.

![](https://raw.githubusercontent.com/targetmobile/summitlab/master/L327-Images/L327-L3-create-location-after.png) 

c. Hit Cmd + S to save the file. 

### Create a Success Metric

Now, we have to register a success metric when the user taps the register button. 

1. Navigate to RegistrationViewController.h

2. Scroll down to makeMboxConfirm and uncomment the code. 

![](https://raw.githubusercontent.com/targetmobile/summitlab/master/L327-Images/L327-L3-navigation-confirm.png)

3. Hit Cmd + S to save the file. 




















