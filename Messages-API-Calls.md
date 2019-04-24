# Messages API

### Sending Messages
To Send A message make following API call
```swift
/* Params
1. MessageType -> .TEXT,.AUDIO,.VIDEO,.LOCATION,.STICKER,.GIF
2. messageParams -> [String:Any] containing keys "id" as unique message id, "ownerId" as current user id, "chatId" as Conversation id, "userId" as recipient id
3. Text -> [Optional] If you sending text message
4. ThumbnailData -> [Optional] PNG data for thumbnail in case of Video and Image Messages
5. fileData -> [Optional] Image,Video or Audio data
6. Conversation -> [Optional] Conversation Object
*/
let params:[String:Any] = [
    "id" : uniqueId,
    "ownerId": ownerId,
    "chatId" : chatId,
    "userId":recipientId
]
CHService.main.sendMessage(messageType:CHMessageType,params:[String:Any],text:String?,thumbnailData:Data?,fileData:Data?,conversation:CHConversation?,completion: {(message,error) in 

)
```

### Forwarding A Message
To forward a Message, make API call
```swift
let params:[String:Any] = [
    "messageIds" : messageIds,
    "chatIds"    : selectedChatIds,
    "userIds"    : selectedUserIds]
CHService.main.forwardMessage(params: params, completion: {[weak self] (status) in
    if(status){
    } else {
    }
})
```