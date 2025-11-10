# Data Structures

#### Location
Represents a geographical location with coordinates and a human-readable name. Used across the app for shops, space renters, and gaming sessions to specify where events take place or where businesses are located.

```
latitude: Double
longitude: Double
name: String
```

#### Poll
Represents a poll that can be attached to messages in discussions. Users can vote for one or multiple options depending on the allowMultipleVotes setting. The votes map tracks which options each user voted for, enabling features like showing who voted for what and displaying vote counts.


```
question: String
options: List<String>
votes: Map<String, List<Int>>  // userId -> list of option indices
allowMultipleVotes: Boolean
```

#### Message
Represents a single message within a discussion chat. Messages are stored in an ordered list within discussions and can optionally contain a poll for group voting. Each message tracks who sent it and when it was created.

```
senderId: String
content: String
createdAt: Timestamp
poll: Poll?
```

#### DiscussionPreview
Lightweight metadata about a discussion, stored within each account's previews subcollection. Used to display discussion lists without loading all messages. Tracks the last message info and unread count for each user, enabling efficient chat overview screens.

```
uid: String
lastMessage: String
lastMessageSender: String
lastMessageAt: Timestamp
unreadCount: Int
```

#### Account
Represents a user account in the application. Contains user profile information, authentication details, and a map of discussion previews for quick access to chat history. The shopOwner and spaceRenter flags indicate if the account owns business entities.


```
uid: String
handle: String
name: String
email: String
previews: Map<String, DiscussionPreview>
photoUrl: String?
description: String?
shopOwner: Boolean
spaceRenter: Boolean
```

#### Session
Represents a gaming session event. Sessions are embedded within discussions to organize group game meetups. Contains information about which game will be played, when and where it will happen, and who is participating. The gameId references a Game in the games collection.

```
name: String
gameId: String
date: Timestamp
location: Location
participants: List<String>
```

#### Discussion
Represents a chat thread between users. Discussions contain an ordered list of messages and can optionally have an embedded session for organizing game meetups. Participants can view and send messages, while admins have additional privileges. The creatorId tracks who started the discussion.

```
uid: String
creatorId: String
name: String
description: String
messages: List<Message>
participants: List<String>
admins: List<String>
createdAt: Timestamp
session: Session?
```

#### Comment
Represents a comment or reply on a post. Comments support nested threading through the children list, allowing multi-level conversations. In Firestore, comments are stored flat with parentId references to maintain the hierarchy efficiently.

```
id: String
text: String
timestamp: Timestamp
authorId: String
children: List<Comment>  // Nested replies
```

#### Post
Represents a community post with a title and body content. Posts can be tagged for categorization and support threaded comments for discussion. The commentCount tracks the total number of comments for efficient display without loading all comment data.


```
id: String
title: String
body: String
timestamp: Timestamp
authorId: String
tags: List<String>
comments: List<Comment>
commentCount: Int
```

#### Game
Represents a board game in the application's game catalog. Contains detailed information about the game including player requirements, playtime, and categorization through genre IDs. Games are referenced by shops (inventory), sessions (what's being played), and users (search/browsing).

```
uid: String
name: String
description: String
imageURL: String
minPlayers: Int
maxPlayers: Int
recommendedPlayers: Int?
averagePlayTime: Int?
genres: List<Int>
```

#### TimeSlot
Represents a single time range when a business is open. Multiple time slots can exist for a single day to handle split shifts (e.g., open 9am-12pm and 2pm-6pm). Used as part of the OpeningHours structure.

```
open: String?
close: String?
```

#### OpeningHours
Represents the operating hours for a specific day of the week. Contains a day number (0-6) and a list of time slots for that day, allowing businesses to specify complex schedules including multiple opening periods per day.

```
day: Int
hours: List<TimeSlot>
```

#### GameItem
Represents a game and its quantity in a shop's inventory. Links to a Game by ID and tracks how many copies the shop has available. Used in the Shop's gameCollection list.

```
gameId: String
quantity: Int
```

#### Shop
Represents a board game shop or game cafe business. Shops have contact information, location, operating hours, and a collection of games they stock. Shop owners can manage their inventory and customers can browse games available at different locations.


```
id: String
ownerId: String
name: String
phone: String
email: String
website: String
address: Location
openingHours: List<OpeningHours>
gameCollection: List<GameItem>
```

#### Space
Represents a rentable space within a space renter business. Each space has a seating capacity and hourly rental cost. Space renters can offer multiple spaces with different capacities and pricing for gaming groups.

```
seats: Int
costPerHour: Double
```

#### SpaceRenter
Represents a business that rents out spaces for board game sessions. Similar to shops but focused on providing physical venues rather than selling games. Contains contact information, location, operating hours, and a list of available spaces with their details.

```
id: String
ownerId: String
name: String
phone: String
email: String
website: String
address: Location
openingHours: List<OpeningHours>
spaces: List<Space>
```

#### StorableGeoPin
Represents a map marker stored in Firestore with geolocation data using GeoFirestore. Each pin references an entity (shop, session, or space renter) by matching its ID. The type field determines what kind of entity the pin represents, enabling efficient location-based queries and map display.

```
uid: String  // References shop/session/space renter ID
type: PinType  // SHOP, SESSION, or SPACE
```

---

# Firestore Collections

```
accountHandles/
├─ {handle}/
    └─ accountId: String
```
---
```
accounts/
├─ {accountId}/
    ├─ handle: String
    ├─ name: String
    ├─ email: String
    ├─ photoUrl: String?
    ├─ description: String?
    ├─ shopOwner: Boolean
    ├─ spaceRenter: Boolean
    └─ previews/
        └─ {discussionId}/
            ├─ lastMessage: String
            ├─ lastMessageSender: String
            ├─ lastMessageAt: Timestamp
            └─ unreadCount: Int
```
---
```
discussions/
├─ {discussionId}/
    ├─ creatorId: String
    ├─ name: String
    ├─ description: String
    ├─ messages: List<Message>
    ├─ participants: List<String>
    ├─ admins: List<String>
    ├─ createdAt: Timestamp
    └─ session: Session?
        ├─ name: String
        ├─ gameId: String
        ├─ date: Timestamp
        ├─ location: Location
        └─ participants: List<String>
```
---
```
posts/
├─ {postId}/
    ├─ title: String
    ├─ body: String
    ├─ timestamp: Timestamp
    ├─ authorId: String
    ├─ tags: List<String>
    ├─ commentCount: Int
    └─ comments/
        └─ {commentId}/
            ├─ text: String
            ├─ timestamp: Timestamp
            ├─ authorId: String
            └─ parentId: String  // postId or another commentId
```
---
```
games/
├─ {gameId}/
    ├─ name: String
    ├─ description: String
    ├─ imageURL: String
    ├─ minPlayers: Int
    ├─ maxPlayers: Int
    ├─ recommendedPlayers: Int?
    ├─ averagePlayTime: Int?
    └─ genres: List<Int>
```
---
```
shops/
├─ {shopId}/
    ├─ ownerId: String
    ├─ name: String
    ├─ phone: String
    ├─ email: String
    ├─ website: String
    ├─ address: Location
    ├─ openingHours: List<OpeningHours>
    └─ gameCollection: List<GameItem>
```
---
```
space_renters/
├─ {spaceRenterId}/
    ├─ ownerId: String
    ├─ name: String
    ├─ phone: String
    ├─ email: String
    ├─ website: String
    ├─ address: Location
    ├─ openingHours: List<OpeningHours>
    └─ spaces: List<Space>
```
---
```
geo_pins/
├─ {entityId}/  <!-- ID matches shop/session/space renter -->
    ├─ type: PinType  <!-- SHOP, SESSION, or SPACE -->
    ├─ g: String  <!-- GeoFirestore geohash -->
    └─ l: GeoPoint  <!-- GeoFirestore location -->
```
---

# Key Notes

- Posts use a subcollection for comments with a flattened parent-child structure
- Sessions are embedded within discussion documents (not a separate collection)
- Geo pins use GeoFirestore for location-based queries and reference shops, sessions, or space renters by ID
- Account previews are stored as subcollections within account documents
- Comments are stored flat with parentId references to enable hierarchical threading
