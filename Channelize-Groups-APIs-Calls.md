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