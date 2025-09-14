## Core User Entities

### 1. User (Base Class)

**File:** `User.cs`

```csharp
public class User
{
    // Member Attributes (State)
    public int UserId { get; set; }
    public string Email { get; set; } = "";
    public string PasswordHash { get; set; } = "";
    public string FirstName { get; set; } = "";
    public string LastName { get; set; } = "";
    public int RoleId { get; set; }
    public int DepartmentId { get; set; }
    public bool ProfileCompleted { get; set; }
    public bool IsApproved { get; set; }

    // Member Behavior (Methods)
    public virtual void Login() => Console.WriteLine($"{Email} logged in.");
    public virtual void Logout() => Console.WriteLine($"{Email} logged out.");
    public void UpdateProfile() => Console.WriteLine($"{Email}'s profile updated.");
    public void ViewNotifications() => Console.WriteLine($"{Email} is viewing notifications.");
}
```

**Implementation Comments:**

- **Encapsulation**: Properties use appropriate access modifiers
- **Inheritance Foundation**: Virtual methods allow derived class overriding
- **Type Appropriateness**: String for text data, int for IDs, bool for flags
- **Relationships**: Contains foreign keys (RoleId, DepartmentId) establishing associations

### 2. Student (Derived Class)

**File:** `Student.cs`

```csharp
public class Student : User  // INHERITANCE RELATIONSHIP
{
    // AGGREGATION RELATIONSHIPS - Student "has-many" relationships
    public List<TopicSubscription> SubscribedTopics { get; set; } = new();
    public List<PrivateMessage> Messages { get; set; } = new();

    // Specialized Student Behavior
    public void SubscribeTopic(Topic topic) =>
        Console.WriteLine($"{FirstName} subscribed to topic {topic.TopicTitle}.");
    public void AskQuestion(Topic topic, string text) =>
        Console.WriteLine($"{FirstName} asked: {text} in {topic.TopicTitle}.");
    public void SendMessage(Tutor tutor, string text) =>
        Console.WriteLine($"{FirstName} sent message to {tutor.FirstName}: {text}");
    public void RateTopic(Topic topic, int rating) =>
        Console.WriteLine($"{FirstName} rated {topic.TopicTitle} with {rating} stars.");
}
```

**Implementation Comments:**

- **Base-Derived Relationship**: Inherits from User base class
- **Aggregation**: Contains collections of related entities (weak ownership)
- **Specialized Behavior**: Student-specific methods extending base functionality

### 3. Tutor (Derived Class)

**File:** `Tutor.cs`

```csharp
public class Tutor : User  // INHERITANCE RELATIONSHIP
{
    // AGGREGATION RELATIONSHIPS - Tutor manages multiple entities
    public List<Module> ModulesAssigned { get; set; } = new();
    public List<Topic> TopicsManaged { get; set; } = new();

    // Specialized Tutor Behavior
    public void CreateTopic(string title, Module module) =>
        Console.WriteLine($"{FirstName} created topic {title} in module {module.ModuleName}.");
    public void RespondQuery(string question) =>
        Console.WriteLine($"{FirstName} responded to query: {question}");
    public void UploadMaterial(LearningMaterial material) =>
        Console.WriteLine($"{FirstName} uploaded material {material.Title}");
    public void ProvideFeedback(Student student) =>
        Console.WriteLine($"{FirstName} provided feedback to {student.FirstName}");
}
```

**Implementation Comments:**

- **Base-Derived Relationship**: Extends User with tutor-specific capabilities
- **Professional Role Modeling**: Methods reflect real-world tutor responsibilities
- **Cross-Entity Interaction**: Methods accept other entity types as parameters

### 4. UserRole (Association Entity)

**File:** `UserRole.cs`

```csharp
public class UserRole
{
    // Role Definition Attributes
    public int RoleId { get; set; }
    public string RoleName { get; set; } = "";
    public string RoleDescription { get; set; } = "";
    public int PermissionsLevel { get; set; }

    // Role Management Behavior
    public void AssignRole(User user) =>
        Console.WriteLine($"{user.FirstName} assigned role {RoleName}");
    public void CheckPermissions(string action) =>
        Console.WriteLine($"Checking if {RoleName} can perform {action}");
}
```

**Implementation Comments:**

- **Association Pattern**: Manages User-Role relationships
- **Security Model**: PermissionsLevel supports authorization
- **Flexible Design**: Generic role system supporting various user types

---

## Academic Structure Entities

### 5. Department (Container Entity)

**File:** `Department.cs`

```csharp
public class Department
{
    // Organizational Attributes
    public int DepartmentId { get; set; }
    public string DepartmentName { get; set; } = "";
    public string DepartmentHead { get; set; } = "";

    // Administrative Behavior
    public void AssignUser(User user) =>
        Console.WriteLine($"{user.FirstName} assigned to {DepartmentName}");
    public void ManageModules() =>
        Console.WriteLine($"{DepartmentName} managing modules...");
}
```

**Implementation Comments:**

- **Containment Relationship**: Contains users and manages modules
- **Organizational Structure**: Represents academic hierarchy

### 6. Module (Academic Unit)

**File:** `Module.cs`

```csharp
public class Module
{
    // Academic Attributes
    public int ModuleId { get; set; }
    public string ModuleCode { get; set; } = "";
    public string ModuleName { get; set; } = "";
    public int Credits { get; set; }
    public int Semester { get; set; }
    public int DepartmentId { get; set; }  // ASSOCIATION to Department

    // COMPOSITION RELATIONSHIP - Module "owns" Topics
    public List<Topic> Topics { get; set; } = new();

    // Module Management Behavior
    public void AddTopic(Topic topic) => Console.WriteLine($"Topic {topic.TopicTitle} added to {ModuleName}");
    public void AssignTutor(Tutor tutor) => Console.WriteLine($"Tutor {tutor.FirstName} assigned to {ModuleName}");
}
```

**Implementation Comments:**

- **Composition**: Strong ownership of Topics (Topics belong to Module)
- **Academic Modeling**: Credits, Semester reflect real academic structure
- **Association**: DepartmentId creates departmental relationship

### 7. Topic (Content Entity)

**File:** `Topic.cs`

```csharp
public class Topic
{
    // Topic Identification
    public int TopicId { get; set; }
    public string TopicTitle { get; set; } = "";
    public int CreatorUserId { get; set; }
    public int ModuleId { get; set; }        // ASSOCIATION to Module
    public int TutorAssignedUserId { get; set; }  // ASSOCIATION to Tutor
    public DateTime CreatedAt { get; set; }

    // COMPOSITION RELATIONSHIPS - Topic "owns" these entities
    public List<ForumPost> Posts { get; set; } = new();
    public List<LearningMaterial> Materials { get; set; } = new();

    // Topic Management Behavior
    public void NotifySubscribers() => Console.WriteLine($"Subscribers of {TopicTitle} notified.");
    public void AddQuestion(string question) => Console.WriteLine($"Question added to {TopicTitle}: {question}");
    public void AssignTutor(Tutor tutor) => Console.WriteLine($"{tutor.FirstName} assigned to {TopicTitle}");
    public void CloseTopic() => Console.WriteLine($"Topic {TopicTitle} closed.");
}
```

**Implementation Comments:**

- **Central Hub**: Topics coordinate posts, materials, and user interactions
- **Temporal Tracking**: CreatedAt provides audit trail
- **Multi-Association**: Links to Module, Creator, and assigned Tutor

### 8. LearningMaterial (Resource Entity)

**File:** `LearningMaterial.cs`

```csharp
public class LearningMaterial
{
    // Material Attributes
    public int MaterialId { get; set; }
    public string Title { get; set; } = "";
    public int TypeId { get; set; }      // ASSOCIATION to MaterialType
    public int SizeKb { get; set; }
    public string Url { get; set; } = "";
    public DateTime UploadedAt { get; set; }
    public int UploaderId { get; set; }  // ASSOCIATION to User
    public int TopicId { get; set; }     // ASSOCIATION to Topic

    // Material Management Behavior
    public void Upload() => Console.WriteLine($"{Title} uploaded.");
    public void Download() => Console.WriteLine($"{Title} downloaded.");
    public void View() => Console.WriteLine($"{Title} viewed.");
}
```

**Implementation Comments:**

- **Resource Management**: File size and URL handling
- **Type Safety**: TypeId links to MaterialType for validation
- **Ownership Tracking**: UploaderId maintains accountability

### 9. MaterialType (Classification Entity)

**File:** `MaterialType.cs`

```csharp
public class MaterialType
{
    // Type Definition
    public int TypeId { get; set; }
    public string TypeName { get; set; } = "";
    public string MimeType { get; set; } = "";
    public int MaxSizeKb { get; set; }
    public string Description { get; set; } = "";

    // Type Validation Behavior
    public void ValidateUpload() => Console.WriteLine($"Validating file of type {TypeName}");
    public string GetMimeType() => MimeType;
}
```

**Implementation Comments:**

- **Classification System**: Defines valid material types
- **Validation Logic**: MaxSizeKb enables file size restrictions
- **MIME Type Support**: Web-compatible file type handling

---

## Communication & Interaction Entities

### 10. ForumPost (Discussion Entity)

**File:** `ForumPost.cs`

```csharp
public class ForumPost
{
    // Post Attributes
    public int PostId { get; set; }
    public int TopicId { get; set; }     // ASSOCIATION to Topic
    public int AuthorUserId { get; set; } // ASSOCIATION to User
    public int? ParentPostId { get; set; } // SELF-REFERENCING for threaded discussions
    public string Text { get; set; } = "";
    public bool AnonymousFlag { get; set; }
    public string Status { get; set; } = "";
    public DateTime CreatedAt { get; set; }
    public int UpvoteCount { get; set; }

    // Forum Behavior
    public void PostQuestion(string question) => Console.WriteLine($"Question posted: {question}");
    public void AnswerQuestion(string answer) => Console.WriteLine($"Answer posted: {answer}");
    public void Upvote() => Console.WriteLine("Post upvoted");
    public void EditPost(string newText) => Console.WriteLine($"Post edited: {newText}");
    public void DeletePost() => Console.WriteLine("Post deleted");
}
```

**Implementation Comments:**

- **Hierarchical Structure**: ParentPostId enables threaded discussions
- **Privacy Feature**: AnonymousFlag supports anonymous posting
- **Social Features**: UpvoteCount implements community feedback

### 11. PostUpvote (Junction Entity)

**File:** `PostUpvote.cs`

```csharp
public class PostUpvote
{
    // Many-to-Many Relationship Attributes
    public int PostId { get; set; }   // ASSOCIATION to ForumPost
    public int UserId { get; set; }   // ASSOCIATION to User
    public DateTime CreatedAt { get; set; }

    // Upvote Management
    public void UpvotePost() => Console.WriteLine($"Post {PostId} upvoted by user {UserId}");
    public void RemoveUpvote() => Console.WriteLine($"Upvote removed by user {UserId}");
}
```

**Implementation Comments:**

- **Junction Table Pattern**: Resolves many-to-many User-Post upvote relationship
- **Temporal Tracking**: CreatedAt enables upvote history
- **Unique Constraint**: Composite key prevents duplicate upvotes

### 12. PrivateMessage (Communication Entity)

**File:** `PrivateMessage.cs`

```csharp
public class PrivateMessage
{
    // Message Attributes
    public int MessageId { get; set; }
    public int SenderId { get; set; }    // ASSOCIATION to User (Sender)
    public int ReceiverId { get; set; }  // ASSOCIATION to User (Receiver)
    public string Text { get; set; } = "";
    public DateTime Timestamp { get; set; }

    // Messaging Behavior
    public void SendMessage() => Console.WriteLine($"Message sent to {ReceiverId}: {Text}");
    public void ReceiveMessage() => Console.WriteLine($"Message received from {SenderId}");
}
```

**Implementation Comments:**

- **Bi-directional Association**: Links two User entities as sender/receiver
- **Communication Channel**: Enables private student-tutor communication

---

## Subscription & Rating Entities

### 13. TopicSubscription (Junction Entity)

**File:** `TopicSubscription.cs`

```csharp
public class TopicSubscription
{
    // Subscription Relationship
    public int UserId { get; set; }   // ASSOCIATION to User
    public int TopicId { get; set; }  // ASSOCIATION to Topic

    // Subscription Management
    public void SubscribeTopic() => Console.WriteLine($"User {UserId} subscribed to topic {TopicId}");
    public void UnsubscribeTopic() => Console.WriteLine($"User {UserId} unsubscribed from topic {TopicId}");
}
```

### 14. TopicRating (Junction Entity)

**File:** `TopicRating.cs`

```csharp
public class TopicRating
{
    // Rating Relationship
    public int TopicId { get; set; }  // ASSOCIATION to Topic
    public int UserId { get; set; }   // ASSOCIATION to User
    public int Rating { get; set; }

    // Rating Management
    public void RateTopic() => Console.WriteLine($"User {UserId} rated topic {TopicId} with {Rating} stars");
    public void UpdateRating(int newRating) => Console.WriteLine($"Rating updated to {newRating}");
}
```

### 15. TutorSubscription (Junction Entity)

**File:** `TutorSubscription.cs`

```csharp
public class TutorSubscription
{
    // Tutor Follow Relationship
    public int SubscriberId { get; set; }  // ASSOCIATION to User (Student)
    public int TutorId { get; set; }       // ASSOCIATION to User (Tutor)

    // Subscription Management
    public void SubscribeTutor() => Console.WriteLine($"User {SubscriberId} subscribed to tutor {TutorId}");
    public void UnsubscribeTutor() => Console.WriteLine($"User {SubscriberId} unsubscribed from tutor {TutorId}");
}
```

**Implementation Comments (Subscriptions & Ratings):**

- **Junction Table Pattern**: All three entities resolve many-to-many relationships
- **User Engagement**: Enable students to follow topics and tutors
- **Quality Metrics**: TopicRating provides feedback mechanism

---

## Support & Administration Entities

### 16. Notification (Communication Entity)

**File:** `Notification.cs`

```csharp
public class Notification
{
    // Notification Attributes
    public int NotificationId { get; set; }
    public int UserId { get; set; }     // ASSOCIATION to User
    public int TypeId { get; set; }     // ASSOCIATION to NotificationType
    public string Content { get; set; } = "";
    public string Status { get; set; } = "";
    public DateTime Timestamp { get; set; }

    // Notification Behavior
    public void SendNotification() => Console.WriteLine($"Notification sent: {Content}");
    public void MarkAsRead() => Console.WriteLine($"Notification {NotificationId} marked as read.");
    public void DismissNotification() => Console.WriteLine($"Notification {NotificationId} dismissed.");
}
```

### 17. NotificationType (Classification Entity)

**File:** `NotificationType.cs`

```csharp
public class NotificationType
{
    // Type Definition
    public int TypeId { get; set; }
    public string TypeName { get; set; } = "";
    public string Description { get; set; } = "";
    public int PriorityLevel { get; set; }

    // Type Management
    public void TriggerNotification() => Console.WriteLine($"Notification type {TypeName} triggered.");
    public void UpdateType() => Console.WriteLine($"Notification type {TypeName} updated.");
}
```

### 18. ChatbotSession (AI Support Entity)

**File:** `ChatbotSession.cs`

```csharp
public class ChatbotSession
{
    // Session Attributes
    public int SessionId { get; set; }
    public int UserId { get; set; }     // ASSOCIATION to User
    public string Question { get; set; } = "";
    public string Response { get; set; } = "";
    public string Status { get; set; } = "";
    public int? TutorId { get; set; }   // OPTIONAL ASSOCIATION to Tutor (escalation)
    public DateTime CreatedAt { get; set; }

    // Chatbot Behavior
    public void StartSession() => Console.WriteLine("Chatbot session started.");
    public void AnswerQuestion(string answer) => Console.WriteLine($"Chatbot answered: {answer}");
    public void EscalateToTutor() => Console.WriteLine("Escalated to tutor.");
    public void CloseSession() => Console.WriteLine("Session closed.");
}
```

### 19. AuditLog (Tracking Entity)

**File:** `AuditLog.cs`

```csharp
public class AuditLog
{
    // Audit Attributes
    public int LogId { get; set; }
    public int UserId { get; set; }       // ASSOCIATION to User
    public string ActionType { get; set; } = "";
    public string EntityType { get; set; } = "";
    public int EntityId { get; set; }
    public string Details { get; set; } = "";
    public DateTime Timestamp { get; set; }

    // Audit Behavior
    public void LogAction() => Console.WriteLine($"Log {LogId}: {ActionType} on {EntityType} {EntityId}");
    public void ViewLogs() => Console.WriteLine($"Viewing logs for user {UserId}");
}
```

**Implementation Comments (Support Entities):**

- **Notification System**: Type-based notification classification with priority
- **AI Integration**: ChatbotSession supports automated help with human escalation
- **Audit Trail**: Comprehensive logging for security and compliance

---

## Class Relationships Overview

### Inheritance Relationships (IS-A)

```
User (Base Class)
├── Student (Derived)
└── Tutor (Derived)
```

**Implementation Details:**

- **Base Class:** `User` provides common attributes and virtual methods
- **Derived Classes:** `Student` and `Tutor` inherit and extend base functionality
- **Polymorphism:** Virtual methods in User allow derived class overriding

### Composition Relationships (OWNS-A - Strong Ownership)

```
Module --owns--> Topic
Topic --owns--> ForumPost
Topic --owns--> LearningMaterial
```

**Implementation Details:**

- **Strong Ownership:** Child entities cannot exist without parent
- **Collection Properties:** Parent classes contain `List<T>` of child entities
- **Lifecycle Management:** Parent controls child entity lifecycle

### Aggregation Relationships (HAS-A - Weak Ownership)

```
Student --has--> TopicSubscription (collection)
Student --has--> PrivateMessage (collection)
Tutor --has--> Module (collection)
Tutor --has--> Topic (collection)
```

**Implementation Details:**

- **Weak Ownership:** Child entities can exist independently
- **Collaborative Relationships:** Entities work together but maintain independence

### Association Relationships (USES-A)

```
User --references--> UserRole (via RoleId)
User --references--> Department (via DepartmentId)
LearningMaterial --references--> MaterialType (via TypeId)
ForumPost --references--> Topic (via TopicId)
Notification --references--> NotificationType (via TypeId)
```

**Implementation Details:**

- **Foreign Key Relationships:** Integer IDs create associations
- **Loose Coupling:** Entities reference others without containing them

### Junction Table Relationships (Many-to-Many)

```
User ←--→ Topic (via TopicSubscription)
User ←--→ ForumPost (via PostUpvote)
User ←--→ Topic (via TopicRating)
User ←--→ Tutor (via TutorSubscription)
```

**Implementation Details:**

- **Many-to-Many Resolution:** Junction entities resolve complex relationships
- **Additional Attributes:** Junction tables can store relationship-specific data
