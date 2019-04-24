# APIs for Conversations

## Getting Number of Recent Chat Count
To get count of Recent Chats with filtering make below API call with filtering object
```swift
let convCountQueryBuilder = QueryBuilder().createConversationCountFilters()
// True if you want to include deleted Conversation, False if you do not want
convCountQueryBuilder.includeDeleted = true 
// True for group only, false for one to one conversation only. remove this for both types of conversation.
convCountQueryBuilder.isGroup = true 
// True, if include deleted conversation, false for excluding.
convCountQueryBuilder.includeDeleted = false 
// True, for active conversations(Logged-in user is active member of the conversation) only, false for excluding inactive conversations.
convCountQueryBuilder.includeOnlyActive = false 

CHService.main.getRecentChatCount(queryFilter: convCountQueryBuilder, completion: {(count,error) in
    guard error == nil else{
        return debugPrint(error.debugDescription)
    }
    // DO_YOUR_STUFF_HERE
})
```

## Get Conversation List
To get Conversation List, Make following API Call
```swift
let convQueryBuilder = QueryBuilder().createConversationFilters()
//When you want to fetch the conversation between logged-in user and user whose id has been passed in this method.
convQueryBuilder.memberId = "USER_ID" 
// True if you want to include deleted Conversation, False if you do not want
convQueryBuilder.includeDeleted = true 
// True for group only, false for one to one conversation only. remove this for both types of conversation.
convQueryBuilder.isGroup = true 
// True, if include deleted conversation, false for excluding.
convQueryBuilder.includeDeleted = false 
// True, for active conversations(Logged-in user is active member of the conversation) only, false for excluding inactive conversations.
convCountQueryBuilder.includeOnlyActive = false 
// Sorting order Possible Values .DESC or .ASC
convQueryBuilder.sorting = .DESC 
// Data which you want to include in conversation list response.
convQueryBuilder.inclued = "membersList" 
convQueryBuilder.isGroup = true
 // Limit of result in one API Call
convQueryBuilder.limit = 30
// Next Call Index like 0,30,60
convQueryBuilder.offset = 0 

CHService.main.getChats(queryFilter: convQueryBuilder, completion: {(conversations,error) in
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

**Get Conversation With a chat id**
- To get conversation with a particular User, make following API request
```swift
CHService.main.getChat(of: CHAT_ID, completion: {(conversation,error) in
    if let error = error {
        return print(error.localizedDescription)
    }
    // Do your stuff here
})
```

**Get Member List of a Conversation**
