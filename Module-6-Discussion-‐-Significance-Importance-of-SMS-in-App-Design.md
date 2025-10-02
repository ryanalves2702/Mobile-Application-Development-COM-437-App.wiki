In App design, SMS is very important for making and accepting calls. Without SMS, we wouldn't be able to make or receive calls, we must implement SMS into our applications if we wish to have a call feature on our applications. It's as simple as that. Understanding SMS in app design is very important because it connects the user of the application and the application itself together. The tutorials in the webpages linked provide us with information about how we can either use Android's already existing SMS application through things such as intents, or we can either send messages directly through text messages using the SmsManager API; however, this would make using explicit SEND_SMS permission necessary. (Android - Sending SMS, n.d.). 

There are multiple steps in understanding how SMS actually works within applications. The first thing that we do is design the UI elements for message input/sending. Next, we would need to add SMS permissions without our app code, specifically in the manifest, and request it at the runtime of the application. Next, we would use the tools such as SmsManager.sendTextMessage() without our code to send messages straight through, or instead, open the actual messaging app. And finally, we would make sure that the user can receive SMS. We'd do this by making sure that our program uses a BroadcastReceiver, which will help to receive incoming messages and process messages to others. (Thornsby, 2018).

In order to use the technology tools to use develop an app to deliver messages, we need to use programming tools. Android programmers can use Android's SMS Manager class or even intent methods to accomplish this. We can use permissions as stated before; these permissions are things such as SEND_SMS and RECEIVE_SMS. This would be inputted into our app's manifest file. On top of this, developers must also make sure that they create a user interface that allows for SMS messaging to take place. Database integration is also necessary for including SMS into our app. (Suterwala, 2012).

The Who, what, when, where, how, and why in app design for SMS in the application are as follows below:

Who: The users who are receiving and delivering messages.

What: SMS messages delivery of updates or authentification.

When: Applications that utilize SMS will alert or deliver notifications when it is necessary.

Where: SMS is sent through cellular networks to people all around the world.

How: SMS is programmed into apps throughout the app development process, which then allows SMS messages and receiving to take place on apps that include SMS features.

Why: SMS works through low-bandwidth communications, which work without data. This makes SMS reliable for those in areas with bad reception, in cases of emergencies.

References:

Thornsby, J. (2018, December 2). App development: How to make calls, send SMS, and retrieve the user's contacts. Android Authority. https://www.androidauthority.com/send-sms-messages-app-development-856280/

Tutorialspoint. (n.d.). Android - Sending SMS. TutorialsPoint. https://www.tutorialspoint.com/android/android_sending_sms.htm

Suterwala, A. (2012, April 4). How to Handle SMS in Android Development. SitePoint. https://www.sitepoint.com/how-to-handle-sms-in-android/