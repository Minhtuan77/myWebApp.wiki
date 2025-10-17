**User story 5: Route**

Mô tả : 

Route (định tuyến): là cách ánh xạ (mapping) một URL tới một hàm xử lý (controller/action) trong ứng dụng web.

Trong PHP thuần: bạn có thể kiểm tra $_SERVER['REQUEST_URI'] và xử lý theo URL.

Trong Laravel (PHP framework): có sẵn hệ thống định tuyến mạnh mẽ để map URL → Controller/Closure.


Code +demo : 



<img width="509" height="433" alt="anh4" src="https://github.com/user-attachments/assets/6efdee89-e3a5-4a16-89fc-4bba90803733" />






**User story 6: Controller**
-Controller là lớp (class) dùng để xử lý yêu cầu (request) từ người dùng.

-Trong Laravel: Controller thường đặt trong thư mục app/Http/Controllers


Code + demo :

Ví dụ roomcontroller: 
<pre> ```php 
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
            // Kiểm tra nếu người dùng muốn thay đổi giá phòng
            if ($request->price != $room->price) {
                return back()->withErrors(['price' => 'The price cannot be changed because the room is currently booked!']);
            }

            // Kiểm tra nếu người dùng muốn đặt lại trạng thái thành "available"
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

        // Kiểm tra nếu phòng không tồn tại
        if (!$room) {
            return redirect()->route('rooms.index')->withErrors(['room_id' => 'Phòng không tồn tại!']);
        }

        return view('rooms.show', compact('room'));
    }
}
  ``` </pre>






<img width="473" height="397" alt="anh5" src="https://github.com/user-attachments/assets/307865fb-af35-4cbe-81f2-0beaf6eeddf3" />



User Story 7: View

Mô tả : 

View là phần giao diện hiển thị cho người dùng.

Trong Laravel, Views thường nằm trong thư mục resources/views.

Code + demo : 


<pre> ```php 
@extends('layout')

@section('content')
<div class="container mt-5">
    <h2 class="mb-4 text-center fw-bold">👥 Manage Customers</h2>
    {{-- @if (session('customer_error'))
        <div class="alert alert-danger alert-dismissible fade show" role="alert">
            <i class="fas fa-exclamation-circle"></i> {{ session('customer_error') }}
            <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
        </div>
    @endif --}}
    @if ($errors->has('customer_error'))
        <div class="alert alert-danger">
            {{ $errors->first('customer_error') }}
        </div>
    @endif
    @if(session('success'))
        <div class="alert alert-success">
            {{ session('success') }}
        </div>
    @endif


    <!-- Thanh tìm kiếm và nút thêm khách hàng -->
    <form action="{{ route('customers.index') }}" method="GET">
        <div class="d-flex justify-content-between align-items-center mb-4">
            <div class="input-group gap-3 w-50">
                <input type="text" class="form-control rounded-start" name="search" placeholder="🔍 Search customers..." value="{{ request()->search }}">
                <button class="btn btn-primary" style="margin-left: 10px;">Search</button> 
            </div>
            <a href="{{ route('customers.create') }}" class="btn btn-success px-4 py-2 fw-bold shadow-sm">
                + Add New Customer
            </a>
        </div>
    </form>

    <!-- Bảng danh sách khách hàng -->
    <div class="card shadow-lg rounded">
        <div class="card-body">
            <table class="table table-hover align-middle">
                <thead class="bg-dark text-white text-center">
                    <tr>
                        <th>Name</th>
                        <th>Email</th>
                        <th>Phone</th>
                        <th>Address</th>
                        <th>Status</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    @foreach($customers as $customer)
                        <tr class="text-center">
                            <td class="fw-bold text-primary">{{ $customer->name }}</td>
                            <td>{{ $customer->email }}</td>
                            <td>{{ $customer->phone }}</td>
                            <td>{{ $customer->address }}</td>
                            <td>
                                <span class="badge {{ $customer->bookings()->exists() ? 'bg-success' : 'bg-secondary' }}">
                                    {{ $customer->status }}
                                </span>
                            </td>
                            <td>
                                <a href="{{ route('customers.show', $customer->id) }}" class="btn btn-info btn-sm text-white me-2 shadow-sm">
                                    🔍 Show
                                </a>
                                <a href="{{ route('customers.edit', $customer->id) }}" class="btn btn-warning btn-sm text-white me-2 shadow-sm">
                                    ✏️ Edit
                                </a>
                                <form action="{{ route('customers.destroy', $customer->id) }}" method="POST" class="d-inline">
                                    @csrf
                                    @method('DELETE')
                                    <button type="submit" class="btn btn-danger btn-sm shadow-sm" onclick="return confirm('Are you sure?')">
                                        🗑️ Delete
                                    </button>
                                </form>
                            </td>
                        </tr>
                    @endforeach
                </tbody>
            </table>
        </div>
    </div>
</div>
@endsection
 ``` </pre>


