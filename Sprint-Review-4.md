# User story 8. Model database
- Thuật ngữ "model database" thường ám chỉ đến Eloquent ORM (Object-Relational Mapping) trong Laravel, một framework PHP phổ biến. Eloquent ORM là một công cụ mạnh mẽ giúp bạn tương tác với cơ sở dữ liệu (database) một cách trực quan và dễ dàng hơn thông qua các mô hình (models).
- Là nơi lưu trữ dữ liệu.
- Đại diện trong một bảng trong cơ sở dữ liệu
```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Student extends Model
{
    public $fillable = [
        'studentID',
        'studentName',
        'studentClass',
    ];
}

```
Table: Student(student_id,studentID, studentName,studentClass).
# User Story 9
-ORM trong Laravel được gọi là Eloquent ORM,cho phép bạn tương tác với cơ sở dữ liệu mà không phải viết SQL thủ công. Eloquent sử dụng các Model để đại diện cho các bảng trong cơ sở dữ liệu, và thông qua các phương thức của Model, bạn có thể thực hiện các thao tác CRUD (Create, Read, Update, Delete) dễ dàng.
### 2.Code
```
php artisan key:generate
php artisan migrate
php artisan db:seed
```
1.Student Model
Class Student extends Model{
}
```
php artisan key:generate
```
2.student table
php artisan  make:migration create_student_table
2:methods:
+ up
+down
```
php artisan migrate
```
3. Cho du lieu vao bang trong DSseeder
<img width="1284" height="295" alt="image" src="https://github.com/user-attachments/assets/6c1f7f01-6068-4858-ad45-da151d73aeef" />

# User story 10:
1. Định nghĩa
CRUD là viết tắt của bốn thao tác cơ bản khi làm việc với cơ sở dữ liệu hoặc một hệ thống lưu trữ dữ liệu:

C – Create: Tạo mới (ví dụ: thêm bản ghi vào bảng, thêm người dùng mới).<br>
R – Read: Đọc, truy vấn dữ liệu (ví dụ: lấy danh sách sinh viên từ bảng).<br>
U – Update: Cập nhật, chỉnh sửa dữ liệu đã có (ví dụ: đổi tên sinh viên có id = 05 từ "Nam" thành "Minh").<br>
D – Delete: Xóa dữ liệu (ví dụ: xóa sinh viên có ID = 5).<br>

2. Code

Read
StudentController
```
class StudentController extends Controller
{
    public function readStudent()
    {
        $student = Student::All();
        return view('Student', compact('student'));
    }
}
```
Student.blade.php
```
<div>
  
@foreach($student as $st)

<div class ="row">
<div class ="col"> {{$st -> studentName}}</div>
<div class ="col"> {{$st -> studentAddress}}</div>

</div>

@endforeach
</div>
```


3. Review

Read
![alt](https://github.com/DoanHongDuong/myWebNN09/blob/main/demo/read.png)<br>
<img width="139" height="168" alt="image" src="https://github.com/user-attachments/assets/f6d1453d-4866-48e5-9774-534388955683" />
