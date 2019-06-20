## Enable or Disable Calling Feature
If you are Using both API and UI SDK, then it is Already integrated in UI SDK. You can enable or Disable this feature in UI SDK customization by using below code
```swift
CHCustomOptions.enableVoiceVideo = true // TRUE => Enabled , FALSE => Disabled
```

## Outgoing Call Procedure:
If you are not using Channelize UI SDK, to make a outgoing call follow below procedure

### Create a call Object
You have to create a `CHActiveCall` object by calling below method
```swift
/*
Parameters Required
1. user : Type => CHUser, Required => Yes, Description => User with whom you are making Call
2. type : Type => CallScreen, Required => Yes, Description => Type of call, Possible Values => .voice or .video
*/
let callObject = ChVoiceVideo.getCallObject(user: CHUSER_OBJECT, type: TYPE_OF_CALL)
```
### Launch Call UI
After creating call object, call below method to start a outgoing Call
```swift
/*
Parameters Required
1. navigationContoller : Type => UINavigationController, Required => Yes
2. activeCall : Type => CHActiveCall, Required => Yes, Description => call Object Created above
*/
ChVoiceVideo.launchCallViewController(navigationController: UINAVIGATIONCONTROLLER,activeCall:CALL_OBJECT)
```