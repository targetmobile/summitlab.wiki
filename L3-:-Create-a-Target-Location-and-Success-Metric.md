In this lesson, we are going to create a Target location and track a success metric in the app that you just downloaded. Think of this as a template that you can reuse in different A/B tests to show different offers. 


### Create a Target Location

1) Open Xcode and navigate to **ViewController.m**

![](https://github.com/targetmobile/summitlab/blob/master/L327-Images/L327-L3-navigation-call.png)

2) Scroll down to the method with the name - **(void)welcomeMessageCampaign**. The code to create a Target Location is already in place. This snippet makes a call to the Target server and gets the content for that particular location. 

In this step you have to do two things

a. Uncomment the code. You can select the block using your mouse or keyboard and hit Cmd + / to uncomment. 

Your method looks like this now
![](https://github.com/targetmobile/summitlab/blob/master/L327-Images/L327-L3-create-location-before.png)

It should look this after you uncomment. Please note that the first four lines are still in green. Those are just instructions and leave it as it is. 

![](https://github.com/targetmobile/summitlab/blob/master/L327-Images/L327-L3-create-location-after-uncomment.png)

b. Change the target location name.

Here 'M5-welcome-message' is the name of the location. Change the prefix 'M5' with your unique user number eg:'E7'. This will show up in the content location dropdown in the UI.

![](https://raw.githubusercontent.com/targetmobile/summitlab/master/L327-Images/L327-L3-create-location-change-name.png) 

c. Hit Cmd + S to save the file. 

### Create a Success Metric

Now, we have to register a success metric when the user taps the register button. 

1) Navigate to RegistrationViewController.h

![](https://raw.githubusercontent.com/targetmobile/summitlab/master/L327-Images/L327-L3-navigation-confirm.png)

2) Scroll down to makeMboxConfirm and uncomment the code. This call is a signal that the user has reached the registration page. 

Similar to the previous step, you have to do two tasks. 

a. Uncomment the code block
Your method looks like this now
![](https://raw.githubusercontent.com/targetmobile/summitlab/master/L327-Images/L327-L3-mbox-confirm-before.png)

After you uncomment, it should look like this
![](https://raw.githubusercontent.com/targetmobile/summitlab/master/L327-Images/L327-L3-mbox-confirm-after.png)

b. Change the success metric name. Here 'M5-user-registered' is the name of the success metric. Change the prefix 'M5' with your unique user number eg:'E7'. This will show up in the success metric dropdown in the UI.

![](https://raw.githubusercontent.com/targetmobile/summitlab/master/L327-Images/L327-L3-mbox-confirm-change-name.png)

3)  Hit Cmd + S to save the file. 

### Build the app

Press the play button. 

![](https://raw.githubusercontent.com/targetmobile/summitlab/master/L327-Images/L327-L3-build-app.png)

Now, you have successfully created a target location and tagged a success metric. Let's go to the UI and create an A/B test. 











