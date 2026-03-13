# Student-details-
Practice program 
class Node:
    def __init__(self, sid, name, marks):
        self.sid = sid
        self.name = name
        self.marks = marks
        self.next = None
head = None 
def insert(sid, name, marks):
    global head
    new_node = Node(sid, name, marks)
    if not head:
        head = new_node
    else:
        temp = head
        while temp.next:
            temp = temp.next
        temp.next = new_node
    print "Student added:", name
def delete(sid):
    global head
    temp = head
    if temp and temp.sid == sid:
        head = temp.next
print "Student deleted:", temp.name
        return
    prev = None
    while temp and temp.sid != sid:
        prev = temp
        temp = temp.next
    if temp is None:
        print "Student ID not found"
        return
    prev.next = temp.next
    print "Student deleted:", temp.name
def display():
    if not head:
        print "No student records"
        return
    temp = head
    print "\nID   Name   Marks"
    while temp:
        print temp.sid, temp.name, temp.marks
        temp = temp.next
while True:
    print "\n1.Add  2.Delete  3.Display  4.Exit"
    choice = int(raw_input("Enter choice: "))
    if choice == 1:
        sid = raw_input("Enter ID: ")
        name = raw_input("Enter Name: ")
        marks = raw_input("Enter Marks: ")
        insert(sid, name, marks)
elif choice == 2:
        sid = raw_input("Enter ID to delete: ")
        delete(sid)
    elif choice == 3:
        display()
    elif choice == 4:
        print "Exiting..."
        break
    else:
        print "Invalid choice"
 Output :
 Enter choice: 1
Enter ID: 101
Enter Name: Ravi
Enter Marks: 85
Student added: Ravi

Enter choice: 1
Enter ID: 102
Enter Name: Priya
Enter Marks: 90
Student added: Priya

Enter choice: 3
ID   Name   Marks
101 Ravi 85
102 Priya 90

Enter choice: 2
Enter ID to delete: 101
Student deleted: Ravi

Enter choice: 3
ID   Name   Marks
102 Priya 90
