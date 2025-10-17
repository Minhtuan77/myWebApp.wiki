**User Story 1: PHP Syntax***
Acceptance Criteria:

Mã PHP phải bắt đầu bằng thẻ <?php.

Mã PHP phải kết thúc bằng thẻ ?> (nếu cần; với file PHP thuần có thể bỏ thẻ ?> ở cuối).

Mã phải chạy mà không có lỗi cú pháp trong trình thông dịch PHP.

Code:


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

Demo:

<img width="343" height="92" alt="anh1" src="https://github.com/user-attachments/assets/37bbc28f-d57b-44ce-85d4-4faa73d602d2" />




**User Story 2: PHP Programming Control**

Mô tả:

Là một lập trình viên PHP, tôi muốn sử dụng các cấu trúc điều khiển lập trình như if, else, switch, for, while, và foreach để có thể kiểm soát luồng 

thực thi của ứng dụng dựa trên các điều kiện và vòng lặp.

Tiêu chí chấp nhận (Acceptance Criteria):

Lập trình viên có thể triển khai rẽ nhánh điều kiện bằng các cấu trúc if, else, switch.

Lập trình viên có thể duyệt qua các tập hợp dữ liệu (collections) bằng for, while, foreach.

Các cấu trúc điều khiển được thực thi chính xác và cho ra kết quả như mong đợi.


Code : 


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

Demo : 


<img width="393" height="123" alt="anh 2" src="https://github.com/user-attachments/assets/abab69b8-7d9d-4561-bb0d-b2c988a4a212" />



**User Story 3: Methods in PHP**

Mô tả : 

Là một lập trình viên PHP, tôi muốn định nghĩa và sử dụng các hàm (functions/methods) trong mã của mình để có thể tái sử dụng logic, giữ cho mã có tính mô-đun và dễ bảo trì hơn.

Tiêu chí chấp nhận (Acceptance Criteria):

Có thể định nghĩa hàm bằng từ khóa function.

Hàm có thể nhận tham số (parameters) và trả về giá trị (return values) một cách chính xác.

Hàm có thể được tái sử dụng nhiều lần trong cùng chương trình.


Code : 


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


Demo : 

<img width="386" height="152" alt="anh 3" src="https://github.com/user-attachments/assets/e16446c8-2746-4748-93e7-2e0ff29a3bba" />




**User Story 4: PHP in Web Application Development**

Mô tả : 

Là một lập trình viên web, tôi muốn tích hợp PHP với HTML, CSS và cơ sở dữ liệu để có thể xây dựng các ứng dụng web động và tương tác, phản hồi theo dữ 

liệu người dùng nhập vào.

Tiêu chí chấp nhận (Acceptance Criteria):

PHP có thể nhúng vào trong mã HTML và được thực thi trên máy chủ.

PHP có thể kết nối với cơ sở dữ liệu (ví dụ: MySQL) để truy xuất hoặc lưu trữ dữ liệu.

Ứng dụng web có thể hiển thị nội dung động dựa trên thông tin người dùng nhập.

Kết quả đầu ra được hiển thị đúng trên trình duyệt.

