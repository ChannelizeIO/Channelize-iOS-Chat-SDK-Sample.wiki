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

```swift
/* Params Required :- 
1.CHAT_ID(String,Required)
2.QUERY_FILTER_OBJECT(QueryBuilder.ConversationMessageCountFilters,required)*/

let messageCountQuery = QueryBuilder().createConversationMessageCountFilert()
// [Optional] Attachment type Possible Values :- text,audio,image,video,location,gif,stickers
messageCountQuery.attachmentType = "text,audio,image,video"
// [Optional] If you want to filter the message according to the owner of the messages
messageCountQuery.ownerId = "owner_Id"
// [Optional] If you want to fetch the result according to the content type only. Values :- 0,1,2,3
messageCountQuery.contentType = "1"

CHService.main.getMessageCount(queryFilter: messageCountQuery, chatId: CHAT_ID, completion: {[weak self]
    (count,error) in
    // DO_YOUR_STUFF_HERE 
})
```
### Get Messages of a Conversation
```swift
/* Params Required :- 
1.CHAT_ID(String,Required)
2.QUERY_FILTER_OBJECT(QueryBuilder.ConversationMessageFilters,required)*/

let messageQuery = QueryBuilder().createConversationMessageFilter()
// [Optional] Attachment type Possible Values :- text,audio,image,video,location,gif,stickers
messageQuery.attachmentType = "text,audio,image,video"
// [Optional] If you want to filter the message according to the owner of the messages
messageQuery.ownerId = "owner_Id"
// [Optional] If you want to fetch the result according to the content type only. Values :- 0,1,2,3
messageQuery.contentType = "1"
messageQuery.limit = 30
// [Optional]Starting index for next call e.g. 0,30,60..
messageQuery.skip = 0 
// [Optional] Sorting Order Possible Values :- .DESC,.ASC
messageQuery.sort = .DESC

CHService.main.getMessages(queryFilter: messageQuery, chatId: CHAT_ID, completion: {[weak self]
    (count,error) in
    // DO_YOUR_STUFF_HERE 
})
```

### Get Unread Message Count
```Swift
CHService.main.getUnreadMessageCount(completion :{(count,error) in 

}
```