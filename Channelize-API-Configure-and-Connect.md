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