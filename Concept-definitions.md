# 📘 Meeple Meet – Definitions

> This page defines the core concepts used throughout the Meeple Meet application.  
> These definitions ensure consistent understanding between developers, designers, and stakeholders.

## 🧩 Core Concepts

### Session
A **Session** represents a board game event organized by a user.  
It defines all the necessary details for participants to join and play together.

**Attributes:**
- Game name  
- Date and time  
- Location  
- Maximum number of participants  
- Organizer (the user who created it)

**Example:**  
> A user creates a *Catan* session for Friday at 7 PM with 4 available seats.  
> Other users can view and join this session.

### Discussion
A **Discussion** is a private chat group linked to a specific [Session](#session).  
It allows the participants of that session to communicate about details, logistics, or game-related topics.

**Key characteristics:**
- Tied to exactly **one Session**  
- Only visible to the **participants** of that session  
- Supports **real-time messaging**

**Example:**  
> Members of the *Catan Friday Night* session discuss who brings the board and snacks.

### Feed
A **Feed** is a public discussion thread not tied to any specific [Session](#session).  
It serves as a general discussion space for all users.

**Key characteristics:**
- **Independent** of any Session  
- **Publicly accessible** by all users  
- Used for topics such as finding new games, sharing experiences, or organizing future events

**Example:**  
> A user posts on a feed titled *Looking for players in Lausanne* to find others interested in a new game night.

### User
A **User** is a registered participant of Meeple Meet.  
Users can create, join, and discuss sessions, as well as interact on feeds.

### Message
A **Message** is a unit of communication within a Discussion or a Feed.

**Example:**  
> In the *Catan Friday Night* discussion, a message might be:  
> *"Can someone bring an expansion pack?"*

## Concept Relationships
```
User
 ├── can create → Session
 │    └── has → Discussion
 └── can post → Feed
```
