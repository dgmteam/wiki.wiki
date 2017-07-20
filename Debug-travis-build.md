Đôi khi build lỗi trên travis mà không thể tái hiện được trên môi trường local development, buộc phải chui vào máy ảo travis để xem.

Trên trang build của travis có nút debug build, click vào.

![alt text](https://s3-ap-southeast-1.amazonaws.com/kipalog.com/wim3kdvm7k_image.png)

Chờ một lúc, nên kiên nhẫn vì nó tương đối lâu, chúng ta nhận được một địa chỉ ssh.

![alt text](https://s3-ap-southeast-1.amazonaws.com/kipalog.com/ekw8owpnzu_image.png)

Mở terminal ưa thích của bạn lên, paste dòng ssh vào (tất nhiên phải có ssh client trước), terminal (sau một khoảng thời gian ngắn) sẽ được attach vào một tmux session trên máy build của travis.

![alt text](https://s3-ap-southeast-1.amazonaws.com/kipalog.com/ah0yr4b5a6_Screenshot%20from%202017-07-19%2011-56-38.png)

Ok, bây giờ chỉ còn việc chạy loanh quanh và tìm hiểu thôi.

**NOTE**: tmux là một terminal có khả năng bảo lưu session, tức là với các terminal khác khi đóng terminal thì các lệnh đang chạy sẽ bị interrupt nhưng tmux thì không. Bạn có thể truy cập lại bất kỳ lúc nào.

Tìm hiểu thêm về tmux ở [đây](https://kipalog.com/posts/Nghich-tmux)

