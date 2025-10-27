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
handle: String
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
Discussion Preview Screen ->> Firebase: Load all discussion previews at: users/{userId}/sessions
Discussion Preview Screen ->> Firebase: Add listeners to all sessions for new messages
Firebase -->> Discussion Preview Screen: Discussion preview data to be rendered / 404
Firebase -->> Discussion Preview Screen: Notify when a new message is received / 404
```

## User create's a session
```mermaid
sequenceDiagram
Discussion Create Screen ->> Firebase: Create the discussion at: discussions/{discussionId}
Discussion Create Screen ->> Firebase: Create the discussion preview at: accounts/{accountId}/previews/{discussionId}
Firebase -->> Discussion Create Screen: Ok / 404
```

## User clicks on a session preview
```mermaid
sequenceDiagram
Discussion Screen ->> Firebase: Load the discussion at: discussion/{discussionId}
Firebase -->> Discussion Screen: Session data to be rendered / 404
Firebase -->> Discussion Screen: Notify other participants / 404
```

## User sends a message
```mermaid
sequenceDiagram
Discussion Screen ->> Firebase: Add it to discussion/{discussionId}/messages
Discussion Screen ->> Firebase: Set it to users/{userId}/previews/{discussionId}/lastMsg for each participant
Discussion Screen ->> Firebase: Set it to users/{userId}/previews/{discussionId}/lastMsgAt for each participant
Discussion Screen ->> Firebase: Increment users/{userId}/previews/{discussionId}/unreadCount for each participant
Firebase -->> Discussion Screen: Ok / 404
Firebase -->> Discussion Screen: Notify other participants / 404
```

## User deletes a message
```mermaid
sequenceDiagram
Discussion Edit Screen ->> Firebase: Remove it from discussions/{sessionId}/messages
Discussion Edit Screen ->> Firebase: Set it to users/{userId}/previews/{discussionId}/lastMsg for each participant if needed
Discussion Edit Screen ->> Firebase: Set it to users/{userId}/previews/{discussionId}/lastMsgAt for each participant if needed
Discussion Edit Screen ->> Firebase: Decrement users/{userId}/previews/{discussionId}/unreadCount for each participant if needed
Firebase -->> Discussion Edit Screen: Ok / 404
Firebase -->> Discussion Edit Screen: Notify other participants / 404
```

## User delete's a session
```mermaid
sequenceDiagram
Discussion Edit Screen ->> Firebase: Delete the discussion at: discussion/{discussionId}
Discussion Edit Screen ->> Firebase: Delete the discussion preview at: users/{userId}/previews/{discussionId} for each participant
Firebase -->> Discussion Edit Screen: Ok / 404
Firebase -->> Discussion Edit Screen: Notify other participants / 404
```