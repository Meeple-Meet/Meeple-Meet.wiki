# 🏗️ Meeple Meet – Architecture Overview

> This page provides a textual overview of the application’s architecture and user flow.  
> For a detailed structural view, see the UML diagram (linked below (add link!!!)).

## 🌐 General Overview
Meeple Meet follows a **modular architecture** built around three main domains:

1. **Sessions** — Creating and joining game sessions  
2. **Discussions** — Chatting with participants of a specific session  
3. **Feeds** — Engaging in public, community-wide conversations

Each domain has both a **data model** (e.g., Session, Discussion, Feed) and **UI screens** that interact through the backend API.

## 🧱 Main Screens

| Screen | Description |
|--------|--------------|
| **Login / Signup** | Handles user authentication and account creation. |
| **SessionsOverview** | Displays all available sessions (later with filters or search). |
| **SessionViewer** | Shows details of a specific session and allows a user to join it. |
| **SessionCreation** | Interface for creating a new session with name, game, date, and participant limit. |
| **DiscussionsOverview** | Lists all discussions the user is part of (one per joined session). |
| **Discussion** | Chat interface for a single session’s discussion group. |
| **FeedsOverview** | Displays the list of public feeds available on the platform. |
| **Feed** | Interface for viewing and posting messages in a specific public feed. |

## 🔄 Typical User Flow
1. A user **logs in** or **signs up**.  
2. They view the **SessionsOverview** screen and select or create a session.  
3. Upon joining, they gain access to that session’s **Discussion**.  
4. In parallel, the user can explore **Feeds** for public discussions and community interaction.  
5. All communication (session data, discussions, feeds) flows through a centralized backend API.

## 🧩 High-Level Architecture (Text Description)
```
Frontend (Mobile)
 ├── Login / Signup
 ├── Session screens (Overview, Viewer, Creation)
 ├── Discussion screens (Overview, Discussion)
 └── Feed screens (Overview, Feed)
        │
        ▼
Backend
 ├── Session service
 ├── Discussion service
 ├── Feed service
 └── Authentication & User management
        │
        ▼
Database
 ├── Users
 ├── Sessions
 ├── Discussions
 └── Feeds
```
## 🖼️ Architecture Diagram</h3>
<p align="center">
  <img src="https://github.com/Meeple-Meet/Meeple-Meet/blob/Wiki-add-architecture-diagram/docs/architecture%20diagram.png?raw=true" alt="Meeple Meet Architecture Diagram" width="700"/>
</p>
<p align="center"><em>High-level visual representation of the system’s structure</em></p>


## 📎 Related Pages
- [UML Diagram](https://github.com/Meeple-Meet/Meeple-Meet/blob/Wiki-add-architecture-diagram/docs/architecture%20diagram.png)
- [Data Models](https://github.com/Meeple-Meet/Meeple-Meet/wiki/Backend#data-structures)
- [Concept Definitions](Concept-definitions)