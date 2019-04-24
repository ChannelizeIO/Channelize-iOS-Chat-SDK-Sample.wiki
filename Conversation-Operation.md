# Conversation Options

### Deleting a Conversation
```swift
conversation.delete(completion: {(status,error) in 
    if let error = error{
       return print(error.localizedDescription)
    }
    // DO_YOUR_STUFF_HERE
})
```

### Clearing a Conversation
```swift
conversation.clear(completion: {(status,error) in
                        
})
```

### Set typing Status 
```swift
conversation.publishUserTypingStatus(isTyping: Bool)
```
### Mark all Message Read of A Conversation
```swift
conversation.markAllMessagesAsRead()
```

### Get Message Count of a Conversation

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

### Get Messages of a Conversation

### Get Unread Message Count
