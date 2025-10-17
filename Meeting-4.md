**User Story 8: Model Database**

Mô tả : 

Model database chính là một class (lớp) trong code:

Đại diện cho một bảng trong cơ sở dữ liệu.

Mỗi object (instance) của model tương ứng với một dòng (record/row) trong bảng.

Giúp bạn làm việc với dữ liệu không cần viết SQL trực tiếp, mà dùng cú pháp hướng đối tượng.

Code : 

Ví dụ Model/room.php

```php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Room extends Model
{
    use HasFactory;

    protected $fillable = ['name', 'description', 'price', 'status'];

    public function bookings()
    {
        return $this->hasMany(Booking::class, 'room_id');
    }
}
```


<img width="483" height="88" alt="ảnh 6" src="https://github.com/user-attachments/assets/2e692ba1-d87e-4d34-90fa-300e169f4c42" />



**User Story 9**

Mô tả: 

php artisan key:generate

php artisan migrate

php artisan db:seed


Demo:

<img width="280" height="199" alt="anh7" src="https://github.com/user-attachments/assets/d2b36e82-a65d-4d8c-956b-f8932019220c" />


**User story 10: CURD**


Định nghĩa CRUD là viết tắt của bốn thao tác cơ bản khi làm việc với cơ sở dữ liệu hoặc một hệ thống lưu trữ dữ liệu:

C – Create: Tạo mới (ví dụ: thêm bản ghi vào bảng, thêm người dùng mới).

R – Read: Đọc, truy vấn dữ liệu (ví dụ: lấy danh sách sinh viên từ bảng).

U – Update: Cập nhật, chỉnh sửa dữ liệu đã có (ví dụ: đổi tên sinh viên có id = 05 từ "Nam" thành "Minh").

D – Delete: Xóa dữ liệu (ví dụ: xóa sinh viên có ID = 5).

Code:

Ví dụ 

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Room;

class RoomController extends Controller
{
    public function index(Request $request)
    {
        $query = Room::query();

        if ($request->has('search') && $request->search != '') {
            $query->where('name', 'like', '%' . $request->search . '%')
                  ->orWhere('description', 'like', '%' . $request->search . '%');
        }

        if (is_numeric($request->search)) {
            $query->orWhere('price', $request->search);
        }

        $rooms = $query->paginate(10);

        return view('rooms.index', compact('rooms'));
    }

    public function create()
    {
        return view('rooms.create');
    }

    public function store(Request $request)
    {
        $request->validate([
            'name' => 'required|string|regex:/^[A-Za-z\s]+$/',
            'description' => 'required|string',
            'price' => 'required|numeric',
            'status' => 'required|in:available,booked',
        ]);

        if (Room::where('name', $request->name)->exists()) {
            return back()->withErrors(['name' => 'Room name already exists!'])->withInput();
        }

        $data = $request->all();
        $data['status'] = 'available';  

        Room::create($request->all());
        return redirect()->route('rooms.index')->with('success', 'Room has been created successfully!');
    }

    public function edit(Room $room)
    {
        return view('rooms.edit', compact('room'));
    }

    public function update(Request $request, Room $room)
    {
        $request->validate([
            'name' => 'required|string|regex:/^[A-Za-z\s]+$/',
            'description' => 'required|string',
            'price' => 'required|numeric',
            'status' => 'required|in:available,booked',
        ]);
        
        if ($room->bookings()->exists()) {
            if ($request->price != $room->price) {
                return back()->withErrors(['price' => 'The price cannot be changed because the room is currently booked!']);
            }

            if ($request->status === 'available') {
                return back()->withErrors(['status' => 'The status cannot be changed to "available" because the room is currently booked!']);
            }
        }

        $room->update($request->all());
        return redirect()->route('rooms.index')->with('success', 'Room update successful!');
    }

    public function destroy(Room $room)
    {
        if ($room->bookings()->exists()) {
            return redirect()->route('rooms.index')->with('room_error', 'The room cannot be deleted because it has existing bookings!');
        }

        $room->delete();
        return redirect()->route('rooms.index')->with('success', 'Successfully deleted room!');
    }

    public function show($id)
    {
        $room = Room::find($id);

        if (!$room) {
            return redirect()->route('rooms.index')->withErrors(['room_id' => 'Phòng không tồn tại!']);
        }

        return view('rooms.show', compact('room'));
    }
}
```
