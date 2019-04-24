# Channelize-API SDK

The following documentation is built to help you with integration of our iOS API SDK into your project.

## Contents
1. [Dependencies](#dependencies)
2. [Pod Installation](#pod-installation)
3. [Required Files](#required-files)
4. [App Permission](#app-permission)
5. [Using SDK Method and Properties](#using-sdk-method-and-properties)
6. [Configuring and Connecting](#configuring-and-connecting)
7. [API references](#aPI-references)
8. [Real Time Updates](#real-time-updates) 

## Dependencies
**Requirements** Before we begin, please do make sure that

1. Your application is built on iOS 9.0 or above.
2. Since Channelize SDK as of now only supports Version 9.0 or higher.
3. You have Xcode 9.4.1 or later as your IDE to install and run Channelize SDK on iOS.
4. Swift 4 / 4.1 / 4.2

## Pod Installation

If you've never used CocoaPods for a Xcode project, open a terminal window, move to your project directory, and then create a Podfile by running the following command.
```xml
pod init
```
Add the following lines to the Podfile.
```xml
platform :ios, '9.0'

target 'YourProject' do
  use_frameworks!
  pod 'ChannelizeAPI'
end
```
And then install the Channelize API framework through CocoaPods.
```xml
pod install
```

If you are already using CocoaPods then add the following pod
```xml
pod 'ChannelizeAPI'
```

## Required Files
You need create an .plist file with name as "Channelize-Info.plist" and place following keys 

```xml
<key>PUBLIC_KEY</key>
<string>xxxx PublicKey xxxx</string>
<key>API_URL</key>
<string>xxxx API URL xxxxx </string>
<key>MQTT_URL</key>
<string>xxxxxxx MQTT URL xxxxxx</string>
```

## App Permission
Make sure following app permissions are in your app info.plist file
```xml
<key>NSAppTransportSecurity</key>
  <dict>
  	<key>NSAllowsArbitraryLoads</key>
  	<true/>
  </dict>
```

## Using SDK Method and Properties

**Note: Where ever you want to use Channelize, please import following
```swift
import Channelize_API
```

## Configuring and Connecting

## Configuring Channelize
- To configure Channelize you need to add the following code in `didFinishLaunchingWithOptions` function of your project's `AppDelegate.swift` file 
 
```swift
Channelize.configure()
```
## Login to Channelize Server
- You need to **Login** into Channelize server before using APIs. To login add following code in your app(most preferred on login button action in your app)
```swift
Channelize.main.login(username: email, password: password){(user,error) in 
   guard error == nil else {
       return }
  //Use User details here
```
## Connecting User to Channelize Server 
- Connect user to get various event delegate calls(Please connect only logged users)
```swift
Channelize.connect()
``` 

## Disconnecting User from Channelize Server
- Disconnect a user from Channelize server to stop receiving further notifications, messages and event notifications 
```swift
Channelize.disconnect()
```

## Logout From Channelize Server
- To logout from Channelize server, please add following code, where you want user to logout
```swift
Channelize.main.logout()
```

## API References

### APIs for Conversations

**Getting Number of Recent Chat Count**
```swift
/*
Params Required
1. QUERY_FILTER :- (QueryBuilder.ConversationCountFilters,Required)
*/

CHService.main.getRecentChatCount(queryFilter: QUERY_FILTER, completion: {(count,error) in
    guard error == nil else{
        return debugPrint(error.debugDescription)
    }
    // DO_YOUR_STUFF_HERE
})
```
**Getting Recent Conversations**
```swift
Params Required
1. QUERY_FILTER :- (QueryBuilder.ConversationFilters,Required)
*/
CHService.main.getChats(queryFilter: QUERY_FILTER, completion: {(conversations,error) in
    guard error == nil else{
        return debugPrint(error.debugDescription)
    }
    // DO_YOUR_STUFF_HERE
})
```


**Get Conversation With a particular user**
- To get conversation with a particular User, make following API request
```swift
CHService.main.getChat(with: USER_ID, completion: {(conversation,error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
})
```
**Get Conversation of conversation id**
- To get conversation with a particular id, make following API request
```swift
CHService.main.getChat(of: CONVERSATION_ID, completion: {(conversation,error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
})
```
**Clearing a Conversation**
- To clear a conversation, make following API request using a conversation object.
```swift
conversation.clear(){(status, error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
}
```

# Conversation Actions

You can perform various actions related to a Conversation like deleting,clearing,adding members, removing members, making a member admin of a group etc. All these action will be performed using a conversation object.

List of Actions you can perform are

**Deleting a Conversation**
```swift
conversation.delete(completion: {(status,error) in 
    if let error = error{
       return print(error.localizedDescription)
    }
    // DO_YOUR_STUFF_HERE
})
```
**Marking All Messages Read**
```swift
conversation.markAllMessagesAsRead()
```

**Getting A conversation Messages**
```swift

```

**Clearing A Conversation**
```swift
conversation.clear(completion: {(status,error) in
                        
})
```
**Deleting A Conversation**
```swift
conversation.delete(completion: {(status,error) in
                        
})
```

**Leaving A Conversation**
```swift
conversation.leave(completion: {(status,error) in
    guard error == nil else {
        return
    }  
})
```
**Changing A Conversation Title**
```swift
conversation.changeTitle(title: title!, completion: {(chat,error) in
    guard error == nil else {
        return print(error?.localizedDescription)
    }
    // DO_YOUR_STUFF_HERE
})
```

**Removing Members from A Group Conversation**
```swift
conversation.removeMembers(userIds: [user.id], completion: {(status,error) in
    if(status){
        // Member Removed
    }else{
        // Operation Failed
    }
})
```

**Making A Member admin of a group Conversation**
```swift
conversation.makeAdmin(userIds: USER_ID_OF_MEMBER, completion: {(status,error) in
    if(status){
        // Operation Successful
    }else{
        // Operation Failed
    }
})
```

**Adding Members to a group Conversation**
```swift
conversation.addMembers(userIds: [USER_IDS_OF_MEMBER], completion: {(status,error) in
    if(status){
        // Members Added
    }else{
        // Operation Failed
    }
})
```

**Getting Message Count of A Conversation**

#### Through conversation Object
```swift
conversation.getMessageCount(completion: {(count,error) in
    guard error == nil else {
        return debugPrint(error.debugDescription)
    }
    // DO_YOUR_STUFF_HERE
    
})
```
#### Through Direct API Call
```swift
/* Params Required :- 
1.CHAT_ID(String,Required)
2.QUERY_FILTER_OBJECT(QueryBuilder.ConversationMessageCountFilters,required)*/

CHService.main.getMessageCount(queryFilter: QUERY_FILTER_OBJECT, chatId: CHAT_ID, completion: {[weak self]
    (count,error) in
    // DO_YOUR_STUFF_HERE 
})
```

**Getting Messages of A Conversation**
##### Using conversation Object
```swift
/*Params Required
1. QUERY_FILTER_OBJECT :- (QueryBuilder.ConversationMessagesFilter,Required)
*/
conversation.getMessages(queryFilter: QUERY_FILTER, completion: {(messages,error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // DO_YOUR_STUFF_HERE    
})
```
##### Using Direct API Call
```swift
/*
Params Required
1. QUERY_FILTER_OBJECT :- (QueryBuilder.ConversationMessagesFilter,Required)
2. CHAT_ID :- (String,Required)
*/
CHService.main.getMessages(queryFilter: QUERY_FILTER_OBJECT, chatId: CHAT_ID, completion: {(messages,error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // DO_YOUR_STUFF_HERE
})
```

### Groups APIs
**Get total Number of groups Count**
- To get total number of groups, make following API request
```swift
CHService.main.getGroupsCount(params:[String:Any],completion: {(groupsCount) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
})
```

**Get List of Groups**
- To get list of groups, make following API request
```swift
//limit: Numbers of groups list in one call
//offset: Starting index for groups list call
CHService.main.getGroups(params:[String:Any], completion: {(conversations,error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
})
```
**Creating Groups**
- `CHConversation` objects are created by calling `createGroup(title:memberIds:imageData:completion)` using `CHService` class. 
- To create a groups, create following API request
Fields are:
- `title`:(String,Required) -> Title of the group
- `memberIds`:(Array,Required) -> Groups Members Ids
- `imageData`: (Data,Optional) -> Image Data for Group Profile Image
- `completion`:(Required, ChatData): Completion handler which return the created object of CHConversation & error if the request failed.

```swift
CHService.main.createGroup(title: GROUP_TITLE, memberIds: [MEMBERS_IDS], imageData: IMAGE_DATA, completion: {(conversation,error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
})
```

**Leave a group**
- To leave a group, make following API request using conversation object of that group.
```swift
conversation.leave(){(status, error) in
    guard error == nil else {    // Error.
        return
    }
}
```
**Add Member to a group**
- To add a member to the Group make following API request using conversation object of that group.
```swift
conversation.addMembers(userIds: [USER_IDS]){(conversation, error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
}
```
**Remove Member from the Group**
- To remove members from the group, make following API request using conversation object of that group.
```swift
conversation.removeMembers(userIds: [USER_IDS]){(conversation, error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
}
```
**Make a member Admin of the Group**
- To make members admin of the group, make following API request using conversation object of that group.
```swift
conversation.makeAdmin(userId: USER_ID){(status, error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
}
```
**Updating a group Title**
- To update title of the group, make following API request using conversation object of that group.
```swift
conversation.changeTitle(title: TITLE_NAME){(conversation, error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
}
```

**Updating Group Profile Photo**
- To update a group profile photo, make following API request using conversation object of that group.
```swift
conversation.updateProfileImage(data: IMAGE_DATA){(conversation, error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
}
```

### Messages

**Get the list of messages for a conversation** 

  - For getting the total number of messages  - 

   ```swift
    conversation.getMessageCount() {(count, error) in   
        if let error = error {
            return print(error.localizedDescription)
        }
        //Do your stuff here  
     }
  ```

  - Using the `getMessages(limit:Int?, offset:Int?, completion:completion)` call you can retrieve the list of messages which provide an array of `CHMessage` type objects.

  ```swift
    conversation.getMessages(limit: DEFAULT_LIMIT, offset: OFFSET) {(messages, error) in  
        if let error = error {
            return print(error.localizedDescription)
        }    
        //Do your stuff here
     }
  ```

**Remove messages** 

  - Using the `deleteMessages(messageIds:[String], completion: completion)` call you can delete messages using their ID's.

  ```swift
    conversation.deleteMessages(messageIds:[MESSAGE_ID'S]){(status, error) in   
        if let error = error {
            return print(error.localizedDescription)
        }
        //Do your stuff here    
     }
  ```

**Mark messages as read** 

  - Using the `markAllMessagesAsRead()` call you can delete messages using their ID's.

  ```swift
    conversation.markAllMessagesAsRead()
  ```

**Mark a message as read** 

  - Using the `markAsRead()` call you can mark a message read
  ```swift
    message.markAsRead()
  ```

**Sending Messages**

  - For Normal Messages `CHMessage` objects are created by calling `sendMessage(text:data:fileUrl:type:completion)` using conversation object. The fields are as follows:
      - _text (Optional, String?)_: text message as String. Add this if you are sending a text message.
      - _data (Optional, Data?)_: file as Data if you sending audio,image or video file as Data.
      - _fileUrl (Optional, URL?)_: url of the file you are trying to send.
      - _type (Required, CHMessageType)_: attachment type of the message. Choose from the enum.
      - _completion (Required, MessageResult)_: Completion handler which return the created object of CHMessage & error if the request failed.

  ```swift
    conversation.sendMessage(text: MESSAGE_TEXT, data: FILE_DATA, fileUrl: FILE_URL, type:ATTACHMENT_TYPE){
       (message, error) in
       guard error == nil else {    // Error.
          return
       }
    }

  ```

  - For Quoted Message `CHMessage` objects are created by calling `sendQuotedMessage(text:quotedMessage:completion)` using conversation object. The fields are as follows:
      - _text (Required, String)_: text message as String.
      - _quotedMessage (Required, [String])_: An instance of the message that is being quoted.
      - _completion (Required, MessageResult)_: Completion handler which return the created object of CHMessage & error if the request failed.

  ```swift
    conversation.sendQuotedMessage(text: MESSAGE_TEXT, quotedMessage: QUOTED_MESSAGE){(message, error) in
       guard error == nil else {    // Error.
          return
       }
    }

  ```
**Forwarding a message**
To forward a message, following parameters are required
- messageIds -> Array of string containing message ids to be forwarded
- chatIds -> Array of string containing conversations ids
- userIds -> Array of string containing ids of users to whom message to be forwared
- ownerId -> Current user id

```swift
let params:[String:Any] = [
    "messageIds" : messageIds,
    "chatIds"    : selectedChatIds,
    "userIds"    : selectedUserIds,
    "ownerId"    : Channelize.main.currentUserId()!
]
CHService.main.forwardMessage(params: params, completion: {[weak self] (status) in
    if(status){
    } else {
    }
})
```
### Users

**Retrieve a list of all or certain users**

  - For getting the total number of user you can request the following call - 
   ```swift
    CHService.main.getUserCount(params:[String:Any]) {(count, error) in    
        if let error = error {
            return print(error.localizedDescription)
        }    
        //Do your stuff here
     }
  ```

  - You can also retrieve a list of group conversations in Channelize application by requesting the following call.

  ```swift
  @Params Required
  -> As a [String:Any] object containing all filters you want to apply
    CHService.main.getUsers(limit: defaultLimit, offset: offset){(users, error) in
        if let error = error {
            return print(error.localizedDescription)
        }    
        //Do your stuff here
     }
  ```

**Retrieve a list of all or certain online users**

  - You can also retrieve a list of group conversations in Channelize application by requesting the following call.
  @Params Required
  -> As a [String:Any] object containing all filters you want to apply
  ```swift
    CHService.main.getOnlineUsers {(onlineUsers, error) in 
        if let error = error {
            return print(error.localizedDescription)
        }    
        //Do your stuff here
     }
  ```

**Retrieve a user using `user id`**

  - You can also retrieve a user using it's `user_id` in Channelize application by requesting the following call.
  ```swift
    CHService.main.getUser(with: USER_ID) {(user, error) in
        if let error = error {
            return print(error.localizedDescription)
        }    
        //Do your stuff here
     }
  ```


**Retrieve a list of all or certain blocked users in an application**

  - You can also retrieve a list of all blocked users in Channelize application by requesting the following call. The method returns a list of User objects which contain information about blocked users.
  @Params Required
  -> As a [String:Any] object containing all filters you want to apply
  ```swift
    CHService.main.getBlockedUsers(params:[String:Any]){ (users, error) in
       guard error == nil else {    // Error.
          return
       }
    }
  ```

**Blocking/Unblocking**

  - User’s have the ability to block/unblcok other users, allowing them to have a sense of privacy and security around the kinds of people that they interact with. If User A blocks User B:

      - User B can not create a conversation with User A & vice versa.
      - User B can not send messages to User A & vice versa, if a conversation already exists between the two. 
      - Note that these rules do not apply to Group Conversations

  ```swift
    CHService.main.blockUser(userId: USER_ID){ (status, error) in
       guard error == nil else {    // Error.
          return
       }
       if status {
            // Successfully Blocked 
       }
    }
  ```

  - To unblock a user using the following code -

  ```swift
    CHService.main.unblockUser(userId: USER_ID){ (status, error) in
       guard error == nil else {    // Error.
          return
       }
       if status {
            // Successfully UnBlocked 
       }
    }
  ```
**Update User Settings**
You can set following settings for a user
- visibility(Bool) -> To show or hide user online offline status
- isOnline(Bool) -> To set user online or offline
- notification(Bool) -> To send or stop notification to a user

To update user settings, make following api request. Send settings which you want to update in params(dictionary of type [String:Any])

```swift
Channelize.updateUserSettings(params: [String : Any], completion: {(user,error) in
            if let error = error {
                return print(error.localizedDescription)
            }
            //Do your stuff
        })
```

**Getting Total Users Count**
```swift
/*
Parameters Required:
1. QUERY_FILTER_OBJECT :- (QueryBuilder.GetUserCountFilters,Required)
*/
CHService.main.getUserCounts(queryFilter: QUERY_FILTER_OBJECT, completion: {(count,error) in
    // DO_YOUR_STUFF_HERE
})
```

**Getting Friends Count**
```swift
/*
Parameters Required:
1. QUERY_FILTER_OBJECT :- (QueryBuilder.GetFriendsCountFilters,Required)
*/
CHService.main.getFriendsCounts(queryFilter: QUERY_FILTER_OBJECT, completion: {(count,error) in
    // DO_YOUR_STUFF_HERE
})
```

**Getting All Users**
```swift
/*
Parameters Required:
1. QUERY_FILTER_OBJECT :- (QueryBuilder.GetUserFilters,Required)
*/
CHService.main.getUsers(queryFilter: QUERY_FILTER_OBJECT, completion: {(users,error) in
    // DO_YOUR_STUFF_HERE
})
```

**Getting All Friends List**
```swift
/*
Parameters Required:
1. QUERY_FILTER_OBJECT :- (QueryBuilder.GetFriendsFilters,Required)
*/
CHService.main.getFriends(queryFilter: QUERY_FILTER_OBJECT, completion: {(friends,error) in
    // DO_YOUR_STUFF_HERE
})
```


## Real Time Updates
- To handle real time Updates using MQTT, please refer to this page
https://github.com/ChannelizeIO/Channelize-iOS/wiki/MQTT-Subscriber-Setup-with-Channelize-API-SDK