# Spring meeting 3
## User story 5: Route
Route (Tuyến đường) trong Laravel dùng để định tuyến các yêu cầu HTTP (ví dụ: GET, POST, PUT, DELETE) đến controller hoặc closure (hàm) tương ứng.
Nói đơn giản, route là cầu nối giữa URL và logic xử lý trong ứng dụng của bạn. Hay còn là điều khiển/ bộ định tuyến (Controller) thực hiện gửi dữ liệu (Model) ra bộ hiển thị (View)
Ví dụ trong web.php
use Illuminate\Support\Facades\Route;<br>
Route::get('/hello', function () {<br>
    return 'Hello, Laravel!';<br>
});<br>
và Route sẽ trỏ đến controller<br>
Route::get('/users', [UserController::class, 'index']);
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/7b483c8e-1ab5-408e-8b86-efc4c5222d91" /><br>
## User story 6: Controller
Là thành phần quan trọng trong mô hình Model - View - Controller<br>
Controller là nơi xử lý logic nghiệp vụ cho ứng dụng web.
Nó nhận yêu cầu (request) từ người dùng, xử lý (thường thông qua Model), và trả về kết quả (thường là View hoặc JSON).
Nói đơn giản:
Route nhận URL → gọi Controller
Controller xử lý logic → gọi Model nếu cần
Controller trả về View hoặc Response
### Code: Giả dụ
SinhVienController.php
Pah:App\Http\Controllers\SinhVienController
```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Student;

class StudentController extends Controller
{
    public function index()
    {
        $students = Student::all();
        return view('index', compact('students')); 
    }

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

    public function show($id)
    {
        $student = Student::findOrFail($id);
        return view('show', compact('student')); 
    }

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
    public function destroy($id)
    {
        $student = Student::findOrFail($id);
        $student->delete();

        return redirect()->route('students.index')->with('success', 'Xóa sinh viên thành công!');
    }
}

và Route 
```
Route::resource('students', StudentController::class);
```
### Code
Resources\View\SinhVien.blade.php
```
php artisan make:view SinhVien
```
do SinhVienCotroller điều khiển
giao diện đồ họa:
+ CSS
+JS
```
<img width="1080" height="475" alt="image" src="https://github.com/user-attachments/assets/a6998f4b-3db6-4e2d-a27a-5590e3aa6507" />


