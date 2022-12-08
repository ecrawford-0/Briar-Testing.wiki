## Introduction

A couple of tests were performed to see how messaging worked via bluetooth and connected the same local wifi network/hotspot. The offline installation of Briar was also tested.

_**Note that there are not many screenshots for these tests as the app will block users from taking screenshots. If a user attempts to take a screenshot it will only show a blank screen. Which could be good for the sake of privacy but is bad for trying to show testing._ 

Below is a screenshot taken, it appeared that popups from the apps could be screenshotted, but nothing else.

![Screenshot_20221130-170758](https://user-images.githubusercontent.com/61421800/206480143-e544b830-e443-478c-9e59-efdede04bc7f.png)
 

## Bluetooth testing 

One features is that Briar can function using bluetooth, and can be used for creating contacts. For the following we tested creating contacts and sending messages only over bluetooth. 

**For all the tests the phones were in airplane mode**  

First we tested adding contacts over bluetooth.

Below are the steps taken during the test using 2 devices: 
1. Open the Briar app.
2. Click the menu in the top right, it should have options for `Contacts`, `Private Groups`, `Forums`, `Settings` and `Sign-out`. 
3. Click on the `Settings` option.
4. Click on the `Connections` option.
5. Enable it so it can `Connect to contacts via Bluetooth`.
6. Disable the options to it can't `Connect to contacts via the Internet` or `Connect to contacts on the same Wi-Fi` network`.
7. Then go back to the contacts page, click the plus bottom in the lower right corner and select the option to add contact nearby.
8. With you you can only add contacts with people physically close to each other, a QR code will be generated to add contact on the bottom half of the screen and on the top of the screen the camera will be visible so the other phone's QR code can be read.
9. both QR codes are scanned and if everything a contact will be added for both phones.
10. Both phones should be able to message each other. As long as there is a green indicator next to the contact name, should mean messages should do through.

### Interesting findings 

- One thing to note is that these QR codes should only be able to used if scanning the codes in person, and wouldn't work if the QR code is sent over emailed to the other person.
- The connection range is quite far, and devices can connect when in different rooms. 

## Wifi
One features is that Briar can send messages when 2 devices are connected to the same network. For the following we tested sending messages when connected to the same hotspot network.

**For all the tests the phones were in airplane mode**  

1. Open the Briar app.
2. Click the menu in the top right, it should have options for `Contacts`, `Private Groups`, `Forums`, `Settings` and `Sign-out`. 
3. Click on the `Settings` option.
4. Click on the `Connections` option.
5. Enable it so it can `Connect to contacts on the same Wi-Fi network`.
6. Disable the options to it can't `Connect to contacts via the Internet` or `Connect to contacts via Bluetooth`.
7. Connect both the same phones to the same hotspot/network 
8. If everything went correctly on the contact page, the contact should have the green online indicator next to the name.
9. Sending messages to and from both devices should work.


### Interesting things to note 
- neither of the phones even need to even have internet connection. Both devices were in airplane mode, but could connect to each other. 
- When connecting to the hotspot it was slightly more finicky/sensitive and didn't work a few times. 

## Offline installation
The Briar app can also be installed without any internet connection. One device with Briar installed can share the app when another device is connected to its hotspot. To share an app offline the following steps were performed.

1. Open the Briar app.
2. Click the menu in the top right, it should have options for `Contacts`, `Private Groups`, `Forums`, `Settings` and `Sign-out`. 
3. Click on the `Settings` option.
4. Under Actions select `Share this app offline`
5. Enable Wi-Fi if its not already enabled
6. The hotspot should be started 
7. Connect the second device to the hotspot 
8. On the first phone click next, it will show an IP address and port number to go to
9. On the second device go to the specified IP and port that will be for the apk file to download 

![Screenshot_20221201-132230](https://user-images.githubusercontent.com/61421800/205156078-5b849a54-02f9-4f1b-bfe6-13bd29b0adf7.png)

10. There will be a warning from the browser, allow the app to be downloaded, and then the app should be successfully downloaded.

## Other things to note:

- When using Briar it did seem to have an impact on battery drain.
- Connecting over bluetooth seemed more stable compared to over wifi from our tests.