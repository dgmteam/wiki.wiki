Anh nghĩ bọn em nên dành thời gian để xây dựng lại code base của Android từ đầu, ngừng sử dụng code có sẵn từ các project trước, vì nó đang gặp phải một số vấn đề khá lớn. Sau đây là một số vấn đề đang gặp phải:
------------

1. Sử dụng quá nhiều base class, lưu ý việc sử dụng BaseClass là nó cần phải là những thứ rất thiết thực và các class kế thừa cần sử dụng gần như toàn bộ các methods được sử dụng bởi Base. Chứ Base không phải là nơi chưa utilitiy function.. Ví dụ như:
- `protected void setNotificationMessage(String message)`: Cái này chỉ có thể là dạng utilitiy method.
- `public void pullToRefresh()`
- `public void hasInternet()`

Việc sử dụng nhiều baseClass và quá nhiều logic BaseClass sẽ làm code base rất khó hiểu và thiếu độ flexible cần thiết. Truyền đạt cho người mới hoặc lâu lâu đọc lại sẽ cảm thấy rất mất thời gian.

2. Bỏ convention private có chữ m ở trước đi. Không cần thiết nữa, giờ IDE phát triển hết rồi, ai nhìn chả biết nó là Private mà phải m... Kiểu này xưa quá rồi.

3. Cần phải handle action riêng biệt, chứ không thể handle = 1 function, và dùng switch case được.

```
@OnClick({R.id.im_back, R.id.btn_save})
void onClick(View view) {
	switch (view.getId()) {
		case R.id.im_back:
			finish();
			break;
		case R.id.btn_save:
			loadData();
			break;

	}
}
```

4. Tạo ra static variable hay gì đó để có thể shorthand rất nhiều thứ, ví dụ như
````
RetrofitInstance.getInstance().retrofit.create(ConnectUserAPI.class)...
```
Có thể nào đặt 1 static global variable nào là
```
AuthorizationApi...
```
hoặc cùng lắm là
```
Api.Authorization...
Api.User...
```
hoặc cách tốt nhất đối với ngôn ngữ lập trình OOP như Java là sử dụng Dependency Injection. Bọn em có thể nghiên cứu thư viện Dagger.

5. Khi viết Utility functions, chú ý là viết Utils cho những cái gì rất generic, ví dụ như: trim cho String, hoặc removeHtmlTags cho string, gì gì đó. Chứ những thứ rất đặc biệt, thì cần phải đặt thành service riêng, ví dụ: 2 function như `getUser` , `storeUser` nên là 1 service riêng.

6. Mấy class như này `RequestResetPassword` không thể gọi là service... nó chỉ là 1 Object

7. Models / Objects: Hiện anh thấy cái này rất vô lý vì Java không có support Property, nên cân nhắc việc sử dụng Getter, Setter như thế nào cho hợp lý. Tất cả các Object / Model hiện tại, nếu không phải là do Library sử dụng yêu cầu để binding thì remove tất cả Getter, Setter đi, sử dụng Public variable cho đẹp.

8. Theo quan điểm của anh bọn em nên ngừng sử dụng Model cho từng loại Object như User / PressConference -> vì nó chỉ có ý nghĩa khi bọn em sử dụng Model này và lưu xuống Database của máy. Các model của bọn em sẽ đúng hơn là ViewModel do API trả xuống, vì vậy thường nó sẽ đi theo từng màn hình mà bọn em query.

9. Variable / method name nhiều chỗ chưa hợp lý. Quản lý text còn lộn xộn, sau này sẽ không thể support được đa ngôn ngữ.