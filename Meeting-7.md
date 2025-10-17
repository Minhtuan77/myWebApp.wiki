User story 14 :Phát triển Resful API trong Laravel 
+ Miêu tả :

 Phát triển RESTful API trong Laravel là việc xây dựng các endpoint (điểm truy cập) để cho phép hệ thống khác (web, mobile, app) giao tiếp với ứng dụng

 Laravel thông qua chuẩn REST, sử dụng HTTP methods (GET, POST, PUT, DELETE) và trả dữ liệu dạng JSON.

+ Code : 


 public function apiIndex(Request $request)
    {
        $query = Booking::with('room', 'customer');

        if ($request->has('search') && $request->search != '') {
            $query->where('customer_name', 'like', '%' . $request->search . '%')
                  ->orWhereHas('room', function ($q) use ($request) {
                      $q->where('name', 'like', '%' . $request->search . '%');
                  });
        }

        return response()->json([
            'status' => 'success',
            'data' => $query->paginate(10)
        ]);
    }



////post



 public function apiStore(Request $request)
    {
        $request->validate([
            'room_id' => 'required|exists:rooms,id',
            'customer_id' => 'required|exists:customers,id',
            'start_date' => 'required|date|after_or_equal:today',
            'end_date' => 'required|date|after:start_date',
        ]);

        $room = Room::findOrFail($request->room_id);
        if ($room->status === 'booked') {
            return response()->json([
                'status' => 'error',
                'message' => 'This room is already booked!'
            ], 400);
        }

        DB::beginTransaction();
        try {
            $customer = Customer::findOrFail($request->customer_id);

            $booking = Booking::create([
                'room_id' => $room->id,
                'customer_id' => $customer->id,
                'customer_name' => $customer->name,
                'start_date' => $request->start_date,
                'end_date' => $request->end_date,
            ]);

            $room->update(['status' => 'booked']);
            $customer->update(['status' => 'Booking']);

            DB::commit();

            return response()->json([
                'status' => 'success',
                'data' => $booking
            ], 201);

        } catch (\Exception $e) {
            DB::rollback();
            return response()->json([
                'status' => 'error',
                'message' => 'Booking failed!',
                'error' => $e->getMessage()
            ], 500);
        }
    }
}
+ Demo : 

User story 15 : API controller 
+ Miêu tả :

Trong Laravel, API Controller là một controller chuyên dùng để xây dựng API, thường được sử dụng khi phát triển RESTful API.

Nó quản lý logic xử lý dữ liệu và trả về JSON response thay vì HTML view như controller thông thường.

+ Code : 
public function apiIndex(Request $request)
    {
        $query = Booking::with('room', 'customer');

        if ($request->has('search') && $request->search != '') {
            $query->where('customer_name', 'like', '%' . $request->search . '%')
                  ->orWhereHas('room', function ($q) use ($request) {
                      $q->where('name', 'like', '%' . $request->search . '%');
                  });
        }

        return response()->json([
            'status' => 'success',
            'data' => $query->paginate(10)
        ]);
    }



////post




 public function apiStore(Request $request)
    {
        $request->validate([
            'room_id' => 'required|exists:rooms,id',
            'customer_id' => 'required|exists:customers,id',
            'start_date' => 'required|date|after_or_equal:today',
            'end_date' => 'required|date|after:start_date',
        ]);

        $room = Room::findOrFail($request->room_id);
        if ($room->status === 'booked') {
            return response()->json([
                'status' => 'error',
                'message' => 'This room is already booked!'
            ], 400);
        }

        DB::beginTransaction();
        try {
            $customer = Customer::findOrFail($request->customer_id);

            $booking = Booking::create([
                'room_id' => $room->id,
                'customer_id' => $customer->id,
                'customer_name' => $customer->name,
                'start_date' => $request->start_date,
                'end_date' => $request->end_date,
            ]);

            $room->update(['status' => 'booked']);
            $customer->update(['status' => 'Booking']);

            DB::commit();

            return response()->json([
                'status' => 'success',
                'data' => $booking
            ], 201);

        } catch (\Exception $e) {
            DB::rollback();
            return response()->json([
                'status' => 'error',
                'message' => 'Booking failed!',
                'error' => $e->getMessage()
            ], 500);
        }
    }
}


+ Demo : 