To migrate to SDKs, follow these procedure

## Remove Old Framework
1. Remove Existing `PrimeMessenger.framework` file from your Project.
2. Clean your project.
3. Remove `import PrimeMessenger` from your code from files where you are using it.
4. Remove old integration code from your project.

## Installing Pods

Open your podFile and Install following pods for Channelize to run. It will install all pods required by Channelize
```swift
pod 'ChannelizeUI'
pod 'ChannelizeAPI'
pod 'Chatto',  :git => 'https://github.com/BigStepTechnologies/Chatto', :branch => 'bigstep/v1.0'
pod 'ChattoAdditions',  :git => 'https://github.com/BigStepTechnologies/Chatto', :branch => 'bigstep/v1.0'
```
**_If You want to use Voice and Video Call Module_ then also Include**
```swift
pod 'ChannelizeVV'
```

## Commands to use Channelize
To import Channelize where you want, use following command

```swift
import Channelize_API
import Channelize
```

## Files Required
Following files are required to work Channelize Properly
1. Channelize-Info.plist
2. CHLocalizable.strings

### Channelize-Info.plist contents

```swift
<key>MAP_API_KEY</key>
<string>GOOGLE_MAP_API_KEY</string>
<key>PUBLIC_KEY</key>
<string>Public_Key_of_APP</string>
<key>GIPHY_API_KEY</key>
<string>GIPHY_ACCOUNT_KEY</string>
<key>AGORA_API_KEY</key>
<string>Agora_Api_Key</string>
```
**Note**
1. Giphy key is required if you want to enable GIF and Sticker Messages
2. Agora Key is required if you want to enable Voice and Video Call Module

### CHLocalizable.strings content

## Configuring and Connecting

### Configure Channelize
To configure Channelize you need to add the following code in `didFinishLaunchingWithOptions` function of your project's `AppDelegate.swift` file

```swift
Channelize.configure()
```

### Login into Channelize Server
```swift
Channelize.main.login(username: email, password: password){(user,error) in
    if error != nil {

    }else{

    }
}
```

### Launching Channelize
Make Sure `Channelize.main.currentUserId() != nil` before Launching Channelize

```swift
if let navigationController = UIApplication.shared.keyWindow?.rootViewController as? UINavigationController{
   CHMain.instance.launchApp(navigationController: navigationController, data: nil)
}
```

### Launching Channelize for Any Specific User
```swift
let userData : [AnyHashable:Any] = [AnyHashable("userId"):USER_ID]
if let navigationController = UIApplication.shared.keyWindow?.rootViewController as? UINavigationController{
   CHMain.instance.launchApp(navigationController: navigationController, data: userData)
}
```

## Setting User Online and Offline

### Setting User Offline
```swift
Channelize.setUserOffline(completion: {(status,error) in
        
})
```

### Setting User Online
```swift
Channelize.setUserOnline(completion: {(status,error) in
        
})
```

## Logout from Channelize
```swift
Channelize.main.logout()
```
