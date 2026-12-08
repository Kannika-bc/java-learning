

    class DoublyLinkedList {
    class Node {
        int data;
        Node prev;
        Node next;

        Node(int data) {
            this.data = data;
            this.prev = null;
            this.next = null;
        }
    }

    Node head;
    Node tail;

    // 1. Insert at Beginning
    // Time Complexity: O(1)
    public void insertAtBeginning(int data) {

        Node newNode = new Node(data);

        if (head == null) {
            head = tail = newNode;
            return;
        }

        newNode.next = head;
        head.prev = newNode;
        head = newNode;
    }

    // 2. Insert at End
    // Time Complexity: O(1)
    public void insertAtEnd(int data) {

        Node newNode = new Node(data);

        if (head == null) {
            head = tail = newNode;
            return;
        }

        tail.next = newNode;
        newNode.prev = tail;
        tail = newNode;
    }

    // 3. Insert at Specific Position (1-based)
    // Time Complexity: O(n)
    public void insertAtPosition(int data, int position) {

        if (position < 1) return;

        if (position == 1) {
            insertAtBeginning(data);
            return;
        }

        Node temp = head;

        for (int i = 1; i < position - 1; i++) {
            if (temp == null) return;
            temp = temp.next;
        }

        if (temp == null) return;

        if (temp == tail) {
            insertAtEnd(data);
            return;
        }

        Node newNode = new Node(data);

        newNode.next = temp.next;
        newNode.prev = temp;

        temp.next.prev = newNode;
        temp.next = newNode;
    }

    // 4. Delete at Beginning
    // Time Complexity: O(1)
    public void deleteAtBeginning() {

        if (head == null) return;

        if (head == tail) {
            head = tail = null;
            return;
        }

        head = head.next;
        head.prev = null;
    }

    // 5. Delete at End
    // Time Complexity: O(1)
    public void deleteAtEnd() {

        if (tail == null) return;

        if (head == tail) {
            head = tail = null;
            return;
        }

        tail = tail.prev;
        tail.next = null;
    }

    // 6. Delete at Specific Position (1-based)
    // Time Complexity: O(n)
    public void deleteAtPosition(int position) {

        if (head == null || position < 1) return;

        if (position == 1) {
            deleteAtBeginning();
            return;
        }

        Node temp = head;

        for (int i = 1; i < position; i++) {
            if (temp == null) return;
            temp = temp.next;
        }

        if (temp == null) return;

        if (temp == tail) {
            deleteAtEnd();
            return;
        }

        temp.prev.next = temp.next;
        temp.next.prev = temp.prev;
    }

    // 7. Search an Element
    // Time Complexity: O(n)
    public boolean search(int key) {

        Node temp = head;

        while (temp != null) {
            if (temp.data == key) {
                return true;
            }

            temp = temp.next;
        }

        return false;
    }

    // 8. Display Forward
    // Time Complexity: O(n)
    public void displayForward() {

        Node temp = head;

        while (temp != null) {
            System.out.print(temp.data + " <-> ");
            temp = temp.next;
        }

        System.out.println("null");
    }

    // 9. Display Backward
    // Time Complexity: O(n)
    public void displayBackward() {

        Node temp = tail;

        while (temp != null) {
            System.out.print(temp.data + " <-> ");
            temp = temp.prev;
        }

        System.out.println("null");
    }

    // 10. Find Length
    // Time Complexity: O(n)
    public int getLength() {

        int count = 0;
        Node temp = head;

        while (temp != null) {
            count++;
            temp = temp.next;
        }

        return count;
    }

    // Main Method
    public static void main(String[] args) {

        DoublyLinkedList dll = new DoublyLinkedList();

        dll.insertAtBeginning(20);
        dll.insertAtBeginning(10);
        dll.insertAtEnd(30);
        dll.insertAtEnd(40);

        dll.displayForward();

        dll.insertAtPosition(25, 3);
        dll.displayForward();

        dll.deleteAtBeginning();
        dll.displayForward();

        dll.deleteAtEnd();
        dll.displayForward();

        dll.deleteAtPosition(2);
        dll.displayForward();

        dll.displayBackward();

        System.out.println("Search 30: " + dll.search(30));

        System.out.println("Length: " + dll.getLength());
    }}
