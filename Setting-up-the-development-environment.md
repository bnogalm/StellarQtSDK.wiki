If you are a newcomer to Qt, I recommend that you first check the official webpage at **[qt.io](https://qt.io)** 

Qt is under multiple licenses; the commercial license allows you to statically link without the need to comply with LGPL license. Some modules are only under the commercial one, but the main ones are under LGPL and some extras are GPL (e.g. QtCharts).

> ##### If you don’t know the difference, I recommend reading about the difference between the multiple open source licenses.

## - DOWNLOAD & INSTALL -

You can download Qt from the official website, however if you want to develop in compliance with LGPL or GPL, you shall go directly to the **Qt Downloads** archive (http://download.qt.io/ ) where all the releases can be found. For an easier later update of Qt, start by downloading the **online installer** to your respective development platform:

http://download.qt.io/official_releases/online_installers/

![guide_rev1_html_ded72299c4e7d533](https://user-images.githubusercontent.com/18525490/79670217-ab402380-81c1-11ea-9fee-0819612a8c5e.png)

When executing the install you first will be required to **create a Qt account** that you will use to ask questions or submit bugs, etc.

The installer will ask you which **components** to install.


> ##### I prefer to use the latest version; Qt releases use to be very stable.



Inside the latest Qt version, you will be able to select the **platform** to develop for. 
> ##### If you are in Windows and you plan to target Linux, ios or Android, I recommend selecting the **MinGW 64-bit** compiler instead of MSVC.  
> ##### NOTE: Always install a developer kit for your current environment; a nice thing about Qt is that it builds for multiple platforms using the same code, so you will be able to test it faster on your local computer without emulators or connected devices.

![guide_rev1_html_9ceafb57fc87b8c1](https://user-images.githubusercontent.com/18525490/79670889-636fcb00-81c6-11ea-8cf2-ad44bf4aace9.png)

> ##### You can also add extra packages and modules considering that these can be GPL.

From the Developer and Designer Tools section select the latest **MinGW 64-bit** - if you don’t have it already – and additionally the **OpenSSL**, as you will have to deploy it with your app.
> ##### Install sources if you plan to deploy the app in other platforms as Android.
 
![guide_rev1_html_ce0376b719ab61db](https://user-images.githubusercontent.com/18525490/79670669-13443900-81c5-11ea-8e25-5b75ed1994a6.png)






### OpenSSL for Android

Follow the below **tutorial** for compiling:
https://doc.qt.io/qt-5/android-openssl-support.html

**Binaries** can also be downloaded for Android development from KDAB repository:
https://github.com/KDAB/android_openssl

> ##### In any case, OpenSSL is recommended to be compiled by yourself from the official webpage, although for testing and fast setup it can be a good option.


## - TEST -

To test if everything is correctly installed, you may want to compile and execute the tests included in the **SDK**. 

To do this, first download the latest version of the SDK from the below link:
https://github.com/bnogalm/StellarQtSDK

> ##### If you have Git installed you can type in a terminal `git clone https://github.com/bnogalm/StellarQtSDK`

Run the **QtCreator** and load the project selecting **StellarQtSDKTest.pro**. 
You will be requested to select the target platforms. 

Once the platform is set, click on the **play** button on the left*. It will compile the SDK and execute the tests. It should finish with a sentence “Total number of failed tests: 0” in **Application Output**.

> ##### Nevertheless, I recommend that you read the guides available on the official webpage as it is very well documented - just take care of checking the documentation of the most recent version. Qt exists already for a long time so there is a lot of deprecated things. Some of the latest updates are not yet documented, however, you can always ask and get further information on the official forum.

![guide_rev1_html_5b2b3d42a188bfeb](https://user-images.githubusercontent.com/18525490/79670981-00326880-81c7-11ea-919a-1c7fa5ee1f37.png)

> ##### * The play button in the Application Output section only executes the last compiled version.