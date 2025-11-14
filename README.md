import os
from collections import deque

# =========================
# Directory for real files
# =========================
BASE_DIR = "SimulatedFiles"
os.makedirs(BASE_DIR, exist_ok=True)

# =========================
# Linked List for Files
# =========================
class FileNode:
    def __init__(self, name, size, ftype):
        self.name = name
        self.size = size
        self.ftype = ftype
        self.next = None

class FileLinkedList:
    def __init__(self):
        self.head = None

    def add_file(self, name, size, ftype):
        # Create real file
        filepath = os.path.join(BASE_DIR, name)
        with open(filepath, 'w') as f:
            f.write(f"File: {name}\nSize: {size} KB\nType: {ftype}\n")
        # Add to linked list
        new_node = FileNode(name, size, ftype)
        new_node.next = self.head
        self.head = new_node
        print(f"File '{name}' added successfully in '{BASE_DIR}'.")

    def display_files(self):
        temp = self.head
        if not temp:
            print("No files available.")
            return
        print("\nName\tSize(KB)\tType")
        print("-"*30)
        while temp:
            print(f"{temp.name}\t{temp.size}\t{temp.ftype}")
            temp = temp.next

    def delete_file(self, name):
        # Delete real file
        filepath = os.path.join(BASE_DIR, name)
        if os.path.exists(filepath):
            os.remove(filepath)
        # Delete from linked list
        temp = self.head
        prev = None
        while temp:
            if temp.name == name:
                if prev:
                    prev.next = temp.next
                else:
                    self.head = temp.next
                print(f"File '{name}' deleted successfully.")
                return True
            prev = temp
            temp = temp.next
        print(f"File '{name}' not found in list.")
        return False

    def search_file(self, name):
        temp = self.head
        while temp:
            if temp.name == name:
                print(f"Found: {temp.name}, Size: {temp.size} KB, Type: {temp.ftype}")
                return True
            temp = temp.next
        print(f"File '{name}' not found.")
        return False

    # Merge Sort for Linked List
    def sort_files(self, by='name'):
        self.head = self._merge_sort(self.head, by)

    def _merge_sort(self, head, by):
        if not head or not head.next:
            return head
        mid = self._get_middle(head)
        next_to_mid = mid.next
        mid.next = None
        left = self._merge_sort(head, by)
        right = self._merge_sort(next_to_mid, by)
        return self._sorted_merge(left, right, by)

    def _get_middle(self, head):
        slow = head
        fast = head
        while fast.next and fast.next.next:
            slow = slow.next
            fast = fast.next.next
        return slow

    def _sorted_merge(self, a, b, by):
        if not a:
            return b
        if not b:
            return a
        if (by == 'name' and a.name.lower() <= b.name.lower()) or (by == 'size' and int(a.size) <= int(b.size)):
            result = a
            result.next = self._sorted_merge(a.next, b, by)
        else:
            result = b
            result.next = self._sorted_merge(a, b.next, by)
        return result

# =========================
# Stack for Undo/Redo
# =========================
class Stack:
    def __init__(self):
        self.stack = []

    def push(self, action):
        self.stack.append(action)

    def pop(self):
        if self.stack:
            return self.stack.pop()
        return None

# =========================
# Queue for File Uploads
# =========================
file_queue = deque()

# =========================
# BST for File Hierarchy
# =========================
class FileBSTNode:
    def __init__(self, name):
        self.name = name
        self.left = None
        self.right = None

def insert_bst(root, name):
    if not root:
        return FileBSTNode(name)
    if name.lower() < root.name.lower():
        root.left = insert_bst(root.left, name)
    else:
        root.right = insert_bst(root.right, name)
    return root

def inorder_bst(root):
    if root:
        inorder_bst(root.left)
        print(root.name)
        inorder_bst(root.right)

# =========================
# Hash Table for Search
# =========================
class FileHashTable:
    def __init__(self):
        self.table = {}

    def add(self, name, node):
        self.table[name.lower()] = node

    def search(self, name):
        node = self.table.get(name.lower())
        if node:
            print(f"Found in hash table: {node.name}, Size: {node.size}, Type: {node.ftype}")
            return True
        print(f"'{name}' not found in hash table.")
        return False

# =========================
# Main Program
# =========================
files = FileLinkedList()
undo_stack = Stack()
redo_stack = Stack()
bst_root = None
hash_table = FileHashTable()

def menu():
    print("\n=== File Management System ===")
    print("1. Add File")
    print("2. Display Files")
    print("3. Delete File")
    print("4. Undo Last Action")
    print("5. Redo Last Action")
    print("6. Search File")
    print("7. Sort Files")
    print("8. Add File to Upload Queue")
    print("9. Process Upload Queue")
    print("10. Display File Hierarchy (BST)")
    print("11. Exit")

while True:
    menu()
    choice = input("Enter your choice: ")
    
    if choice == "1":
        name = input("Enter filename (with extension): ")
        size = input("Enter file size (KB): ")
        ftype = input("Enter file type (txt, jpg, etc.): ")
        files.add_file(name, size, ftype)
        undo_stack.push(f"delete:{name}")
        bst_root = insert_bst(bst_root, name)
        hash_table.add(name, FileNode(name, size, ftype))

    elif choice == "2":
        files.display_files()

    elif choice == "3":
        name = input("Enter filename to delete: ")
        deleted = files.delete_file(name)
        if deleted:
            undo_stack.push(f"add:{name}")
            redo_stack.push(f"add:{name}")

    elif choice == "4":
        action = undo_stack.pop()
        if not action:
            print("Nothing to undo.")
        else:
            cmd, name = action.split(":")
            if cmd == "delete":
                files.delete_file(name)
            elif cmd == "add":
                size = input(f"Re-enter size for '{name}' (KB): ")
                ftype = input(f"Re-enter type for '{name}': ")
                files.add_file(name, size, ftype)
                bst_root = insert_bst(bst_root, name)
                hash_table.add(name, FileNode(name, size, ftype))
                redo_stack.push(f"delete:{name}")

    elif choice == "5":
        action = redo_stack.pop()
        if not action:
            print("Nothing to redo.")
        else:
            cmd, name = action.split(":")
            if cmd == "delete":
                files.delete_file(name)
            elif cmd == "add":
                size = input(f"Re-enter size for '{name}' (KB): ")
                ftype = input(f"Re-enter type for '{name}': ")
                files.add_file(name, size, ftype)
                bst_root = insert_bst(bst_root, name)
                hash_table.add(name, FileNode(name, size, ftype))

    elif choice == "6":
        name = input("Enter filename to search: ")
        files.search_file(name)
        hash_table.search(name)

    elif choice == "7":
        by = input("Sort by 'name' or 'size': ").lower()
        files.sort_files(by)
        print(f"Files sorted by {by} successfully.")

    elif choice == "8":
        name = input("Enter filename to add to upload queue: ")
        file_queue.append(name)
        print(f"'{name}' added to upload queue.")

    elif choice == "9":
        if file_queue:
            next_file = file_queue.popleft()
            print(f"Uploading '{next_file}'...")
        else:
            print("Upload queue is empty.")

    elif choice == "10":
        print("\n-- File Hierarchy (BST) --")
        inorder_bst(bst_root)

    elif choice == "11":
        print("Exiting system. Goodbye!")
        break

    else:
        print("Invalid choice. Try again.")
# file-management-system
A File Management System (FMS) is a component of the operating system that helps users store, organize, access, and manage files on storage devices. It provides a structured way to create, name, retrieve, modify, and delete files using folders and directories. The system ensures data security through permissions.
