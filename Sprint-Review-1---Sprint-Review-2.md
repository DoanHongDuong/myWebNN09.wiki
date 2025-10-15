# Sprint review
- Review user stories of Sprint on 22 August 2025 OK

## The 2nd Sprint Tasks

### User story 1
php syntax

```php
$duong = "Duong";
        echo $duong . "<br>";

        $age = 19;
        if ($age > 18) {    
            echo "Du tuoi bau cu<br>";
        } else {
            echo "Khong du tuoi<br>";
        }

        $a = 5;
        $b = 10;
        $sum = $a + $b;
        echo "sum = $sum<br>";
```

**
**
<img width="512" height="181" alt="image" src="https://github.com/user-attachments/assets/fe3de8cf-0d42-4189-b665-633e2b256165" />


## User story 2:Php programmig control
Tập trung vào các cấu trúc điều khiển trong PHP như if-else, switch-case, vòng lặp (for, while, foreach), giúp điều hướng luồng chương trình theo điều kiện và lặp lại công việc.
### Code
```php
class Test extends Controller
{
    public function index()
    {
        $age = 20;
        $output = '';

        // If - else
        if ($age >= 18) {
            $output .= "Bạn đã đủ tuổi trưởng thành.";
        } else {
            $output .= "Bạn chưa đủ tuổi.";
        }

        $output .= "<br>Số từ 1 đến 5: ";
        for ($i = 1; $i <= 5; $i++) {
            $output .= $i . " ";
        }

        $colors = ["Đỏ", "Xanh", "Vàng"];
        $output .= "<br>Màu sắc: ";
        foreach ($colors as $color) {
            $output .= $color . " ";
        }

        return $output;
    }
}
```
### Result
<img width="534" height="280" alt="image" src="https://github.com/user-attachments/assets/8d457f4a-b9a6-4be8-9a56-cd1199243e00" />

## User story 3:Methods
Giới thiệu về phương thức (methods) trong PHP, tức là các hàm bên trong class để thực thi hành động cụ thể hoặc trả về dữ liệu, giúp tổ chức code theo hướng đối tượng (OOP).
### Code
```
class Test extends Controller
{
    public function index()
    {
        $age = 20;
        $output = '';

        // If - else
        if ($age >= 18) {
            $output .= "Bạn đã đủ tuổi trưởng thành.<br>";
        } else {
            $output .= "Bạn chưa đủ tuổi.<br>";
        }

        // Vòng lặp for
        $output .= "Số từ 1 đến 5: ";
        for ($i = 1; $i <= 5; $i++) {
            $output .= $i . " ";
        }
        $output .= "<br>";

        // Foreach
        $colors = ["Đỏ", "Xanh", "Vàng"];
        $output .= "Màu sắc: ";
        foreach ($colors as $color) {
            $output .= $color . " ";
        }
        $output .= "<br>";

        // Dùng Calculator
        $calc = new Calculator();
        $output .= "5 + 3 = " . $calc->add(5, 3) . "<br>";
        $output .= "5 - 3 = " . $calc->subtract(5, 3);

        return $output;
    }
}

class Calculator {
    public function add($a, $b) {
        return $a + $b;
    }

    public function subtract($a, $b) {
        return $a - $b;
    }
}
```
### Result
<img width="631" height="221" alt="image" src="https://github.com/user-attachments/assets/ef825337-7cb8-4bdf-8008-3bfff300a4c5" />

## User story 4:Php in advanced devolopment
Các kiến thức nâng cao trong phát triển PHP như xử lý lỗi nâng cao, sử dụng namespaces, traits, lập trình hướng sự kiện, tối ưu hiệu năng, bảo mật, và làm việc với framework (như Laravel).


