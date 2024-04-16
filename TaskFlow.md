# Task Flow
![CommunicationImage](./images/CommunicationImage.png)

The basic flow of sending and receiving messages is as follows.

```mermaid
sequenceDiagram
participant Customer as Interactive Customer Service<br/>( Customer )
participant Robot as Robot Controller( Robot )
loop Always sent at regular intervals
  Customer-)Robot: Robot Status
end
loop Until I_am_ready is returned
  Customer->>+Robot: Are_you_ready?
end
Robot--)-Customer: I_am_ready
Customer-)Robot: Instruction Message
opt Exists image
Customer-)Robot: Instruction Image
end
loop
  Robot->>+Customer: Question
  Customer--)-Robot: Answer(Yes/No)
end
Robot-)Customer: take_item
activate Customer
Note right of Customer: Take item from shelves
deactivate Customer
Robot->>+Customer: give_item
Note right of Customer: Judgment
Customer--)-Robot: Task_succeeded / Task_failed
```

The flow of the competition is as follows.
1. Launch the robot controller, the rosbridge server, etc on Ubuntu side.
1. Once the Interactive Customer Service is executed on the Windows side, the first session is started.
1. First, the robot controller must return **"I_am_ready"** in response to **"Are_you_ready?"**.
1. The customer sends an instruction message to the robot.  
(An instruction image may also be sent.)
1. The robot can ask questions to the customer, and the customer can respond with **"Yes"**, **"No"**, or **"I don't know"**.
1. When the robot identifies the item the customer wants, use the **"take_item"** message to get the item.
1. Finally, the robot uses the **"give_item"** message to pass the item to the customer.  
Then, a judgment is made on whether the product is correct or not.
1. If all sessions have not been finished, return to step 3.

- The robot can also send the next message to the customer without waiting for a reply from the customer.  
However, the next message cannot be sent until the first message has been spoken.
- The robot can also ask the customer questions after taking an item from the shelf.
- The robot can also take another item off the shelf when it is holding an item.
- If the task ends (successfully or failed): If all sessions have not been finished, the customer sends a **"Task_succeeded "** or **"Task_failed "** message to the robot to start the next session.  
If all sessions are finished, the customer sends a **"Mission_complete"** message.
- If the time limit has passed: The customer sends the **"Task_failed"** message to the robot.
- The robot can send a **"Give_up"** message if it determines that completing the task is impossible. In that case, the task is aborted and **"Task_failed"** message is sent.
