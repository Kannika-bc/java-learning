Reverse Singly Linked List (SLL) and Doubly Linked List (DLL)
We'll cover both approaches for each:
1. Stack approach – using extra space.
2. Optimised approach – reversing pointers in-place.
1. Reverse Singly Linked List (SLL)
Approach 1: Using Stack
Idea: Push all node values into a stack, then pop them and update the linked list values.
// Time Complexity: O(n)
// Space Complexity: O(n)

public Node reverseList(Node head) {

    Stack<Integer> st = new Stack<>();

    Node temp = head;

    // Push all values into stack
    while (temp != null) {
        st.push(temp.data);
        temp = temp.next;
    }

    temp = head;

    // Replace values using stack
    while (temp != null) {
        temp.data = st.pop();
        temp = temp.next;
    }

    return head;
}
Approach 2: Optimised (Three Pointers)
Optimal approach
Idea: Change the direction of every node's next pointer.

We use three pointers:
- prev – previous node.
- curr – current node.
- next – saves the next node before reversing the link.
Before:
10 -> 20 -> 30 -> 40 -> null
After:
40 -> 30 -> 20 -> 10 -> null
// Time Complexity: O(n)
// Space Complexity: O(1)

public Node reverseList(Node head) {

    Node prev = null;
    Node curr = head;

    while (curr != null) {

        Node next = curr.next;

        curr.next = prev;

        prev = curr;
        curr = next;
    }

    return prev;
}
Remember these three important lines:
curr.next = prev;
prev = curr;
curr = next;
2. Reverse Doubly Linked List (DLL)
In DLL, every node has two pointers:
class Node {
    int data;
    Node prev;
    Node next;
}
Approach 1: Using Stack
Idea: Push all node values into a stack and replace the values while popping.
// Time Complexity: O(n)
// Space Complexity: O(n)

public Node reverseDLL(Node head) {

    Stack<Integer> st = new Stack<>();

    Node temp = head;

    // Push all values
    while (temp != null) {
        st.push(temp.data);
        temp = temp.next;
    }

    temp = head;

    // Replace values
    while (temp != null) {
        temp.data = st.pop();
        temp = temp.next;
    }

    return head;
}
Approach 2: Optimised (Swap Prev and Next)
Optimal approach
Idea: In DLL, every node has both prev and next.

So instead of using three pointers, swap these two pointers for every node.

Before:
null <- 10 <-> 20 <-> 30 <-> 40 -> null
After:
null <- 40 <-> 30 <-> 20 <-> 10 -> null
// Time Complexity: O(n)
// Space Complexity: O(1)

public Node reverseDLL(Node head) {

    if (head == null) {
        return null;
    }

    Node current = head;
    Node temp = null;

    while (current != null) {

        // Swap prev and next
        temp = current.prev;
        current.prev = current.next;
        current.next = temp;

        // Move to next node in original direction
        current = current.prev;
    }

    // Update head
    if (temp != null) {
        head = temp.prev;
    }

    return head;
}
Important line:
current = current.prev;
Why prev instead of next?

Because we already swapped prev and next. The original next node is now stored in current.prev.
3. Complexity Comparison
Linked List	Approach	Time	Space
SLL	Stack	O(n)	O(n)
SLL	Three pointers	O(n)	O(1)
DLL	Stack	O(n)	O(n)
DLL	Swap pointers	O(n)	O(1)
4. Interview Understanding
Question	Answer
Why do we need three pointers in SLL?	To reverse links without losing the remaining list.
Why can't we move backwards in SLL?	SLL doesn't have a previous pointer.
Why is DLL reversal easier?	DLL has both previous and next pointers.
Which approach is optimal?	In-place pointer reversal for both.
What is the space complexity of optimal reversal?	O(1).
What does the reverse function return?	The new head of the linked list.
Important: The stack approaches above reverse the values, not the actual node connections. The optimised approaches reverse the actual links, which is generally what linked-list interview problems expect.

My suggestion: Master the SLL three-pointer approach first. It is one of the most important linked-list patterns for interviews.
