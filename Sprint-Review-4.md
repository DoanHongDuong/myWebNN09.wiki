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