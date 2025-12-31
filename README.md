# Advanced Java Programming (AJP) - MVC Architecture Projects

This workspace contains FOUR implementations of MVC applications - two different projects, each with both Plain Java and Maven versions:

## Projects Overview

### 1. Task Manager Application
A task management system with priority levels, due dates, and completion tracking.

### 2. Address Book Application  
A contact management system with categorization, search functionality, and statistics.

---

## Task Manager Application - MVC Architecture

This contains TWO implementations of a Task Manager application using the Model-View-Controller (MVC) architecture pattern:

## 📁 Projects

### Task Manager (Task 1)

#### 1. TaskManager-Java (Plain Java)
A standalone Java implementation without any build tools.

**How to run:**
```bash
cd TaskManager-Java
javac Task.java TaskView.java TaskController.java Main.java
java Main
```

#### 2. TaskManager-Maven (Maven Project)
A Maven-based implementation with proper project structure and dependency management.

**How to run:**
```bash
cd TaskManager-Maven
mvn clean compile
mvn exec:java -Dexec.mainClass="com.taskmanager.Main"
```

Or build and run the JAR:
```bash
mvn clean package
java -jar target/taskmanager-mvc-1.0.0.jar
```

### Address Book (Task 2)

#### 3. AddressBook-Java (Plain Java)
A standalone Java implementation for contact management.

**How to run:**
```bash
cd AddressBook-Java
javac Contact.java ContactView.java ContactController.java Main.java
java Main
```

#### 4. AddressBook-Maven (Maven Project)
A Maven-based contact management system with proper project structure.

**How to run:**
```bash
cd AddressBook-Maven
mvn clean compile
mvn exec:java -Dexec.mainClass="com.addressbook.Main"
```

Or build and run the JAR:
```bash
mvn clean package
java -jar target/addressbook-mvc-1.0.0.jar
```

---

## 🎯 Task Manager Features

## 🎯 Task Manager Features

Both implementations include:

### Core Features
- ✅ Create tasks with title, description, and priority
- ✅ Assign priorities (HIGH, MEDIUM, LOW)
- ✅ Mark tasks as complete
- ✅ View all tasks
- ✅ View pending tasks only
- ✅ View completed tasks only
- ✅ Update task details

### Additional Features
- ✅ Search for tasks by keyword
- ✅ Sort tasks by priority
- ✅ Set due dates for tasks
- ✅ View tasks due today
- ✅ View overdue tasks
- ✅ Task statistics display
- ✅ Beautiful console-based UI with borders and formatting

---

## 📇 Address Book Features

Both implementations include:

### Core Features
- ✅ Add new contacts (name, phone, email, address, category)
- ✅ View all contacts (sorted by name)
- ✅ Update contact details
- ✅ Delete contacts (with confirmation)

### Search Functionality
- ✅ Search by name
- ✅ Search by phone number
- ✅ Search by email
- ✅ Search by category

### Additional Features
- ✅ View contacts by category (Family, Friends, Work, Other)
- ✅ Display statistics (total, emails, addresses, category breakdown)
- ✅ Duplicate phone number prevention
- ✅ Timestamp tracking (creation and modification)
- ✅ Contact categorization
- ✅ Case-insensitive search

---

---

## 🏗️ MVC Architecture

### Task Manager Structure

#### Model (Task.java)
- Represents task data and business logic
- Contains task properties: ID, title, description, priority, completion status, due date
- Methods for task manipulation and validation

#### View (TaskView.java)
- Console-based user interface
- Displays menus, task lists, messages
- Handles user input
- No business logic - pure presentation layer

#### Controller (TaskController.java)
- Coordinates between Model and View
- Handles user actions and business logic
- Manages task collection
- Validates inputs and delegates to appropriate methods

### Address Book Structure

#### Model (Contact.java)
- Represents contact data and business logic
- Contains contact properties: ID, name, phone, email, address, category, timestamps
- Methods for contact manipulation and validation

#### View (ContactView.java)
- Console-based user interface
- Displays menus, contact lists, messages
- Handles user input
- Pure presentation layer

#### Controller (ContactController.java)
- Coordinates between Model and View
- Handles user actions and business logic
- Manages contact collection
- Validates inputs and prevents duplicates

---

## 📋 Requirements

- Java JDK 8 or higher (both projects)
- Apache Maven 3.6+ (for Maven versions only)

---

## 📖 Usage Examples

### Task Manager Example

1. Start the application
2. Create a new task (Option 1):
   - Title: "Complete AJP Assignment"
   - Description: "Implement MVC pattern in Java"
   - Priority: HIGH
   - Due Date: 31-12-2025
3. View all tasks (Option 2)
4. Mark task as complete (Option 6)
5. Search tasks (Option 7)
6. Sort by priority (Option 8)

### Address Book Example

1. Start the application  
2. Add a new contact (Option 1):
   - Name: "John Doe"
   - Phone: "1234567890"
   - Email: "john.doe@example.com"
   - Address: "123 Main St"
   - Category: Family
3. View all contacts (Option 2)
4. Search contacts (Option 3)
5. Update contact (Option 4)
6. View statistics (Option 7)

---

## 📂 Project Structure

### TaskManager-Java/
```
├── Task.java              # Model
├── TaskView.java          # View
├── TaskController.java    # Controller
├── Main.java             # Entry point
└── README.md             # Documentation
```

### TaskManager-Maven/
```
├── pom.xml               # Maven configuration
├── src/main/java/com/taskmanager/
│   ├── Main.java         # Entry point
│   ├── model/
│   │   └── Task.java     # Model
│   ├── view/
│   │   └── TaskView.java # View
│   └── controller/
│       └── TaskController.java # Controller
└── README.md             # Documentation
```

### AddressBook-Java/
```
├── Contact.java           # Model
├── ContactView.java       # View
├── ContactController.java # Controller
├── Main.java             # Entry point
└── README.md             # Documentation
```

### AddressBook-Maven/
```
├── pom.xml               # Maven configuration
├── src/main/java/com/addressbook/
│   ├── Main.java         # Entry point
│   ├── model/
│   │   └── Contact.java  # Model
│   ├── view/
│   │   └── ContactView.java # View
│   └── controller/
│       └── ContactController.java # Controller
└── README.md             # Documentation
```

---

---

## 🎨 Design Patterns

- **MVC Pattern**: Clear separation of concerns
- **Separation of Concerns**: Each component has a single responsibility
- **Stream API**: Modern Java functional programming for data manipulation
- **Package Organization** (Maven versions): Proper modular structure

## 📊 Summary

| Project | Plain Java | Maven |
|---------|-----------|-------|
| Task Manager | ✅ TaskManager-Java | ✅ TaskManager-Maven |
| Address Book | ✅ AddressBook-Java | ✅ AddressBook-Maven |

**Total: 4 complete MVC applications**

---

## 👨‍💻 Author

Created for Advanced Java Programming (AJP) Class Assignment

## 📝 Notes

- Both versions of each application have identical functionality
- Maven versions include proper package structure
- All implementations include comprehensive error handling
- Console-based UI with visual formatting
- Date format: dd-MM-yyyy (Task Manager), dd-MM-yyyy HH:mm (Address Book)

---

## 🚀 Quick Start Guide

### For Plain Java Versions:
1. Navigate to the project folder
2. Compile: `javac *.java`
3. Run: `java Main`

### For Maven Versions:
1. Navigate to the project folder
2. Compile: `mvn clean compile`
3. Run: `mvn exec:java -Dexec.mainClass="<package>.Main"`
4. Or package and run: `mvn package && java -jar target/<project>-1.0.0.jar`
