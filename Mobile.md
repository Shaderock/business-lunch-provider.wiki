# Tech Stack
* _Android_ - OS
* _Kotlin_ - Language
* _Jetpack Compose_ - UI Building Framework
* _Material_ - UI Design Framework
* _Hilt_ - DI Framework
* _Retrofit/OkHttp3_ - Network communication
# Features and Functionalities
Mobile application (BLP Mini) is supposed to be a mini web version for employees. It has a core part of features which web application provides.
## Architecture
### Data UI Domain
BLP Mini uses Data-UI-Domain architecture described in [Android App Architecture guide](https://developer.android.com/topic/architecture). In short:
* The role of the UI layer (or presentation layer) is to display the application data on the screen.
* The data layer of an app contains the business logic 
* The domain layer is an optional layer that sits between the UI and data layers. The domain layer is responsible for encapsulating complex business logic, or simple business logic that is reused by multiple ViewModels
[BLP Mini Data Layer](https://github.com/Shaderock/business-lunch-provider/tree/master/android/BLPMini/data)
[BLP Mini Domain Layer](https://github.com/Shaderock/business-lunch-provider/tree/master/android/BLPMini/domain)
[BLP Mini Presentation Layer](https://github.com/Shaderock/business-lunch-provider/tree/master/android/BLPMini/app)
### MVVM
BLP Mini uses Model-View-ViewModel pattern.
* Its principal advantage is that it caches state and persists it through configuration changes. This means that your UI doesn’t have to fetch data again when navigating between activities, or following configuration changes, such as when rotating the screen.
## Done features
### Login Feature
When users opens the application for the first time, a login screen will appear with a prompt to enter email and password. When pressing "login" button, a request is sent to the backend to acquire a JWT token which will be saved locally on phone. After this authentication process, authorization starts which sends another request to the backend to check whether user has Employee role or not.

If application is closed and then reopened, login screen will automatically start with authorization process and proceed to the main screen in case of success.
## In progress features
### Profile Feature
User's data is requested from the backend in order to fill and display Profile Data. The UI for Profile displaying is done. UI and business logic for changing data is yet to be developed.
### Food Feature
UI for displaying available suppliers and filtering them is partially done. More UI and business logic to go.
## To Do features
### Orders Feature
It should be possible to check order history and confirm/decline an order from Orders screen. UI and business logic to go.
### Search Feature
It should be possible to search for suppliers, categories and options.
### Notifications Feature
It should be possible to receive important notifications.
# Authentication
Token is cached via SharedPreferences class which allows to use it on the next startup instead of logging once again.
In case of an http unauthorized 401 exception, user is navigated to login screen and token gets removed.
# Network
Application requires Internet connectivity. It automatically detects whether Internet is provided or not and blocks current screen with an alert.
The following endpoints are being used for now (by Retrofit): 
* /api/login
* /api/profile/details
* /api/profile

These are requested by Data Layer Sources
* [TokenNetworkSource.kt](https://github.com/Shaderock/business-lunch-provider/blob/master/android/BLPMini/data/src/main/java/com/shaderock/lunch/blpmini/data/datasource/network/token/TokenNetworkSource.kt)
* [UserDetailsNetworkSource.kt](https://github.com/Shaderock/business-lunch-provider/blob/master/android/BLPMini/data/src/main/java/com/shaderock/lunch/blpmini/data/datasource/network/user/UserDetailsNetworkSource.kt)
* [UserNetworkSource.kt](https://github.com/Shaderock/business-lunch-provider/blob/master/android/BLPMini/data/src/main/java/com/shaderock/lunch/blpmini/data/datasource/network/user/UserNetworkSource.kt)
# Caching
The only data that is cached is JWT token after succeccful authorization. In order to save any model in cache, [SharedPreferencesSource.kt](https://github.com/Shaderock/business-lunch-provider/blob/master/android/BLPMini/data/src/main/java/com/shaderock/lunch/blpmini/data/datasource/disk/SharedPreferencesSource.kt) is used. [TokenDiskSource.kt](https://github.com/Shaderock/business-lunch-provider/blob/master/android/BLPMini/data/src/main/java/com/shaderock/lunch/blpmini/data/datasource/disk/auth/TokenDiskSource.kt) extends it and uses set(value) method to cache a token. To retrieve a token get() is used. 

All other models are requested on demand and are not cached but saved in memory (until restart).
# UI