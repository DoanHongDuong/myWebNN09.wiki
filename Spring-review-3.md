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
###Code: Giả dụ
SinhVienController.php
Pah:App\Http\Controllers\SinhVienController
```
php artisan make:controller SinhVienController
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class SinhVieController extends Controller
{
    public function hienthiSinhVien(){
        return(view('',compact()));
    }
}
```
## User Story 6: View
View là dùng để hiển thị giao diện người dùng, không chứa logic xử lí phức tạp, chỉ hiển thị những gì mà Controller gửi đến.
```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class SinhVieController extends Controller
{
    public function hienthiSinhVien()
    {
        $sinhviens = [
            ['ten' => 'Nguyễn Văn A', 'lop' => '12A1'],
            ['ten' => 'Trần Thị B', 'lop' => '12A2'],
            ['ten' => 'Lê Văn C', 'lop' => '12A3']
        ];

        return view('sinhvien.index', compact('sinhviens'));
    }
}
```
và Route 
```
Route::get('/hienthiSinhVien', 'App\Http\Controllers\SinhVienController@hienthiSinhVien');
```
###Codee
Resources\View\SinhVien.blade.php
```
php artisan make:view SinhVien
```
do SinhVienCotroller điều khiển