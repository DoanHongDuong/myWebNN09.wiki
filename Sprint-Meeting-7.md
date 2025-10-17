# User story 14. Restful API (GET)
### Miêu tả (What it is)
- GET là một trong các phương thức HTTP được sử dụng trong RESTful API.
- Mục đích của phương thức GET là lấy hoặc truy vấn dữ liệu từ một tài nguyên mà không thay đổi trạng thái của nó.
- Ví dụ: Khi bạn gọi một API GET để lấy danh sách người dùng, server sẽ trả về một danh sách các đối tượng người dùng mà không thay đổi bất kỳ dữ liệu nào trên server.
### Code
```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Student;

class apiUserController extends Controller
{
    public function userGetJson(Request $request)
    {
        $students = Student::all();
        $studentsJson = json_decode($students, true);
        return response()->json($studentsJson);
    }

    public function jsonInputPost(Request $request)
    {
        $jsondata = file_get_contents('php://input');
        $data = json_decode($jsondata, true);

        echo $data['name'];

        return response()->json([
            [
                'JSON BODY post success' => true,
                'data' => $data
            ]
        ]);
    }
}
```
### Demo
<img width="1788" height="102" alt="image" src="https://github.com/user-attachments/assets/c14b6659-7a27-4ad0-bfd1-50aba2761818" />
<img width="1390" height="340" alt="image" src="https://github.com/user-attachments/assets/827b4858-cf76-4851-9755-10085931d884" />


# User story 15. Restful API (POST)
### Miêu tả (What it is)
- POST là một trong các phương thức HTTP quan trọng trong RESTful API, chủ yếu dùng để gửi dữ liệu lên server và yêu cầu server thực hiện một hành động nào đó, thường là tạo mới tài nguyên (thêm dữ liệu vào cơ sở dữ liệu).
<img width="1474" height="1080" alt="image" src="https://github.com/user-attachments/assets/0d74f6bc-a7ad-4b49-8081-29923a1f511a" />
<img width="1475" height="1080" alt="image" src="https://github.com/user-attachments/assets/c0b34f4f-b402-41c9-88f7-c0ff013cf171" />

