# Queue in C++

### Introduction

A **Queue** is a linear data structure that follows the **FIFO (First In, First Out)** principle: the first element inserted is the first to be removed.
It contrasts with a **stack**, which follows **LIFO (Last In, First Out)**.

---

## Key Concepts

* **Front:** Position of the element to be removed (oldest element).
* **Rear:** Position where the next element will be inserted.
* **Enqueue:** Adds an element at the rear.
* **Dequeue:** Removes an element from the front.
* **Display:** Shows all elements in the queue.

---

## Characteristics

* **Sequential Processing:** Elements are handled in order of arrival.
* **Restricted Operations:** Insertions at rear, deletions at front only.
* **Overflow:** Occurs when the queue is full.
* **Underflow:** Occurs when the queue is empty.

---

## Types of Queues

1. **Simple (Linear) Queue:** Insert at rear, delete from front.
2. **Circular Queue:** Solves space wastage of linear queues.
3. **Priority Queue:** Dequeue based on priority rather than order.
4. **Deque (Double-Ended Queue):** Allows insertion and deletion from both ends.

---

## Stack vs Queue

| Feature      | Stack (LIFO)         | Queue (FIFO)          |
| ------------ | -------------------- | --------------------- |
| Insertion    | At the top           | At the rear           |
| Deletion     | From the top         | From the front        |
| Access Order | Last in, first out   | First in, first out   |
| Use Cases    | Function calls, undo | Scheduling, buffering |

---

## Program Summary

* Implements a **simple queue using arrays**.
* Supports **enqueue, dequeue, and display** operations.
* Handles **overflow** and **underflow** conditions.

---

## Algorithm

**Initialization:**
`front = -1, rear = -1`

**Enqueue(value):**

1. If `rear == SIZE - 1`, print `"Overflow"`.
2. Else, increment `rear`, insert `value` into `arr[rear]`.
3. If `front == -1`, set `front = 0`.

**Dequeue():**

1. If `front == -1` OR `front > rear`, print `"Underflow"`.
2. Else, remove `arr[front]` and increment `front`.

**Display():**

1. If queue is empty, print `"Queue is empty"`.
2. Else, traverse from `front` to `rear` and print elements.

---

## Conclusion

* **FIFO principle** is effectively demonstrated.
* **Overflow** occurs when inserting into a full queue.
* **Underflow** occurs when removing from an empty queue.
* Class-based implementation in C++ improves modularity and encapsulation.

**Applications:**

* CPU scheduling in operating systems
* Printer queue management
* Buffering in network communications
* Task scheduling systems

Queues are vital for managing sequential tasks efficiently and ensuring smooth operation in both software and hardware systems.
