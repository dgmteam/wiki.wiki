Cần có cơ chế tracking user actions, với mục đích để tracking user behaviour, user usage và để handle trạng thái của các items hướng đến từng users.
Thiết kế cơ bản bao gồm 1 table:
```
UserAction
* Id
* UserId
* ActionType: [ Seen, View (tương đương với Read),  ... ]
* TargetId
* ActionTarget: [ Notification, Conversation, Message, CourseItem, DiscussionBoard, ... ]
* ActionTime
```

Khi cần thiết phải query trạng thái của 1 item, ví dụ Message là Read hay Unread, thì có thể check với UserId, TargetId, ActionTarget, nếu đã có record là View thì có nghĩa là Read, còn chưa có record View thì có nghĩa là Unread.
Khi sử dụng tracking UserActions, sẽ làm hệ thống có thể tracking trạng thái theo nhiều phương án, ví dụ cùng một bài toán trên, có thể track the Conversation, với Id là X → sẽ có message unread nếu thời gian createdDate của một số X các messages trong conversation này muộn hơn thời gian cuối cùng mà User viewed Conversation X.