## Frontend

### Semantic HTML

Nói chung tư tưởng chính là viết các thẻ HTML có ngữ nghĩa, thể hiện ở việc chia tách rạch ròi giữa nội dung và hiển thị (content - presentation seperation), nội dung, do các thẻ HTML lo, còn hiển thị do CSS lo. Một đoạn text nằm trong thẻ `<h2>` bởi vì nó là tiêu đề cấp 2, chứ không phải vì ta muốn nó được viết to in đậm, luôn luôn là như thế. Như qua 2 sprint thì chúng ta có thể thấy layout thay đổi rất thường xuyên, nếu không giữ được sự độc lập giữa nội dung và thể hiện thì phải viết lại nhiều doạn HTML rất không đáng.

Để đạt được mục đích này, việc đầu tiên là không sử dụng các thẻ HTML dạng quy định cách hiể thị như `<b>`, `<i>`, `<br/>`, `<hr>` (2 thẻ này @anhnd rất hay dùng). Vấn đề ở đây là không thể nào biết `<br>` sẽ cách ra bao nhiêu, `<hr>` sẽ có màu gì. Nếu mai mẫu thiết kế quyết định không có gạch chân ở cuối form nữa thì đi xóa bao nhiêu cái hr cho vừa.

Nỗ lực thứ 2 là không thêm các nội dung không có nghĩa vào tag HTML, chẳng hạn, để đánh dấu một field là bắt buộc, thường thêm dấu `*`. Cách xử lý được khuyến khích là sử dụng một class với css hợp lý. Nếu thêm dấu * vào sau từng label, thì, như trên, khi thay đổi cách hiển thị rất tốn công. Thứ hai là có thể gây ra sự không thống nhất, khi mà ở đâu đó, do nhầm lẫn ta thêm vào một dấu * và 2 dấu cách chẳng hạn.

Thứ 3 là với các form model, không thêm các field chỉ có ý nghĩa về mặt hiển thị mà không liên quan đến giá trị của form. Ví dụ, không thêm field isCollapse để đánh dấu việc mở rộng/thu hẹp sự hiển thị của câu hỏi. Toggle collapse phải được xử lý ở bên ngoài form, sau này còn tái sử dụng ở nhiều chỗ khác không liên quan đến form.

### Semantic CSS

Ok, tiêu đề này mới đọc qua thì hơi confused. Ở trên nói là HTML lo về nội dung, CSS lo về hiển thị, thế thì tại sao CSS lại cần semantic? Semantic đổi với CSS ở đây được hiểu là visual semantic. Mình khuyến khích sử dụng các class nhỏ, single responsibility, và có tên gợi lên được việc nó sẽ hiển thị như thế nào. Các class trong mục utilities của bootstrap là những ví dụ rất điển hình, chẳng hạn:

```
<div class="d-flex align-items-center mb-3">
  <h1>Tiêu đề bài viết</h1>
</div>
```
Chỉ nhìn vào đây đủ hiểu chúng ta có một div với `display:flex; align-items:center; margin-bottom: 3 * khoảng_cách_đơn_vị` mà không cần phải mở file css ra xem. Cách này ngoài việc rất dễ tái sử dụng class, còn giúp ta có một layout thống nhất nhờ đã thiết lập cách hiển thị của các phần tử đơn vị ngay từ đầu.

### Idiomatic Javascript

Học bất kỳ một ngôn ngữ nào mình nghĩ sau các cú pháp cơ bản nên tìm hiểu về convention và idiom, tạm hiểu là các quy ước thông thường và thành ngữ. Ngoài việc giúp hình ảnh của bạn trở nên pro hơn (thử tượng tượng một người nước ngoài đến Việt Nam và đọc vài ba câu thành ngữ xem, hẳn là anh ta sẽ rất được thán phục về sự am tường văn hoá địa phương của mình), sử dụng idiom còn giúp đồng nghiệp dễ đọc hiểu code của bạn và thường là hoạt động hiệu quả hơn (các máy dịch thường dễ tối ưu code viết một cách idiom hơn là code bạ đâu viết đấy)

Chẳng hạn với một đoạn code như sau:

```
let questionExists = false
questions.forEach(function(q, index) {
  if (q.id === selectQuestion.id) {
    questionExists = true
    return
  }
})
if (questionExists) {
  // ...
}
```

Điều đầu tiên là sử dụng khai báo anonymous function. Cách viết này đến nay đã lạc hạu và bị thay thế bằng arrow function hay lambda. Rule of thumb ở đây là các thủ tục con nằm bên trong các phương thức, thì nên viết bằng lambda. Để hiểu rõ hơn, xin đọc [bài viết này](https://kipalog.com/posts/ECMA-Script-6-fat-arrow-function)

Thứ hai là việc sử dụng vòng lặp `forEach` để tìm kiếm phần tử, cách đúng, và có nghĩa, ở đây là dùng hàm `filter`. Việc dùng forEach ngoài rất khó đọc, người đọc phải tư duy lần theo vòng lặp để tìm hiểu xem nó làm cái gì mới hiểu được, ngoài ra trong vòng lặp phải access đến một biến `questionExists` ở ngoài, có thể tạo ra side effect. So sánh mới một biểu thức một dòng như thế này thì đoạn code trên tối nghĩa hơn nhiều:

```
const questionExists = questions.filter(q => q.id === selectQuestion.id).length
if (questionExists) {
  // ...
}
```

Tham khảo:
- [Airbnb Javascript styleguide](https://github.com/airbnb/javascript)
- Một bài viết hay liên quan đến map, filter, hay khái quát hơn là lập trình khai báo (Declarative programming) [Thời trang lập trình – Sự trỗi dậy của Declarative Programming!](https://techmaster.vn/posts/33572/lap-trinh-declarative-programming)

Về idiomatic Js, có lẽ cần trình bày thêm ở bài viết dài hơi hơn sau.

### Framework

Giống như mỗi ngôn ngữ có thành ngữ để sử dụng một cách hiệu quả, mỗi framework cũng đi kèm với nó cách tư duy để giải quyết vấn đề. Thường các tư tưởng này được nhúng trong tài liệu của framework (nếu chúng được biên soạn cẩn thận bới đội ngũ tâm huyết). Vì vậy cần nghiên cứu sâu các framework để sử dụng hiệu quả. Chẳng hạn, angular là một framework mạnh về data binding nên rất ít khi phải sử dụng jquery để select element một cách thủ công, tránh trường hợp như @dieunq phải nhúng một plugin jquery để làm một việc có thể giải quyết bằng 1 property trong angular component. Ví dụ thứ 2 là bootstrap cho phép chúng ta customize rất nhiều biến, nên cần tận dụng để đạt được sự thống nhất về giao diện, nếu cứ viết class mới đè lên thì việc sử dụng framework là không có ý nghĩa.

Tham khảo:
- [5 Rookie Mistakes to Avoid with Angular 2](http://angularjs.blogspot.com/2016/04/5-rookie-mistakes-to-avoid-with-angular.html)
- Angular official document
- [Frameworks and libraries are not the problem, people are](https://www.chenhuijing.com/blog/people-are-the-problem/). (Ơ có tên mình trong bài viết này =)))

## Backend

Tôi không có quá nhiều kinh nghiệm với C#, tuy nhiên có một vấn đề về nên được nhắc lại

> Don't repeat yourself

và cả những việc đã được team làm trước đó.

- Với các hàm đã có sẵn trong các base class, cố gắng tái sử dụng thay vì viết những hàm mới gần như giống hệt. Ngoải ra để làm được điều này hãy luôn cập nhật trạng thái công việc của các thành viên khác.

- Với API, hãy tránh đặt tên API trùng lặp, trông rất thiếu chuyên nghiệp. Ví dụ: `GET /api/test/{testId}/getQuestionsInTest`. API này lặp lại GET và test, thay vào đó chỉ cần viết một các tối giản `GET /api/test/{testId}/questions` thì hẳn ai cũng phải hiểu là lấy các câu hỏi trong bài test.

## Git / Github

> Ngày xưa, có một anh tiều phu đến xin việc ở nhà một thương gia giàu có. Trông anh khỏe mạnh, hiền lành và chăm chỉ nên người thương gia nhận anh ngay.
>
> Tiền công anh được nhận khá cao, điều kiện làm việc cũng rất tốt. Chính vì thế anh tiều phu quyết định phải nỗ lực hết mình để xứng đáng với những gì được trả. Anh cầm rìu vào rừng đốn gỗ.
>
> Ngày đầu tiên, anh tiều phu mang về 18 cây gỗ – một con số đáng nể.
>
> “Tốt lắm, hãy tiếp tục phát huy” – ông chủ vỗ vai động viên anh.
>
> Lời động viên của ông chủ như chất kích thích, càng khích lệ anh chàng làm việc chăm chỉ hơn. Tuy nhiên, dù nỗ lực hơn ngày đầu, nhưng ngày hôm sau anh chỉ mang về 15 cây gỗ. Ngày thứ ba anh càng cố gắng hơn nữa, cũng chỉ mang về được 10 cây. Càng ngày, anh càng mang về ít hơn.
>
> Anh tiều phu buồn rầu vì nghĩ sức khỏe của mình đã yếu. Anh tìm đến ông chủ, xin lỗi vì đã không làm được như kỳ vọng của ông và thắc mắc không hiểu chuyện gì đang xảy ra với mình.
>
> – “Lần cuối cùng cậu mài chiếc rìu của mình là bao giờ?” – người thương gia hỏi
>
> – “Mài rìu ư? Tôi đã dành hết thời gian của mình để đốn cây mà không để ý đến việc mài nó’” – anh tiều phu buồn rầu đáp.
>
> Hình ảnh anh tiều phu là hình ảnh đại diện cho rất nhiều người trong số chúng ta. Chúng ta mải miết chạy theo những mục tiêu đề ra, cứ chạy, cứ đua mà quên đi rằng: chẳng có “cỗ máy” nào chạy mà không cần nghỉ để “tra dầu, bảo dưỡng”.
>
> Làm việc chăm chỉ chẳng có gì sai cả, nhưng chúng ta cũng cần lắm thời gian để nghỉ ngơi, để suy nghĩ và chiêm nghiệm, để học hỏi và trưởng thành. Nếu chúng ta không dành thời gian cho những điều tưởng chừng như không cần thiết đó, giống như anh tiều phu ở trên thì lâu ngày “lưỡi rìu” của chúng ta sẽ cùn dần đi, và đánh mất đi tính hiệu quả trong công việc.

### Git

Đối với lập trình viên như chúng ta thì git là một trong số những chiếc rìu chúng ta cần mài. Tôi nghĩ là chỉ cần bỏ ra khoảng 30 phút đến 1 tiếng là chúng ta có thể học đủ đê sử dụng git một cách tương đối thành thạo rồi.

Gợi ý một số thao tác hay ho với git mà các bạn nên tìm hiểu

- rebase

  Sau một thời gian phát triên thì nhánh các bạn tạo ra đã outdate so với nhánh chính như thế này:
  ```
            A---B---C topic
          /
      D---E---A'---F master
  ```
  Với rebase master mọi thứ được cập nhật như thế này:

  ```
                     B'---C' topic
                  /
    D---E---A'---F master
  ```
  **Chú ý** nếu:
  - branch của bạn đã được push lên remote branch
  - branch của bạn chỉ do một mình bạn phát triển

  Thì bạn được phép `git push --force` để cập nhật nhánh remote. Nếu không, cách an toàn là bạn merge nhánh chính vào nhánh của bạn.

- squash:

  Bạn có thể gộp nhiều commit lại thành một commit có nghĩa

### Github

Về phần này tôi chỉ muốn nói về pull request. Thực sự ý nghĩa của pull request là nhờ một ai đó góp ý về phần việc của bạn hoàn thành. Hãy tưởng tượng ai đó nhờ bạn làm gì và nói: 'Ê nhờ cái này cái', *seen*, không còn gì ở sau nữa. Ít nhất thì bạn nên mô tả một chút xem thực sự điều mà bạn muốn nhờ là gì. Vì thế hãy cố gắng viết một vài nội dung vào pull request của bạn:

- PR này liên quan đến vấn đề gì (mô tả ngắn gọn, đừng chỉ quăng mỗi cái link JIRA)
- Tôi đã làm gì: Chỗ này là nơi bạn khoe khoang những kỹ thuật tinh vi mà bạn đã thực hiện, những thành công mà bạn đạt được
- Có gì còn tồn tại không / đang chờ ai đó giải quyết điều gì. Chỗ này giúp tránh việc phải trả lời các comment: "Ơ sao không có..."

Ok. That's all for now.