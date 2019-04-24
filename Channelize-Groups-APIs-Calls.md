# Groups APIs

## Creating a New Group
To create a new Group,make following API Call
```swift
/*Parameters Required
1. title -> (String,Required) Title of the Group
2. membersIds -> ([String],Required) A String array containing groups member Ids
3. imageData -> (Data,Optional) Group Profile Image Data
*/
CHService.main.createGroup(title: title, memberIds: [members_ids], imageData: uploadData, completion: {(conversation,error) in
    guard error == nil else {
        return }
    // DO_YOUR_STUFF_HERE
})
```

### Adding Members to a group Conversation
Call following api with Group Conversation Object to add Members to a group
```swift
/*
Parameters Required
1. userIds : ([String],Required) A string Array containing User Ids of members to be added
*/
conversation.addMembers(userIds: [USER_IDS_OF_MEMBER], completion: {(status,error) in
    if(status){
        // Members Added
    }else{
        // Operation Failed
    }
})
```

### Removing Members from A Group Conversation
```swift
/*
Parameters Required
1. userIds : ([String],Required) A string Array containing User Ids of members to be added
*/
conversation.removeMembers(userIds: [Members_Ids], completion: {(status,error) in
    if(status){
        // Member Removed
    }else{
        // Operation Failed
    }
})
```

### Leaving A Conversation group

```swift
conversation.leave(completion: {(status,error) in
    guard error == nil else {
        return
    }  
})
```

### Making A Member admin of a group Conversation

```swift
conversation.makeAdmin(userIds: "USER_ID_OF_MEMBER", completion: {(status,error) in
    if(status){
        // Operation Successful
    }else{
        // Operation Failed
    }
})
```

### Updating a group Title
```swift
conversation.changeTitle(title: "TITLE", completion: {(chat,error) in
    guard error == nil else {
        return print(error?.localizedDescription)
    }
    // DO_YOUR_STUFF_HERE
})
```

### Update A Group Profile Image
