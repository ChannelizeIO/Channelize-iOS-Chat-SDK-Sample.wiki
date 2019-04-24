# Configuring and Connecting to Channelize

### Configuring Channelize
To configure Channelize you need to add the following code in `didFinishLaunchingWithOptions` function of your project's `AppDelegate.swift` file 
 
```swift
Channelize.configure()
```
### Login to Channelize Server
You need to **Login** into Channelize server before using APIs. To login add following code in your app(most preferred on login button action in your app)

```swift
Channelize.main.login(username: email, password: password){(user,error) in 
   guard error == nil else {
       return }
  //Use User details here
```

### Connecting User to Channelize Server 

Connect user to get various event delegate calls(Please connect only logged users)

```swift
Channelize.connect()
``` 

### Disconnecting User from Channelize Server

Disconnect a user from Channelize server to stop receiving further notifications, messages and event notifications 

```swift
Channelize.disconnect()
```

### Logout From Channelize Server

To logout from Channelize server, please add following code, where you want user to logout

```swift
Channelize.main.logout()
```

### Push Notification Settings
To receive Push Notification in your app, you have to register a token to Channelize server. Configure firebase in your app and register the token

#### Registering FCM Token
To register fcm token, call following API Code.You can also update the token through this API Call
```swift
Channelize.updateToken(token: TOKEN_STRING)
```
### Deleting FCM Token
To delete a token w.r.t a user, make following API Call
```swift
Channelize.deleteToken()
```