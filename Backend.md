# Data Structures

#### DiscussionPreview
```
lastMsg: String?
lastMsgSender: String?
lastMsgAt: Timestamp?
unreadCount: UInt
```

#### Account
```
name: String
previews: List<DiscussionPreview>
```

#### Message
```
content: String
senderId: String
createdAt: Timestamp
```

#### Discussion
```
Discussion
name: String
description: String
messages: List<Message>
participants: List<String>
admins: List<String>
createdAt: Timestamp
```
 
# Firestore Collections

<pre>
accountHandles/
├─ {handle}/
    └─ accountId: String
</pre>

<pre>
accounts/
├─ <a href="#account">{accountId}</a>/
    ├─ name: String
    └─ previews/
        └─ <a href="#discussionpreview">{discussionId}</a>/
            ├─ lastMsg: String?
            ├─ lastMsgSender: String?
            ├─ lastMsgAt: Timestamp?
            └─ unreadCount: UInt
</pre>

<pre>
discussions/
├─ <a href="#discussion">{discussionId}</a>/
    ├─ name: String
    ├─ description: String
    ├─ messages: List<Message>
    ├─ participants: List<String>
    ├─ admins: List<String>
    └─ createdAt: Timestamp
</pre>


# UI ↔ Firestore data flow

## Initial page load
```mermaid
sequenceDiagram
Session Screen ->> Firebase: Load all session previews at: users/{userId}/sessions
Session Screen ->> Firebase: Add listeners to all sessions for new messages
Firebase -->> Session Screen: Session preview data to be rendered / 404
Firebase -->> Session Screen: Notify when a new message is received / 404
```

## User create's a session
```mermaid
sequenceDiagram
Session Screen ->> Firebase: Create the session at: sessions/{sessionId}
Session Screen ->> Firebase: Create the session preview at: users/{userId}/sessions/{sessionId}
Firebase -->> Session Screen: Ok / 404
```

## User clicks on a session preview
```mermaid
sequenceDiagram
Session Screen ->> Firebase: Load the session at: sessions/{sessionId}
Firebase -->> Session Screen: Session data to be rendered / 404
Firebase -->> Session Screen: Notify other participants / 404
```

## User sends a message
```mermaid
sequenceDiagram
Session Screen ->> Firebase: Add it to sessions/{sessionId}/messages
Session Screen ->> Firebase: Set it to users/{userId}/sessions/{sessionId}/lastMsg for each participant
Session Screen ->> Firebase: Set it to users/{userId}/sessions/{sessionId}/lastMsgAt for each participant
Session Screen ->> Firebase: Increment users/{userId}/sessions/{sessionId}/unreadCount for each participant
Firebase -->> Session Screen: Ok / 404
Firebase -->> Session Screen: Notify other participants / 404
```

## User deletes a message
```mermaid
sequenceDiagram
Session Screen ->> Firebase: Remove it from sessions/{sessionId}/messages
Session Screen ->> Firebase: Set it to users/{userId}/sessions/{sessionId}/lastMsg for each participant if needed
Session Screen ->> Firebase: Set it to users/{userId}/sessions/{sessionId}/lastMsgAt for each participant if needed
Session Screen ->> Firebase: Decrement users/{userId}/sessions/{sessionId}/unreadCount for each participant if needed
Firebase -->> Session Screen: Ok / 404
Firebase -->> Session Screen: Notify other participants / 404
```

## User delete's a session
```mermaid
sequenceDiagram
Session Screen ->> Firebase: Delete the session at: sessions/{sessionId}
Session Screen ->> Firebase: Delete the session preview at: users/{userId}/sessions/{sessionId} for each participant
Firebase -->> Session Screen: Ok / 404
Firebase -->> Session Screen: Notify other participants / 404
```