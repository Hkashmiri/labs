# Part A (In Class)

### Lab: Create and Test the `ToDoItem` and `ToDoList` Classes

**Objective**: To understand encapsulation, constructors, getters, setters, collections (arrays), and unit testing in Java using JUnit 5.

#### Part 1: Creating the ToDoItem Class

1. **Setting Up Your Project**:
    - Create a new Java project named `ToDoListApp`.
    - Inside this project, create a package named `model`.

2. **Creating the ToDoItem Class**:
    - Inside the `model` package, create a new class named `ToDoItem`.

3. **Adding Fields**:
   Add the following private fields to the `ToDoItem` class:
    ```java
    private String name;
    private boolean isDone;
    private String description;
    ```

4. **Adding a Parameterized Constructor**:
    ```java
    public ToDoItem(String name, String description) {
        this.name = name;
        this.isDone = false;  // By default, tasks are not done when created
        this.description = description;
    }
    ```

5. **Creating Getters and Setters**:
   For each field, generate (or manually create) its corresponding getter and setter:
    ```java
    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public boolean isDone() {
        return isDone;
    }

    public void setDone(boolean isDone) {
        this.isDone = isDone;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }
    ```

#### Part 2: Creating the ToDoList Class

1. **Creating the ToDoList Class**:
    - In the same package (`model`), create a new class named `ToDoList`.

2. **Adding Fields**:
    - Add a private field to store the list of `ToDoItem` objects using an array:
    ```java
    private ToDoItem[] items;
    private int count; // To keep track of the number of items in the list
    ```

3. **Constructor for ToDoList**:
    - Initialize the array in the constructor, with a maximum size for simplicity:
    ```java
    public ToDoList(int maxSize) {
        items = new ToDoItem[maxSize];
        count = 0;
    }
    ```

4. **Adding Methods**:
    - **Add a ToDoItem**:
    ```java
    public void addItem(ToDoItem item) {
        if (count < items.length) {
            items[count] = item;
            count++;
        }
    }
    ```

    - **Complete a ToDoItem**:
    - Mark an item as completed using its index:
    ```java
    public void completeItem(int index) {
        if (index >= 0 && index < count) {
            items[index].setDone(true);
        }
    }
    ```

    - **View all ToDoItems**:
    ```java
    public ToDoItem[] getItems() {
        return items;
    }
    ```

#### Part 3: Testing the ToDoItem and ToDoList Classes

1. **Setting Up the Test**:
    - Create a package named `test`.
    - Inside the `test` package, create two new test classes: `ToDoItemTest` and `ToDoListTest`.

2. **Writing Tests for ToDoItem**:
   Use JUnit 5 to create unit tests for `ToDoItem`. Example test cases include testing getters, setters, and the constructor.
    ```java
    @Test
    public void testToDoItemConstructor() {
        ToDoItem item = new ToDoItem("Buy groceries", "Buy milk and bread");
        assertEquals("Buy groceries", item.getName());
        assertEquals("Buy milk and bread", item.getDescription());
        assertFalse(item.isDone());
    }

    @Test
    public void testToDoItemSetters() {
        ToDoItem item = new ToDoItem("Task", "Description");
        item.setName("New Task");
        assertEquals("New Task", item.getName());

        item.setDone(true);
        assertTrue(item.isDone());
    }
    ```

3. **Writing Tests for ToDoList**:
   Write test cases to ensure the correct functionality of `ToDoList`, including adding and completing tasks.
    ```java
    @Test
    public void testAddItem() {
        ToDoList list = new ToDoList(5);
        ToDoItem item = new ToDoItem("Do laundry", "Wash clothes");
        list.addItem(item);
        
        assertEquals("Do laundry", list.getItems()[0].getName());
    }

    @Test
    public void testCompleteItem() {
        ToDoList list = new ToDoList(5);
        ToDoItem item = new ToDoItem("Clean room", "Organize and dust");
        list.addItem(item);
        list.completeItem(0);

        assertTrue(list.getItems()[0].isDone());
    }
    ```

#### UML Representation

Here’s a simple UML diagram for the `ToDoItem` and `ToDoList` classes:

Here is the updated UML representation with the classes on separate lines:

```
+---------------------+              
|      ToDoItem       |              
+---------------------+              
- name : String                      
- isDone : boolean                   
- description : String               
+---------------------+              
+ ToDoItem(name: String, description: String) 
+ getName() : String                 
+ setName(name: String) : void       
+ isDone() : boolean                 
+ setDone(isDone: boolean) : void    
+ getDescription() : String          
+ setDescription(description: String): void 
+---------------------+              

+----------------------+
|      ToDoList         |
+----------------------+
- items : ToDoItem[]
- count : int
+----------------------+
+ ToDoList(maxSize: int)
+ addItem(item: ToDoItem) : void
+ completeItem(index: int) : void
+ getItems() : ToDoItem[]
+----------------------+
``` 

#### Summary

In this lab, you will:

- Create a `ToDoItem` class with private fields and appropriate methods.
- Create a `ToDoList` class to manage `ToDoItem` objects using an array.
- Write unit tests using JUnit 5 to ensure the correctness of your classes.

--- 

# Part B (Homework)

### Lab: Create and Test the `PhoneNumber` and `PhoneBook` Classes

**Objective**: To understand encapsulation, constructors, arrays, methods, and unit testing in Java using JUnit 5.

#### Part 1: Creating the PhoneNumber Class

1. **Setting Up Your Project**:
    - Create a new Java project named `PhoneBookApp`.
    - Inside this project, create a package named `model`.

2. **Creating the PhoneNumber Class**:
    - Inside the `model` package, create a class named `PhoneNumber`.

3. **Adding Fields**:
    - Define private fields to store the contact's name and phone number.

4. **Adding a Parameterized Constructor**:
    - Create a constructor to initialize the contact's name and phone number when an instance of `PhoneNumber` is created.

5. **Creating Getters and Setters**:
    - Provide getter and setter methods for both fields to allow controlled access and modification of the contact’s name and phone number.

#### Part 2: Creating the PhoneBook Class

1. **Creating the PhoneBook Class**:
    - In the same package (`model`), create a class named `PhoneBook`.

2. **Adding Fields**:
    - Define an array to hold multiple `PhoneNumber` objects and a counter to track how many contacts are added.

3. **Constructor for PhoneBook**:
    - Initialize the array of contacts in the constructor, specifying a maximum size for the phone book.

4. **Adding Methods**:
    - **Add a Contact**: Create a method to add a new contact to the phone book.
    - **Search a Contact by Name**: Add a method to search for a contact by name within the phone book.
    - **Get All Contacts**: Create a method to retrieve all the stored contacts in the phone book.

#### Part 3: Testing the PhoneNumber and PhoneBook Classes

1. **Setting Up the Test**:
    - Create a new package named `test` for unit tests.
    - Inside this package, create two test classes: `PhoneNumberTest` and `PhoneBookTest`.

2. **Writing Tests for PhoneNumber**:
    - Use JUnit 5 to test the `PhoneNumber` class, ensuring that the constructor, getters, and setters function as expected.

3. **Writing Tests for PhoneBook**:
    - Write test cases to verify that contacts can be added to the phone book and searched by name. Ensure that retrieving all contacts also works as intended.

#### UML Representation

Here’s a simple UML diagram for the `PhoneNumber` and `PhoneBook` classes:

```
+---------------------+              
|    PhoneNumber      |              
+---------------------+              
- contactName : String               
- phoneNumber : String               
+---------------------+              
+ PhoneNumber(contactName: String, phoneNumber: String)
+ getContactName() : String           
+ setContactName(contactName: String) : void
+ getPhoneNumber() : String           
+ setPhoneNumber(phoneNumber: String): void 
+---------------------+              

+----------------------+
|     PhoneBook         |
+----------------------+
- contacts : PhoneNumber[]
- count : int
+----------------------+
+ PhoneBook(maxSize: int)
+ addContact(contact: PhoneNumber) : void
+ searchByName(name: String) : PhoneNumber
+ getAllContacts() : PhoneNumber[]
+----------------------+
```

#### Summary

In this lab, you will:

- Create a `PhoneNumber` class to store a contact's name and phone number.
- Create a `PhoneBook` class to manage a list of `PhoneNumber` objects using an array.
- Implement and test functionality for adding, searching, and retrieving contacts using JUnit 5.

--- 
