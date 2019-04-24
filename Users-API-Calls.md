# Users Api Calls

---
id: androidSDK-Overview
title: Api SDK - Overview
sidebar_label: Overview
---
### Getting Friends Count
```swift
/*
Parameters Required:
1. QUERY_FILTER_OBJECT :- (QueryBuilder.GetFriendsCountFilters,Required)
*/
let friendsCountQuery = QueryBuilder().createFriendsCountFilter()
friendsCountQuery.isOnline = true // If you want to fetch only those users details which are online.
friendsCountQuery.searchQuery = "QUERY" // If you want to search users in which user name contains the searched query.
friendsCountQuery.includeBlocked = true // If you want to include the blocked users in user details.
CHService.main.getFriendsCounts(queryFilter: friendsCountQuery, completion: {(count,error) in
    // DO_YOUR_STUFF_HERE
})
```

### Getting All Users
```swift
/*
Parameters Required:
1. QUERY_FILTER_OBJECT :- (QueryBuilder.GetUserFilters,Required)
*/
let userQuery = QueryBuilder().createUserFilter()
// To include only online Users
userQuery.isOnline = true
// Serach Users query
userQuery.searchQuery = "query"
// Sorting Order .DESC or .ASC
userQuery.sort = .DESC
userQuery.limit = 30
userQuery.skip = 0
CHService.main.getUsers(queryFilter: userQuery, completion: {(users,error) in
    // DO_YOUR_STUFF_HERE
})
```

### Getting All Friends List
```swift
/*
Parameters Required:
1. QUERY_FILTER_OBJECT :- (QueryBuilder.GetFriendsFilters,Required)
*/
let friendsQuery = QueryBuilder().createFriendsFilter()
friendsQuery.online = true
friendsQuery.searchQuery = "Query"
friendsQuery.includeBlocked = false
friendsQuery.sort = .DESC
friendsQuery.limit = 30
friendsQuery.skip = 0
friendsQuery.skipUserIds = ["67","68","69"]
CHService.main.getFriends(queryFilter: friendsQuery, completion: {(friends,error) in
    // DO_YOUR_STUFF_HERE
})
```

### Getting Blocked User Count
```swift
/*
Parameters Required:
1. QUERY_FILTER_OBJECT :- (QueryBuilder.GetBlockedUserCountFilters,Required)
*/
let blockUserCountFilter = QueryBuilder().createBlockedUserCountFilter()
blockUserCountFilter.online = true
blockUserCountFilter.search = "Query"
CHService.main.getBlockedUsersCount(queryFilter: blockUserCountFilter, completion: {(count,error) in
// DO_YOUR_STUFF_HERE
})
```

### Getting Blocked User
```swift
/*
Parameters Required:
1. QUERY_FILTER_OBJECT :- (QueryBuilder.GetBlockedUserFilters,Required)
*/
let blockUserFilter = QueryBuilder().createBlockedUserFilter()
// [Optional]
blockUserFilter.isOnline = true
// [Optional] Search Query
blockUserFilter.search = "Query"
// [Optional] Sorting order
blockUserFilter.sort = .DESC
// [Optional]
blockUserFilter.limit = 30
//  [Optional]
blockUserFilter.skip = 0

CHService.main.getBlockedUsers(queryFilter: blockUserFilter, completion: {(users,error) in
// DO_YOUR_STUFF_HERE
})
```

### Blocking A User

User’s have the ability to block/unblcok other users, allowing them to have a sense of privacy and security around the kinds of people that they interact with. If User A blocks User B:
      - User B can not create a conversation with User A & vice versa.
      - User B can not send messages to User A & vice versa, if a conversation already exists between the two. 
      - Note that these rules do not apply to Group Conversations
```swift
/*
Parameters Requires:
1. USER_ID :- (String,Required) User Id of the user to block
*/
CHService.main.blockUser(userId: USER_ID, completion: {(status,error) in
    
})
```

**UnBlocking A User**
```swift
/*
Parameters Requires:
1. USER_ID :- (String,Required) User Id of the user to block
*/
CHService.main.unblockUser(userId: USER_ID, completion: {(status,error) in
    
})
```

## Retrieve a user using `user id`
You can also retrieve a user using it's `user_id` in Channelize application by requesting the following call.
```swift
CHService.main.getUser(with: USER_ID) {(user, error) in
   if let error = error {
      return print(error.localizedDescription)
   }    
   //Do your stuff here
}
  ```

### Setting User Online
```swift
Channelize.setUserOnline(completion: {(status,error) in

})
```

### Setting User Offline
```swift
Channelize.setUserOffline(completion: {(status,error) in

})
```

### Updating User Settings
```swift
// Parameter Required -> UserSettingQueryFilter
let settingsQuery = QueryBuilder().createUserSettingsQuery()
// [Optional] If you want to update the user name
settingsQuery.title = "new Name"
// [Optional] New profile picture url of the user that need to be update.
settingsQuery.profileImage = imageData
// [Optional] True if you want to enable notifications otherwise false.
settingsQuery.enableNotifications = true
 // [Optional] True, if you want to make user visible otherwise false.
settingsQuery.visibility = true

Channelize.updateUserSettings(userSettingQuery: settingsQuery,completion: {(user,error) in 

})
```