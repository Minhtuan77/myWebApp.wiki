**User Story 11: Middlewere**

Mô tả 

Đây là một phần rất quan trọng để kiểm soát việc truy cập và bảo vệ route (đặc biệt là phần Authentication, phân quyền admin/user, v.v.).

Code :

Ví dụ 

App\Http\Controllers\Auth\AuthenticatedSessionController.php

```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use App\Http\Requests\Auth\LoginRequest;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\View\View;

class AuthenticatedSessionController extends Controller
{
    /**
     * Display the login view.
     */
    public function create(): View
    {
        return view('auth.login');
    }

    /**
     * Handle an incoming authentication request.
     */
    public function store(LoginRequest $request): RedirectResponse
    {
        $request->authenticate();

        $request->session()->regenerate();

        return redirect()->intended(route('dashboard', absolute: false));
    }

    /**
     * Destroy an authenticated session.
     */
    public function destroy(Request $request): RedirectResponse
    {
        Auth::guard('web')->logout();

        $request->session()->invalidate();

        $request->session()->regenerateToken();

        return redirect('/');
    }
}
```


**User Story 12: Authentication**

Mô tả : 

Authentication (xác thực người dùng) trong project

Quản lí đăng nhập/đăng xuất

Code : 

```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Auth\Events\Registered;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\Rules;
use Illuminate\View\View;

class RegisteredUserController extends Controller
{
    /**
     * Display the registration view.
     */
    public function create(): View
    {
        return view('auth.register');
    }

    /**
     * Handle an incoming registration request.
     *
     * @throws \Illuminate\Validation\ValidationException
     */
    public function store(Request $request): RedirectResponse
    {
        $request->validate([
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'string', 'lowercase', 'email', 'max:255', 'unique:' . User::class],
            'password' => ['required', 'confirmed', Rules\Password::defaults()],
        ]);

        $user = User::create([
            'name' => $request->name,
            'email' => $request->email,
            'password' => Hash::make($request->password),
        ]);

        event(new Registered($user));

        Auth::login($user);

        return redirect(route('dashboard', absolute: false));
    }
}
```


**User Story 13: Blade template**

1.Cấu trúc Blade Template trong project


<img width="283" height="297" alt="anh8" src="https://github.com/user-attachments/assets/9e04afb2-66e3-406f-881b-b265b86aee78" />


2.File Layout chính – layouts/app.blade.php

```html
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="csrf-token" content="{{ csrf_token() }}">

        <title>{{ config('app.name', 'Laravel') }}</title>

        <!-- Fonts -->
        <link rel="preconnect" href="https://fonts.bunny.net">
        <link href="https://fonts.bunny.net/css?family=figtree:400,500,600&display=swap" rel="stylesheet" />

        <!-- Scripts -->
        @vite(['resources/css/app.css', 'resources/js/app.js']) 
    </head>
    <body class="font-sans antialiased">
        <div class="min-h-screen bg-gray-100 dark:bg-gray-900">
            @include('layouts.navigation')

            <!-- Page Heading -->
            @isset($header)
                <header class="bg-white dark:bg-gray-800 shadow">
                    <div class="max-w-7xl mx-auto py-6 px-4 sm:px-6 lg:px-8">
                        {{ $header }}
                    </div>
                </header>
            @endisset

            <!-- Page Content -->
            <main>
                {{-- {{ $slot }} --}}
            </main>
        </div>
    </body>
</html>
```


3.View kế thừa layout – ví dụ rooms/index.blade.php


```html
@extends('layout')

@section('content')
<div class="container mt-5">
    <h2 class="mb-4 text-center fw-bold">🏨 Manage Rooms</h2>

    @if (session('room_error'))
        <div class="alert alert-danger alert-dismissible fade show" role="alert">
            <i class="fas fa-exclamation-circle"></i> {{ session('room_error') }}
            <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
        </div>
    @endif

    {{-- @if ($errors->has('room_error'))
        <div class="alert alert-danger">
            {{ $errors->first('room_error') }}
        </div>
    @endif --}}

    @if(session('success'))
        <div class="alert alert-success">
            {{ session('success') }}
        </div>
    @endif

    <!-- Thanh tìm kiếm và nút thêm phòng -->
    <form action="{{ route('rooms.index') }}" method="GET">
        <div class="d-flex justify-content-between align-items-center mb-4">
            <div class="input-group gap-3 w-50">
                <input type="text" class="form-control rounded-start" name="search" placeholder="🔍 Search rooms..." value="{{ request()->search }}">
                <button class="btn btn-primary" style="margin-left: 10px;">Search</button> 
            </div>
            <a href="{{ route('rooms.create') }}" class="btn btn-success px-4 py-2 fw-bold shadow-sm">
                + Add New Room
            </a>
        </div>
    </form>

    <!-- Bảng danh sách phòng -->
    <div class="card shadow-lg rounded">
        <div class="card-body">
            <table class="table table-hover align-middle">
                <thead class="bg-dark text-white text-center">
                    <tr>
                        <th>Room Name</th>
                        <th>Description</th>
                        <th>Price</th>
                        <th>Status</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    @foreach($rooms as $room)
                        <tr class="text-center">
                            <td class="fw-bold text-primary">{{ $room->name }}</td>
                            <td>{{ $room->description }}</td>
                            <td class="text-success fw-bold">${{ number_format($room->price) }}</td>
                            <td>
                                <span class="badge {{ $room->status === 'available' ? 'bg-success' : 'bg-danger' }} p-2">
                                    {{ ucfirst($room->status) }}
                                </span>
                            </td>
                            <td>
                                <a href="{{ route('rooms.edit', $room->id) }}" class="btn btn-warning btn-sm text-white me-2 shadow-sm">
                                    ✏️ Edit
                                </a>
                                <form action="{{ route('rooms.destroy', $room->id) }}" method="POST" class="d-inline">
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
```


Một vài cú pháp Blade quan trọng



<img width="488" height="304" alt="anh9" src="https://github.com/user-attachments/assets/649d0a2d-4603-4c81-8df4-34f7e96eb80c" />
