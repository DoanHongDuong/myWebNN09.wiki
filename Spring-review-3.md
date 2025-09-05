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
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/7b483c8e-1ab5-408e-8b86-efc4c5222d91" />
