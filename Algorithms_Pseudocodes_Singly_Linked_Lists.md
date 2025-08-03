# Singly Linked Lists Algorithms and Pseudocodes:

---
### **Assume Node Structure:**

```
Structure Node:
    data
    next
```

### **Assume head is a global or passed pointer to the first node of the list.**

---

### **a) Insert at Beginning**

```
Function insertAtBeginning(value):
    Create newNode with data = value
    newNode.next = head
    head = newNode
```

---

### **b) Insert at End**

```
Function insertAtEnd(value):
    Create newNode with data = value, next = NULL
    If head == NULL:
        head = newNode
    Else:
        temp = head
        While temp.next != NULL:
            temp = temp.next
        temp.next = newNode
```

---

### **c) Insert After a Given Node**

```
Function insertAfter(targetValue, value):
    temp = head
    While temp != NULL and temp.data != targetValue:
        temp = temp.next
    If temp == NULL:
        Print "Target not found"
    Else:
        Create newNode with data = value
        newNode.next = temp.next
        temp.next = newNode
```

---

### **d) Insert Before a Given Node**

```
Function insertBefore(targetValue, value):
    If head == NULL:
        Print "List is empty"
        Return
    If head.data == targetValue:
        insertAtBeginning(value)
        Return
    temp = head
    While temp.next != NULL and temp.next.data != targetValue:
        temp = temp.next
    If temp.next == NULL:
        Print "Target not found"
    Else:
        Create newNode with data = value
        newNode.next = temp.next
        temp.next = newNode
```

---

### **e) Delete from Beginning**

```
Function deleteFromBeginning():
    If head == NULL:
        Print "List is empty"
    Else:
        temp = head
        head = head.next
        Free temp
```

---

### **f) Delete from End**

```
Function deleteFromEnd():
    If head == NULL:
        Print "List is empty"
    Else If head.next == NULL:
        Free head
        head = NULL
    Else:
        temp = head
        While temp.next.next != NULL:
            temp = temp.next
        Free temp.next
        temp.next = NULL
```

---

### **g) Delete Node After a Given Node**

```
Function deleteAfter(targetValue):
    temp = head
    While temp != NULL and temp.data != targetValue:
        temp = temp.next
    If temp == NULL or temp.next == NULL:
        Print "No node to delete after target"
    Else:
        nodeToDelete = temp.next
        temp.next = nodeToDelete.next
        Free nodeToDelete
```

---

### **h) Traverse and Display List**

```
Function traverse():
    temp = head
    While temp != NULL:
        Print temp.data
        temp = temp.next
```

---

### **i) Search for an Element**

```
Function search(value):
    temp = head
    position = 1
    While temp != NULL:
        If temp.data == value:
            Print "Found at position", position
            Return
        temp = temp.next
        position += 1
    Print "Element not found"
```

---

### **j) Count Number of Nodes**

```
Function countNodes():
    count = 0
    temp = head
    While temp != NULL:
        count += 1
        temp = temp.next
    Return count
```

---

### **k) Reverse Singly Linked List**

```
Function reverse():
    prev = NULL
    curr = head
    While curr != NULL:
        nextNode = curr.next
        curr.next = prev
        prev = curr
        curr = nextNode
    head = prev
```

---
