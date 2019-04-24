# APIs for Conversations

## Getting Number of Recent Chat Count
To get count of Recent Chats with filtering make below API call with filtering object
```swift
let convCountQueryBuilder = QueryBuilder().createConversationCountFilters()
convCountQueryBuilder.includeDeleted = true // True if you want to include deleted Conversation, False if you do not want
convCountQueryBuilder.isGroup = true // True for group only, false for one to one conversation only. remove this for both types of conversation.
convCountQueryBuilder.includeDeleted = false // True, if include deleted conversation, false for excluding.
convCountQueryBuilder.includeOnlyActive = false // True, for active conversations(Logged-in user is active member of the conversation) only, false for excluding inactive conversations.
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
convQueryBuilder.memberId = "USER_ID" //When you want to fetch the conversation between logged-in user and user whose id has been passed in this method.
convQueryBuilder.includeDeleted = true // True if you want to include deleted Conversation, False if you do not want
convQueryBuilder.isGroup = true // True for group only, false for one to one conversation only. remove this for both types of conversation.
convQueryBuilder.includeDeleted = false // True, if include deleted conversation, false for excluding.
convCountQueryBuilder.includeOnlyActive = false // True, for active conversations(Logged-in user is active member of the conversation) only, false for excluding inactive conversations.
convQueryBuilder.sorting = .DESC // Sorting order Possible Values .DESC or .ASC
convQueryBuilder.inclued = "membersList" // Data which you want to include in conversation list response.
convQueryBuilder.isGroup = true
convQueryBuilder.limit = 30 // Limit of result in one API Call
convQueryBuilder.offset = 0 // Next Call Index like 0,30,60
CHService.main.getChats(queryFilter: convQueryBuilder, completion: {(conversations,error) in
    guard error == nil else{
        return debugPrint(error.debugDescription)
    }
    // DO_YOUR_STUFF_HERE
})
```