# Module paaslibrary

# Migrate PAaS-1 to PAaS-2 

This document is created to do the comparison between PAaS-V1 and PAaS-V2.
Someone that have PAaS1 and want to migrate to PAaS2 they can use this codument to undestand about 'What do they have to change'

## 1. Launch PAaS applications

### How to do in PAaS-V1?

You have to implement a broadcast receiver (https://developer.android.com/reference/android/content/BroadcastReceiver) that should listen for a intent from our Payment Application (PA):

The responsibility for the broadcast receiver is to listen for the Intent with action ```se.westpay.intents.START_APP``` sent by the Payment Application service when the Payment Application Service wants to start the Application. When the Intent is detected in the broadcast receiver the application should start the application main Activity.

Example of an broadcast receiver.
```kotlin
/**
 * StartupReceiver responsible for starting the [Application].
 */
class StartupReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, incomingIntent: Intent) {
        if ("se.westpay.intents.START_APP" === incomingIntent.action) {
            val intent = context.packageManager
                .getLaunchIntentForPackage(APPLICATION_PACKAGE)
            if (intent != null) {
                intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK
                context.startActivity(intent)
            } else {
                _log.write("Failed to start POS Application", LogLevel.Error)
            }
        }
    }
}
```

### How to do in PAaS-V2?

The PAaS application needs to define below action in the intent-filter for the Activity to be started, this way the Payment application will be able to find the PAaS application package to be started. 

```xml
<action android:name="se.westpay.paaslib.SIGNATURE" /
```

Example of an Activity with intent-filter.

```xml
<activity
            android:name=".MainActivity"
            android:exported="true"
            android:label="@string/app_name"
            android:theme="@style/Theme.OnlineApiClient.NoActionBar">
            <intent-filter>
                <action android:name="se.westpay.paaslib.SIGNATURE" />
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
```

### What you have to change?

- The terminal user (merchant) will not be able to manually start any applications.

	(Payment application is responsible for starting the PAaS application)

	**This is valid for both PAaS 1 and PAaS 2**

- The communication mechanism between the PA and your PAaS application is fully different in PAaS V1 and PAaS V2.

    **PAaS 1**

    A broadcast receiver will be used in all communication between the PA and your App.
    (Your PAaS application is responsible to start activities)


    **PAaS 2**

    The Activity Result API will be used  for communication between the PA and your App.
    (PA is responsible to start PAaS application activities)

    The Activity Result API, introduced in AndroidX Activity library, is a modern approach to handling activity results in Android applications. It simplifies the process of starting activities for which you expect a result.
	https://developer.android.com/training/basics/intents/result

___

## 2. Initialize

### How to do in PAaS-V1?

**Step 1**
	
It is very likely that the PAaS library needs to be accessible in different contexts.
One solution to this is to extend the Android Application class [Application](https://developer.android.com/reference/android/app/Application)
and create an instance of the CarbonTerminal PAaS library class in the extended Application class.

Below is an example of this.

```kotlin
class MyApplication : Application() {
	
	companion object {
		lateinit var paasAppLib : CarbonTerminal
	}
	
	override fun onCreate() {
		super.onCreate()
		paasAppLib = CarbonTerminal()
	}
}
```
	
**Step 2**
	
Before start to use the PAaS library functions, the broadcast receiver in library needs to be instantiated, this is done by using the PAaS library function register

```kotlin
/**    
 * Registers the payment terminal, which involves creating resources needed by the terminal API. 
 * @param context android.content.Context.
 * @throws IllegalArgumentException if context is null.
*/
public void register(Context context) {
```
	
**Step 3**
	
After a successful register call, the Payment Application service need to be setup and ready to be able to handle transaction requests from the PAaS application.

This is done by performing the initialize call.

```kotlin
/**
 * Initialises the payment terminal. Before the payment terminal can be used to process
 * transactions, it has to be initialised. The initialisation process includes contacting the
 * payment processor and downloading the current terminal settings.
 * <p/>
 * This method returns immediately but the initialisation result is returned in the response
 * callback. The initialisation takes a little time, from a few seconds to a couple of minutes,
 * depending on network availability and if there are new settings or updates to process.
 * <p/>
 * The initialisation is done in the background. The payment application will not take over
 * the screen during this time.
 *
 * @param settings     The settings for the payment terminal.
 * @param response     A callback that will be called with the result of the initialisation.
 * @param notification Optional. A callback that will be called for different events.
 * @return <code>true</code> if the request was sent successfully, otherwise <code>false</code>.
 * Note that this does not indicate the success or failure of the initialisation.
 * If no <code>InitialisationResponseHandler</code> is provided the method will return false.
 */
boolean initialise(TerminalSettings settings,
                   InitialisationResponseHandler response,
                   NotificationHandler notification);
```

The 'initialise' function will not result in the Payment Application service taking over the display.
So bringing the PAaS application to front of the Activity back stack is not needed when performing the *initialise* call.

When performing the initialise call, the Payment Application service will perform a number of network related steps in the background that might take some time.

1. The first step the PA will do is to download and install configuration information if required.
2. The second step is to perform a logon to the authorization host.

The PA will not be ready to accept payment requests before above two steps is successfully completed.
	
**Regarding the arguments in the *initialise* function.**
	
- The first argument is TerminalSettings, here the terminal id and the configuration- and authorization hosts are provided to the Payment Application service.

	|Parameter           |                                 description                                                      |
	|--------------------|--------------------------------------------------------------------------------------------------|
	| Terminal ID        | A unique ID for each merchant provided by Westpay after the completion of a onboarding process	|
	| Authorization host | The adress to Westpays transaction gateway 														|
	| Configuration host | The adress to Westpays configuration server 														|
	
	Please note that the Auth and Config host must be configurable in your App since different addresses is used in test and production environment.
	
	| 	        |Test system     |
	|-----------|----------------------|
	| SPDH		| 185.27.171.42:55144  |
	| PPL 		| 185.27.171.42:55133 |

- The second argument is a InitialisationResponseHandler.
	
	The PAaS application needs to define and implement a InitialisationResponseHandler that handles the response from the initialise call.

- Implementation of a NotificationHandler is optional.

	The NotificationHandler provide notifications during logon to authorization server, performing transaction, etc.
	Important when receiving notifications is that the PAaS application does not bring it self to the front of the Activity back stack,
	since this will disturb the work of the Payment Application service.
		

### How to do in PAaS-V2?

**Step 1**

It is very likely that the PAaS library needs to be accessible in different contexts.
One solution to this is to extend the Android Application class [Application](https://developer.android.com/reference/android/app/Application)
and create an instance of the CarbonTerminal PAaS library class in the extended Application class.

Below is an example of this.
```
class MyApplication : Application() {

    companion object {

        lateinit var paasAppLib : CarbonTerminal

    }

    override fun onCreate() {

        super.onCreate()

        paasAppLib = CarbonTerminal()

    }

}
```

**Step 2**

Before start to use the PAaS library functions, the PAaS library payment service message handler needs to be instantiated, this is done by using the PAaS library function register

```kotlin
/**
 * Registers the payment terminal, which involves creating resources needed by the terminal API.
 *
 * @param context android.content.Context
 * @param response Handler that get called when a connection to the payment service has been completed
 * @return Boolean - True successful operation, false otherwise.
 */

fun register(context: Context?, response: RegisterResponseHandler? = null) : Boolean
```

**Step 3**

After a successful register call, the Payment Application service need to be setup and ready to be able to handle transaction requests from the PAaS application.

This is done by performing the initialize call.

```kotlin
/**
 * Initialises the payment terminal. Before the payment terminal can be used to process
 * transactions, it has to be initialised. The initialisation process includes contacting the
 * payment processor and downloading the current terminal settings.
 *
 * This method returns immediately but the initialisation result is returned in the response
 * callback. The initialisation takes a little time, from a few seconds to a couple of minutes,
 * depending on network availability and if there are new settings or updates to process.
 *
 *
 * The initialisation is done in the background. The payment application will not take over
 * the screen during this time.
 *
 * @param settings     The settings for the payment terminal.
 * @param response     A callback that will be called with the result of the initialisation.
 * @param notification Optional. A callback that will be called for different events.
 * @return `true` if the request was sent successfully, otherwise `false`.
 * Note that this does not indicate the success or failure of the initialisation.
 * If no `InitialisationResponseHandler` is provided the method will return false.
 */

fun initialise(
    settings: TerminalSettings,
    response: InitialisationResponseHandler,
    notification: NotificationHandler?
): Boolean
```

The 'initialise' function will not result in the Payment Application service taking over the display.
So bringing the PAaS application to front of the Activity back stack is not needed when performing the *initialise* call.
When performing the initialise call, the Payment Application service will perform a number of network related steps in the background that might take some time.

1. The first step the PA will do is to download and install configuration information if required.
2. The second step is to perform a logon to the authorization host.

The PA will not be ready to accept payment requests before above two steps is successfully completed.

**Regarding the arguments in the *initialise* function.**

- The first argument is TerminalSettings, here the terminal id and the configuration- and authorization hosts are provided to the Payment Application service.

	|Parameter           |                                 description                                                      |
	|--------------------|--------------------------------------------------------------------------------------------------|
	| Terminal ID        | A unique ID for each merchant provided by Westpay after the completion of a onboarding process	|
	| Authorization host | The adress to Westpays transaction gateway 														|
	| Configuration host | The adress to Westpays configuration server 														|
	
	Please note that the Auth and Config host must be configurable in your App since different addresses is used in test and production environment.
	
	| 	        |Test system     |
	|-----------|----------------------|
	| SPDH		| 185.27.171.42:55144 |
	| PPL 		| 185.27.171.42:55133 |

- The second argument is a InitialisationResponseHandler.
	
	The PAaS application needs to define and implement a InitialisationResponseHandler that handles the response from the initialise call.

- Implementation of a NotificationHandler is optional.

	The NotificationHandler provide notifications during logon to authorization server, performing transaction, etc.
	Important when receiving notifications is that the PAaS application does not bring it self to the front of the Activity back stack,
	since this will disturb the work of the Payment Application service.

### What you have to change?

- Step 1 remains consistent across both PAaS V1 and PAaS V2.

- Step 2
Added a new additional optional parameter 'response: RegisterResponseHandler? = null' to get a callback trigger when a connection to the payment service has been completed.

```kotlin
interface RegisterResponseHandler {
    /**
     * This method is called from the PAaS application library after a bound to the payment application
     * service has been done.
     *
     * @param success The result of the registration.
     */
    fun onRegisterCompleted(success: Boolean)
}
```

- Step 2 remains consistent across both PAaS V1 and PAaS V2.

___

## 3. Prerequisites for perform transactions.

### In PAaS-V1?

- The only prerequisite is that you have performed a successful initialization process.

### In PAaS-V2?

1. Performed a successful initialization process.
2. [ActivityResultLauncher] needs to be defined to handle responses.

**How to define [ActivityResultLauncher]?**

- First a [ActivityResultLauncher](https://developer.android.com/reference/androidx/activity/r\esult/ActivityResultLauncher) needs to be defined.
```kotlin
private lateinit var _transactionResultLauncher: ActivityResultLauncher<Intent>
```

- To be able to handle the result from a transaction a [ActivityResultContracts](https://developer.android.com/reference/androidx/activity/result/contract/ActivityResultContracts)
needs to be registered using the
[registerForActivityResult](https://developer.android.com/reference/androidx/activity/result/ActivityResultCaller#registerForActivityResult(androidx.activity.result.contract.ActivityResultContract%3CI,O%3E,androidx.activity.result.ActivityResultCallback%3CO%3E))
call. The [TransactionResponse] can be obtained by using the [PaymentTerminal.createTransactionResponseFromIntent] call.

```kotlin
_transactionResultLauncher =

  registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->

        if (result.resultCode == Activity.RESULT_OK) {

            val paasApp = ((requireActivity() as MainActivity).application) as PaasApplication

            val response: TransactionResponse = paasApp.getData().createTransactionResponseFromIntent(result.data)

        }

  }
```

### What you have to change?

- [ActivityResultLauncher] needs to be defined to handle responses.

___

## 4. Basic payment (Purchase request)

### How to do in PAaS-V1?

**Step 1** Create a purchase request


| 	Class        |    Parameters           |
|--------------------|-------------------------|
| PurchaseRequest()	 | currencyId, totalAmount |

**Step 2** Send a purchase request and Wait for the result

After a successful initialise call, one can start to perform transactions. A payment transaction is performed by the **doTransaction** function.

```kotlin
/**
 * Performs a transaction. A transaction request is passed to the payment application which will
 * process the transaction. At the end of the transaction, regardless of outcome, the result
 * is passed back to the POS application using the response callback.
 * 
 *   The payment application will take over the screen during the transaction. At the end of
 *   the transaction, when the response callback is called, the POS application has to start
 *   the appropriate activity to take the screen back.
 * 
 * It is very important that the POS application remains inactive during a transaction. If
 * the payment application loses focus during a transaction, the transaction will be aborted.
 * The API will refuse to process new request while there is an active transaction.
 *
 * @param transaction The details of the transaction.
 * @param response    A callback that will be called with the result of the transaction.
 * @param cardCheck   Optional.
 * @return true if the request was sent successfully, otherwise false. 
 * Note that this does not indicate the success or failure of the transaction.
 * If no TransactionResponseHandler is provided the method will return false.
 */

 boolean doTransaction(TransactionRequest transaction,
                        TransactionResponseHandler response,
                        CardVerificationHandler cardCheck);
```

When calling the doTransaction function the Payment Application service will bring it self to the front of the Activity back stack, thus take over the display. This means that the PAaS application should not bring it self to the Activity back stack until it receives the response in the TransactionResponseHandler callback.

The second argument to the doTransaction function is a TransactionResponseHandler. The PAaS application needs to define and implement a TransactionResponseHandler that handles the response from the doTransaction call.

Implement CardVerificationHandler is optional. The CardVerificationHandler provide the PAaS application with information about e.g. a loyalty card has been detected.


### How to do in PAaS-V2?

**Step 1** Create a purchase request

When it's time to perform the transaction a [Intent](https://developer.android.com/reference/android/content/Intent)
for the transaction needs to be created.
This can be done by using the method [PaymentTerminal.createIntentForTransaction] and provide a PurchaseRequest object
as argument.

```kotlin
val purchaseRequest = PurchaseRequest(currencyId = Constants.CURRENCY_ID_NUMBER_DEFAULT,

                                        totalAmount = 10000,

                                        saleId = "1",

                                        loyaltyApplications =  emptyArray(),

                                        paymentMethod = "",

                                        cashBackAmount = 0,

                                        tipAmount = 0,

                                        maximumTipAmount = 0,

                                        maximumTipPercent = 100,

                                        allowSkipTip = SkipTipOptions.NO)

  purchaseRequest.setDisabledFeatures(arrayOf<PaymentFeatures>())


  val paasApp = ((requireActivity() as MainActivity).application) as PaasApplication

  val intent: Intent = app.getData().createIntentForTransaction(purchaseRequest)
```

**Step 2** Send a purchase request and Wait for the result

Then by using the [Intent](https://developer.android.com/reference/android/content/Intent)
it's possible to launch the payment application and wait for the result callback to be called.

```kotlin
_transactionResultLauncher.launch(intent)
```

The following lambda function will be called once received the response from Payment Application.

```kotlin
_transactionResultLauncher =

  registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->

        if (result.resultCode == Activity.RESULT_OK) {

            val paasApp = ((requireActivity() as MainActivity).application) as PaasApplication

            val response: TransactionResponse = paasApp.getData().createTransactionResponseFromIntent(result.data)

        }

  }
```

### What you have to change?

The transaction request and response API definitions are different for PAaS 1 and PAaS 2.
(Your application should be refactored as per the above 'How to do in PAaS-V2' section to request transactions and receive transaction responses when you migrate PAaS V1 to PAaS V2.)

___

## 5. Print transaction receipt

### How to do in PAaS-V1 and PAaS-V2?

After a completed **doTransaction** a receipt should be printed.

A receipt should include merchant information, date of the payment and details of the payment. The information concerning the details of the payment depends on the type of payment method used for the payment.

If a payment card has been used for the payment, below information should at least be present on the receipt.

- Reference number
- Verification and authorisation method used
- Card name
- If contactless or chip card was used
- Denial reason if declined payment
- EMV data, as AID, TVR and TSI

If an alternative payment has been used, below information should at least be available on the receipt.

- Reference number
- Payment method

To print a receipt in a PAaS application start by calling the function **startPrintJob**.

**In PAaS-V1**
```kotlin
/**
 * Starts a new printer job.
 *
 * @return A printer job instance, or null if a printer job cannot be started at this moment.
 */
 PrintJob startPrintJob();
```

**In PAaS-V2**

```kotlin
/**
 * Starts a new printer job.
 *
 * @return A printer job instance, or null if a printer job cannot be started at this moment.
 */
fun startPrintJob(context: Context): PrintJob
```

The function returns a PrintJob that the PAaS application use to print a receipt and wait for the printing to finish. The format of the receipt supported by the PrintJob are text and bitmap image.

Below is the function to print a text receipt.

```kotlin
/**
 * Prints one line of text. Text that does not fit on the line is truncated.
 *
 * @param left Text that should be left-aligned.
 * @param center Text that should be center-aligned.
 * @param right Text that should be right-aligned.
 * @param monospace True if the text should be printed with a monospace font. False
 *                  if the text should be printed with a variable-width font.
 * @param bold True if the text should be printed in bold-face.
 */
 boolean printTextLine(String left, String center, String right, boolean monospace, boolean bold);
```

Below is the function to print a bitmap image receipt.

```kotlin
/**
 * Prints a bitmap.
 *
 * @param image A bitmap to print.
 * @return True if successful, otherwise false.
 */
 boolean printImage(Bitmap image);
```

Below is an example of print a bitmap image receipt.

```kotlin
Button printImageButton = findViewById(R.id.printImageButton);
        printImageButton.setOnClickListener( new View.OnClickListener() {
            @Override
            public void onClick(View v) {
            try {
                new Thread(new Runnable() {
                    public void run() {
                        Bitmap image = BitmapFactory.decodeResource(getResources(), R.drawable.small);
                        PosApplication posapp = (PosApplication) getApplication();
						
						
						// startPrintJob function signature is different in PAaS-V1 and PAaS-V2
						// In PAaS-1
                        PrintJob printJob = posapp.getData().startPrintJob();
						// In PAaS-2
                        PrintJob printJob = posapp.getData().startPrintJob(<Context>);
						
                        try {
                            if (!printJob.printImage(image)) {
                                Log.e(TAG, "Print image failed!");
                            }
                        } catch(Exception e) {
                            Log.e(TAG, e.getMessage());
                        }  finally {
                            PrinterStatus printerStatus = printJob.finish();
                        }
                    }
                }).start();
            } catch(Exception e) {
                Log.e(TAG, e.getMessage());
            }
        });
```

### What you have to change?

Remains consistent across both PAaS V1 and PAaS V2.

**startPrintJob** function signature has been changed in PAaS-V2.
(Please check the 'How to do in PAaS-V2' section.)

___

## 6. Payment response


### How to do in PAaS-V1?

A successful payment transaction always return a **TransactionResponse** containing a **PaymentData** object.

```kotlin
public class TransactionResponse extends GenericResponse
{
    ...
    private PaymentData paymentDetails;
    ...
}
```

There are two classes that extend the PaymentData class. It is **CardPaymentData** and **AlternativePaymentData**.

The **CardPaymentData** class is used when a card payment has been performed in the transaction.

The **AlternativePaymentData** class is used when an alternative payment method has been used in the transaction. Like: Swish, Klarna and Vipps

The **CardPaymentData** and **AlternativePaymentData** contains data that should be used for example building a receipt for printing.


### How to do in PAaS-V2?

A successful payment transaction always return a **TransactionResponse** containing a **PaymentData** object.

```kotlin
open class TransactionResponse(error: TransactionError = TransactionError.NONE,
                               errorMessage: String = "",
                               saleId: String = "",
                               transactionId: String = "",
                               terminalId: String = "",
                               terminalIdObscured: String = "",
                               currencyId: Int = 0,
                               totalAmount: Long = 0,
                               merchantReceipt: String = "",
                               cardholderReceipt: String = "",
                               denialReasons: DenialReasons = DenialReasons.NONE,
                               paymentData: PaymentData = CardPaymentData(),
                               transactionTime: Date = Calendar.getInstance().time) : GenericResponse(error === TransactionError.NONE, errorMessage)
{
    ...
    private var _paymentDetails: PaymentData
    ...
	
	/**
     * @return Details about the purchase.
     */
    fun getPaymentDetails(): PaymentData {
        return _paymentDetails
    }
}
```

There are two classes that extend the PaymentData class. It is **CardPaymentData** and **AlternativePaymentData**.

The **CardPaymentData** class is used when a card payment has been performed in the transaction.

The **AlternativePaymentData** class is used when an alternative payment method has been used in the transaction. Like: Swish, Klarna and Vipps

The **CardPaymentData** and **AlternativePaymentData** contains data that should be used for example building a receipt for printing.


### What you have to change?

PAaS-V2 has getter and setter functions to get and set data in the **TransactionResponse** , **CardPaymentData** and **AlternativePaymentData** classes.
Your application should used getter functions to get data from above classes instant of use direct variables.


___

## 7. Maintenance

### How to do in PAaS-V1?

There are two PAaS library functions that are related to maintenance. These are **doMaintenance** and **checkForUpdates**.

```kotlin
/**
 * Open the system menu in the payment terminal. The payment terminal will take over the screen
 * and show its System functions menu. When the user exits the menu, response callback is
 * called and the POS application should start the appropriate activity to take over.
 *
 * @param response A callback that will be called when the maintenance is completed.
 * @return true if the request was sent successfully, otherwise false. 
 * Note that this does not indicate the success or failure of the maintenance.
 * If no MaintenanceResponseHandler is provided the method will return false.
 */
boolean doMaintenance(MaintenanceResponseHandler response);
```

```kotlin
/**
 * Checks for updates to the payment terminal. Calling this method will start the Application
 * Updater program.
 *
 * NOTE! The Application Updater will restart the terminal when it is finished so the
 * POS application will not regain control after this method is called.
 *
 * @param response Not used, reserved for future use.
 * @return true if the Application Updater was started,
 * otherwise false If no UpdateCheckResponseHandler 
 * is provided the method will return false.
 */
boolean checkForUpdates(UpdateCheckResponseHandler response);
```

The **doMaintenance** function call the maintenance menu in the Payment Application service, which result in the Payment Application service taking over the display.

The PAaS application need to provide a **MaintenanceResponseHandler** as argument to the call. So that when the **MaintenanceResponseHandler** is called the PAaS application can take over the display again.

The **checkForUpdates** starts another application called ApplicationUpdater. ApplicationUpdater will check for updates and if there are updates ApplicationUpdater will install them and reboot the terminal.


### How to do in PAaS-V2?

1. Open the system menu in the payment terminal

[ActivityResultLauncher] needs to be defined to open PA system menu.

*How to define [ActivityResultLauncher]?*

- First a [ActivityResultLauncher](https://developer.android.com/reference/androidx/activity/r\esult/ActivityResultLauncher) needs to be defined.

```kotlin
private lateinit var _maintenanceResultLauncher: ActivityResultLauncher<Intent>
``` 

- To be able to handle the result from a transaction a [ActivityResultContracts](https://developer.android.com/reference/androidx/activity/result/contract/ActivityResultContracts) needs to be registered using the [registerForActivityResult](https://developer.android.com/reference/androidx/activity/result/ActivityResultCaller#registerForActivityResult(androidx.activity.result.contract.ActivityResultContract%3CI,O%3E,androidx.activity.result.ActivityResultCallback%3CO%3E))
call.

```kotlin
_maintenanceResultLauncher = registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->
            when (result.resultCode) {
                Activity.RESULT_OK -> {
                    _log.write("Received response result: ok", LogLevel.Info)
                }
                Activity.RESULT_CANCELED -> {
                    _log.write("Received response result: canceled", LogLevel.Info)


                }
                else -> {
                    _log.write("Received response result: unknown", LogLevel.Error)
                }
            }
        }
```

-  By using the [Intent](https://developer.android.com/reference/android/content/Intent)
it's possible to launch the payment application system menu and wait for the result callback to be called.

```kotlin
try {

            val paasApp = (requireActivity().applicationContext) as PAaSApplication

            val intent = paasApp.getData().createIntentForOpenMenu(emptyArray())

                intent?.let { intentNotNull ->

                    _maintenanceResultLauncher.launch(intentNotNull)

                } ?: _log.error("Failed to launch maintenance menu")

                

        } catch (e: Exception) {

            Logger.write("$_classTag Exception: " + e.message, LogLevel.Error)

        }
```

2. checkForUpdates

```kotlin
    /**
     * Checks for updates to the payment terminal. Calling this method will start the Application
     * Updater program.
     *
     * NOTE! The Application Updater will restart the terminal when it is finished so the
     * POS application will not regain control after this method is called.
     *
     * @return `true` if the Application Updater was started,
     * otherwise `false.`.
     */
    fun checkForUpdates(context: Activity): Boolean
```

The **checkForUpdates** starts another application called ApplicationUpdater. ApplicationUpdater will check for updates and if there are updates ApplicationUpdater will install them and reboot the terminal.


### What you have to change?

1. Open the system menu in the payment terminal
Your application should be refactored as per the above 'How to do in PAaS-V2' section to open the system menu in the payment terminal.
(**doMaintenance** function is not available in PAaS-V2)

2. checkForUpdates

**checkForUpdates** function signature has been changed in PAaS-V2.
(Please check the 'How to do in PAaS-V2' section.)


|Best practice       |
|--------------------|
|To further streamline the process we recommend that you integrate the Access API to create the update configuration used by ApplicationUpdater so that you from your solution can first create the configuration and then automatically start the update on the terminal, creating a solution that does not require end-user interaction.|

___
