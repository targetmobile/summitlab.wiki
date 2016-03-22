Now that you understand how Target sends the response, try using it to make more substantial changes in the app. 
You can hide the twitter and facebook buttons on the login screen or replace the logo. 

1) Here is a screenshot of an activity for testing the effectiveness of the social buttons on the login screen. 

![](https://www.dropbox.com/s/6mffatkv5w3qdu7/L327-L9-image.png?dl=0)

In the experience, just add a string that you can use to switch the experience in the app. For example, here is the experience content for 'Both Social'. Target will return this string if the user qualifies for this experience. The app should contain logic to decide what to do when this string is returned. 


2) Snippet for creating the target location

`
-(void)socialLoginCampaign
{
    
    ADBTargetLocationRequest* locationRequest = [ADBMobile targetCreateRequestWithName:@"social-signup"
                                                                        defaultContent:@"Return this when inactive"
                                                                        parameters:nil];
    [ADBMobile targetLoadRequest:locationRequest callback:^(NSString *content)
     
     {
         [self performSelectorOnMainThread:@selector(socialLoginCampaignChanges:)
                                withObject:content
                                waitUntilDone:NO];
     }
     ];
 }
`

3) Snippet for making the changes on the viewcontroller


    -(void)socialLoginCampaignChanges: (NSString*) content
    {
        NSLog(@"Response from Target (social-signup) --- %@", content);

        if ([content isEqualToString:@"fb"])
        {
            _btnFacebook.hidden = NO;
        }
        else if ([content isEqualToString:@"tw"])
        {
            _btnTwitter.hidden = NO;
        }
        else if ([content isEqualToString:@"both-social"])
        {
            _btnFacebook.hidden = NO;
            _btnTwitter.hidden = NO;
    }


Similarly, see if you can replace the logo on the login screen. Grab a dummy image from google images and add it to the supporting files folder. 