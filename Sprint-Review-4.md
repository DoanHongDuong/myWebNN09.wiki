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

##Read
StudentController
```
 public function index()
    {
        $students = Student::all();
        return view('index', compact('students')); 
    }
```
Student.blade.php
```
<!-- resources/views/index.blade.php -->
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Danh sách sinh viên</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background-color: #f8f9fa;
            padding-top: 40px;
        }
        .container {
            max-width: 800px;
        }
        h1 {
            text-align: center;
            margin-bottom: 30px;
        }
        .btn-space {
            margin-right: 6px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1 class="mb-4">Danh sách sinh viên</h1>

        <div class="text-end mb-3">
            <a href="{{ url('/students/create') }}" class="btn btn-primary">
                ➕ Thêm sinh viên mới
            </a>
        </div>

        @if ($students->isEmpty())
            <div class="alert alert-warning text-center">
                Chưa có sinh viên nào trong danh sách.
            </div>
        @else
            <table class="table table-striped table-bordered align-middle">
                <thead class="table-dark">
                    <tr>
                        <th>Tên sinh viên</th>
                        <th>Mã sinh viên</th>
                        <th>Lớp</th>
                        <th>Hành động</th>
                    </tr>
                </thead>
                <tbody>
                    @foreach ($students as $student)
                        <tr>
                            <td>{{ $student->studentName }}</td>
                            <td>{{ $student->studentID }}</td>
                            <td>{{ $student->studentClass }}</td>
                            <td>
                                <a href="{{ route('students.show', $student->id) }}" class="btn btn-info btn-sm btn-space">Xem</a>
                                <a href="{{ route('students.edit', $student->id) }}" class="btn btn-warning btn-sm btn-space">Sửa</a>
                                <form action="{{ route('students.destroy', $student->id) }}" method="POST" style="display:inline">
                                    @csrf
                                    @method('DELETE')
                                    <button type="submit" class="btn btn-danger btn-sm"
                                            onclick="return confirm('Bạn có chắc muốn xóa sinh viên này?')">
                                        Xóa
                                    </button>
                                </form>
                            </td>
                        </tr>
                    @endforeach
                </tbody>
            </table>
        @endif
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

```


3. Review

##Read
<img width="1169" height="460" alt="image" src="https://github.com/user-attachments/assets/7e1ad598-54df-4999-b514-6dca575a7b78" />
## Create
### Code
```
public function create()
    {
        return view('create'); 
    }

    public function store(Request $request)
    {
        $request->validate([
            'studentID' => 'required|unique:students,studentID',
            'studentName' => 'required',
            'studentClass' => 'required',
        ]);

        Student::create([
            'studentID' => $request->studentID,
            'studentName' => $request->studentName,
            'studentClass' => $request->studentClass,
        ]);

        return redirect()->route('students.index')->with('success', 'Thêm sinh viên thành công!');
    }
```
Create
<img width="847" height="658" alt="image" src="https://github.com/user-attachments/assets/5b8d1570-d451-4b82-b76e-41b9f31c1e96" />
## Update
### Code
```
 public function edit($id)
    {
        $student = Student::findOrFail($id);
        return view('edit', compact('student')); 
    }

    public function update(Request $request, $id)
    {
        $student = Student::findOrFail($id);

        $request->validate([
            'studentName' => 'required',
            'studentClass' => 'required',
        ]);

        $student->update([
            'studentName' => $request->studentName,
            'studentClass' => $request->studentClass,
        ]);

        return redirect()->route('students.index')->with('success', 'Cập nhật sinh viên thành công!');
    }
```
Update
<img width="781" height="663" alt="image" src="https://github.com/user-attachments/assets/3f1d9e38-7e19-4591-8ac6-72f6d28b63fe" />



