Mô tả
Các loại Content cho phép trong một bài học
Slide (nhận Input = Slides??, images, hoặc tự design qua giao diện Instructor?? )
Video
Audio
Notes (Student's notes)
Quiz

Nếu có Slide → Cho phép học viên in slide ra.
Models
```
Lesson: {
    id: string
    name: string
    description: string
    slidesId: string
    videoId: string
    audioId: string
    quizzes: LessonQuiz[]
    materials: Material[]
}
 
LessonQuiz: {
  quizId: string
  showAt: int
}
 
 
Audio: {
    id: string
    fileUrl: string // format???
    length: string
}
 
Slides: {
    id: string
    data: SlidesData[]
    originalPptFileUrl: string
}
 
SlidesData : {
   slideItem: SlideItem
   orderNumber: uint
   showAt: int -> seconds
}
 
// không cần bảng riêng
SlideItem: {
    id: string
    content: string -> HTML
    imageContentURL: string
}
 
 
Notes: {
    id: string
    userId: string
    lessonId: string
    items: NoteItem[]
}
 
 
NoteItem: {
  content: string -> HTML
  slideItemId: string
}
```