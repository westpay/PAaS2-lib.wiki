# Import the lib

The communication between your App and our Payment Application (PA) is done via our lib. This must be imported in your IDE and your project.
You can download the latest release here: [https://github.com/orgs/westpay/releases](https://github.com/orgs/westpay/releases)

# Android Debug Bridge

To deploy code on our terminals, you will have to get Android Debug Bridge (ADB) up and running. You can read more about [ADB here.](https://developer.android.com/studio/command-line/adb)
All of our development terminals should come with ADB enabled over USB or Network, depending on the terminal model. To connect with ADB over network, you will have to perform a few extra steps to get ready.

## ADB over TCP/IP

1. Connect the payment terminal as per the description in the manual that comes with the terminal

2. After system start-up, when the screen states ”terminal closed” or ”terminal stängd” enter the following code via the terminal keypad: `147369` to enter the system menu.

3. Navigate to and select the menu option “Status” by using the terminal keypad.

4. In the Status view find the IP information and memorise it.

5. Now from the PC start your preferred terminal application (like powershell) and copy below command

```adb
adb connect 192.168.0.22:5555
```
_remember to replace the IP with the one you memorized in step (4)_

To verify your connection, you can send the following ADB command
`adb devices`

If successful, then you should see a response like:
```console
adb devices
List of devices attached
A10300023      device

```

## ADB over USB
If you have ADB installed, then you can verify your connection with the below command:
```console
adb devices
List of devices attached
A10300023      device

```

# Physical device

**Prepare the Payment Application service for PAaS application transactions**

The payment terminal needs to operate in POSAPP mode to be able to handle PAaS transactions.
To set this you will have to change the value in the following setting `/sdcard/West/BIT_OW/LocalConfig/config.d/ApplicationMode`
Below is an example how to do this

```adb
adb shell echo POSAPP > /sdcard/West/BIT_OW/LocalConfig/config.d/ApplicationMode
```

The Payment Application service starts the PAaS application by sending a broadcast to a specific package and class. Hence, the Payment Application service needs to know the PAaS application package and class name. 

The package and class name of the PAaS application are provided to the Payment Application service by two settings files,
```dir
/sdcard/West/BIT_OW/LocalConfig/config.d/PosApplicationPackageName 
/sdcard/West/BIT_OW/LocalConfig/config.d/PosApplicationClassName
```

Below is an example how to set the settings files `PosApplicationPackageName` and `PosApplicationClassName`


```adb
adb shell echo [se.yourapp.package.name] > /sdcard/West/BIT_OW/LocalConfig/config.d/PosApplicationPackageName
```

```adb
adb shell echo [se.yourapp.package.MainActiviy] > /sdcard/West/BIT_OW/LocalConfig/config.d/PosApplicationClassName
```
