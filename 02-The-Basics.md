# Laravel Documentation Road Map 2025 - The Basics

## 1. Routing (রাউটিং)

### What? (কী?)
URL এনডপয়েন্ট এবং অ্যাপ্লিকেশন লজিকের মধ্যে সংযোগ স্থাপন করার পদ্ধতি। Laravel এ রাউটিং খুবই শক্তিশালী এবং ফ্লেক্সিবল।

### Why? (কেন?)
- URL স্ট্রাকচার ডিফাইন করা
- HTTP মেথড হ্যান্ডলিং
- রাউট গ্রুপিং এবং মিডলওয়্যার অ্যাপ্লাই
- SEO ফ্রেন্ডলি URL তৈরি

### How? (কিভাবে?)
```php
// বেসিক রাউট
Route::get('/users', function () {
    return 'All users';
});

// কন্ট্রোলার রাউট
Route::get('/users', [UserController::class, 'index']);

// রাউট প্যারামিটার
Route::get('/users/{id}', function ($id) {
    return "User ID: {$id}";
});

// অপশনাল প্যারামিটার
Route::get('/users/{id?}', function ($id = null) {
    return $id ? "User ID: {$id}" : 'All users';
});

// রাউট গ্রুপিং
Route::middleware(['auth'])->group(function () {
    Route::get('/profile', [ProfileController::class, 'show']);
    Route::put('/profile', [ProfileController::class, 'update']);
});

// রিসোর্স রাউট
Route::resource('posts', PostController::class);
```

### When? (কখন?)
- নতুন পেজ বা ফিচার যোগ করার সময়
- API এনডপয়েন্ট তৈরি করার সময়
- অ্যাডমিন প্যানেল রাউট সেটআপ করার সময়

---

## 2. Controllers (কন্ট্রোলার)

### What? (কী?)
রিকোয়েস্ট হ্যান্ডলিং লজিক সংগঠিত করার জন্য ব্যবহৃত ক্লাস। MVC আর্কিটেকচারের 'C' অংশ।

### Why? (কেন?)
- কোড অরগানাইজেশন
- রিইউজেবল লজিক
- টেস্টেবিল কোড
- সিঙ্গল রেসপনসিবিলিটি প্রিন্সিপল

### How? (কিভাবে?)
```php
// বেসিক কন্ট্রোলার
class UserController extends Controller
{
    public function index()
    {
        $users = User::all();
        return view('users.index', compact('users'));
    }

    public function show($id)
    {
        $user = User::findOrFail($id);
        return view('users.show', compact('user'));
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
        ]);

        User::create($validated);
        return redirect()->route('users.index');
    }

    public function update(Request $request, $id)
    {
        $user = User::findOrFail($id);
        $user->update($request->validated());
        return redirect()->route('users.show', $user);
    }

    public function destroy($id)
    {
        $user = User::findOrFail($id);
        $user->delete();
        return redirect()->route('users.index');
    }
}
```

### When? (কখন?)
- রিকোয়েস্ট হ্যান্ডলিং লজিক লিখতে
- ডেটাবেস অপারেশন পারফর্ম করতে
- ভিউ রেন্ডার করতে

---

## 3. Requests (রিকোয়েস্ট)

### What? (কী?)
HTTP রিকোয়েস্ট ডেটা হ্যান্ডল করার জন্য Laravel এর ক্লাস। ইনপুট ভ্যালিডেশন, ফাইল আপলোড, এবং রিকোয়েস্ট ডেটা অ্যাক্সেস করার সুবিধা দেয়।

### Why? (কেন?)
- ইনপুট ভ্যালিডেশন
- ফাইল আপলোড হ্যান্ডলিং
- রিকোয়েস্ট ডেটা অ্যাক্সেস
- সিকিউরিটি

### How? (কিভাবে?)
```php
// কাস্টম রিকোয়েস্ট ক্লাস
class StoreUserRequest extends FormRequest
{
    public function authorize()
    {
        return true;
    }

    public function rules()
    {
        return [
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8|confirmed',
            'avatar' => 'nullable|image|max:2048',
        ];
    }

    public function messages()
    {
        return [
            'name.required' => 'নাম অবশ্যই দিতে হবে',
            'email.unique' => 'এই ইমেইল আগে ব্যবহার করা হয়েছে',
        ];
    }
}

// কন্ট্রোলারে ব্যবহার
public function store(StoreUserRequest $request)
{
    $validated = $request->validated();
    
    // ফাইল আপলোড
    if ($request->hasFile('avatar')) {
        $path = $request->file('avatar')->store('avatars');
        $validated['avatar'] = $path;
    }
    
    User::create($validated);
    return redirect()->route('users.index');
}
```

### When? (কখন?)
- ফর্ম ডেটা ভ্যালিডেট করতে
- ফাইল আপলোড হ্যান্ডল করতে
- API রিকোয়েস্ট প্রসেস করতে

---

## 4. Responses (রেসপন্স)

### What? (কী?)
HTTP রেসপন্স তৈরি এবং পাঠানোর জন্য Laravel এর ক্লাস। বিভিন্ন ধরনের রেসপন্স (JSON, View, Redirect) তৈরি করার সুবিধা দেয়।

### Why? (কেন?)
- বিভিন্ন ধরনের রেসপন্স হ্যান্ডলিং
- HTTP স্ট্যাটাস কোড সেটিং
- হেডার ম্যানিপুলেশন
- রেসপন্স কাস্টমাইজেশন

### How? (কিভাবে?)
```php
// বিভিন্ন ধরনের রেসপন্স
class ResponseController extends Controller
{
    public function jsonResponse()
    {
        return response()->json([
            'message' => 'Success',
            'data' => User::all()
        ], 200);
    }

    public function viewResponse()
    {
        return response()->view('welcome', [
            'users' => User::all()
        ], 200);
    }

    public function redirectResponse()
    {
        return redirect()->route('users.index')
            ->with('success', 'User created successfully');
    }

    public function downloadResponse()
    {
        return response()->download('path/to/file.pdf');
    }

    public function customResponse()
    {
        return response('Custom content', 200)
            ->header('Content-Type', 'text/plain')
            ->header('X-Custom-Header', 'Custom Value');
    }

    public function apiResponse()
    {
        try {
            $users = User::all();
            return response()->json([
                'success' => true,
                'data' => $users
            ]);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => $e->getMessage()
            ], 500);
        }
    }
}
```

### When? (কখন?)
- API রেসপন্স তৈরি করতে
- ফাইল ডাউনলোড হ্যান্ডল করতে
- রিডাইরেক্ট করতে
- কাস্টম HTTP হেডার সেট করতে

---

## 5. Views (ভিউ)

### What? (কী?)
HTML টেমপ্লেট যা Laravel এ ইউজার ইন্টারফেস তৈরি করতে ব্যবহৃত হয়। Blade টেমপ্লেটিং ইঞ্জিন ব্যবহার করে।

### Why? (কেন?)
- ইউজার ইন্টারফেস তৈরি
- কোড এবং HTML আলাদা রাখা
- রিইউজেবল টেমপ্লেট
- ডেটা ডিসপ্লে

### How? (কিভাবে?)
```php
// কন্ট্রোলার থেকে ভিউ রেন্ডার
public function index()
{
    $users = User::all();
    return view('users.index', compact('users'));
}

// Blade টেমপ্লেট (resources/views/users/index.blade.php)
@extends('layouts.app')

@section('content')
<div class="container">
    <h1>Users List</h1>
    
    @if($users->count() > 0)
        <table class="table">
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Email</th>
                    <th>Actions</th>
                </tr>
            </thead>
            <tbody>
                @foreach($users as $user)
                    <tr>
                        <td>{{ $user->name }}</td>
                        <td>{{ $user->email }}</td>
                        <td>
                            <a href="{{ route('users.show', $user) }}" class="btn btn-sm btn-info">View</a>
                            <a href="{{ route('users.edit', $user) }}" class="btn btn-sm btn-warning">Edit</a>
                        </td>
                    </tr>
                @endforeach
            </tbody>
        </table>
    @else
        <p>No users found.</p>
    @endif
</div>
@endsection
```

### When? (কখন?)
- ইউজার ইন্টারফেস তৈরি করতে
- ডেটা ডিসপ্লে করতে
- ফর্ম তৈরি করতে

---

## 6. Blade Templates (ব্লেড টেমপ্লেট)

### What? (কী?)
Laravel এর টেমপ্লেটিং ইঞ্জিন যা PHP কোড HTML এর সাথে মিশিয়ে সুন্দর টেমপ্লেট তৈরি করতে সাহায্য করে।

### Why? (কেন?)
- ক্লিন এবং রিডেবল টেমপ্লেট
- কোড রিইউজ
- সিকিউরিটি (XSS প্রটেকশন)
- পারফরম্যান্স

### How? (কিভাবে?)
```php
{{-- লেআউট টেমপ্লেট (resources/views/layouts/app.blade.php) --}}
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title', 'Laravel App')</title>
    <link href="{{ asset('css/app.css') }}" rel="stylesheet">
</head>
<body>
    @include('partials.header')
    
    <main>
        @yield('content')
    </main>
    
    @include('partials.footer')
    
    <script src="{{ asset('js/app.js') }}"></script>
</body>
</html>

{{-- পার্শিয়াল টেমপ্লেট (resources/views/partials/header.blade.php) --}}
<header>
    <nav>
        <a href="{{ route('home') }}">Home</a>
        <a href="{{ route('users.index') }}">Users</a>
        @auth
            <a href="{{ route('profile') }}">Profile</a>
            <form method="POST" action="{{ route('logout') }}">
                @csrf
                <button type="submit">Logout</button>
            </form>
        @else
            <a href="{{ route('login') }}">Login</a>
        @endauth
    </nav>
</header>

{{-- কম্পোনেন্ট টেমপ্লেট --}}
@component('components.alert', ['type' => 'success'])
    User created successfully!
@endcomponent
```

### When? (কখন?)
- HTML টেমপ্লেট তৈরি করতে
- ডেটা রেন্ডার করতে
- কন্ডিশনাল লজিক ব্যবহার করতে
- লুপ তৈরি করতে

---

## 7. Validation (ভ্যালিডেশন)

### What? (কী?)
ইনপুট ডেটা ভ্যালিডেট করার জন্য Laravel এর সিস্টেম। ফর্ম ডেটা, API রিকোয়েস্ট ইত্যাদি ভ্যালিডেট করে।

### Why? (কেন?)
- ডেটা ইন্টিগ্রিটি
- সিকিউরিটি
- ইউজার এক্সপেরিয়েন্স
- ডেটাবেস ইন্টিগ্রিটি

### How? (কিভাবে?)
```php
// কন্ট্রোলারে ভ্যালিডেশন
public function store(Request $request)
{
    $validated = $request->validate([
        'name' => 'required|string|max:255',
        'email' => 'required|email|unique:users,email',
        'password' => 'required|min:8|confirmed',
        'age' => 'required|integer|min:18|max:100',
        'avatar' => 'nullable|image|mimes:jpeg,png,jpg|max:2048',
        'terms' => 'required|accepted',
    ], [
        'name.required' => 'নাম অবশ্যই দিতে হবে',
        'email.unique' => 'এই ইমেইল আগে ব্যবহার করা হয়েছে',
        'password.min' => 'পাসওয়ার্ড কমপক্ষে ৮ অক্ষর হতে হবে',
    ]);

    User::create($validated);
    return redirect()->route('users.index');
}

// কাস্টম ভ্যালিডেশন রুল
class CustomValidationServiceProvider extends ServiceProvider
{
    public function boot()
    {
        Validator::extend('phone', function ($attribute, $value, $parameters, $validator) {
            return preg_match('/^(\+88|88)?(01[3-9]\d{8})$/', $value);
        }, 'ফোন নম্বর সঠিক নয়');
    }
}
```

### When? (কখন?)
- ফর্ম সাবমিশন ভ্যালিডেট করতে
- API রিকোয়েস্ট ভ্যালিডেট করতে
- ফাইল আপলোড চেক করতে
- ডেটা ইন্টিগ্রিটি নিশ্চিত করতে

---

## 8. Middleware (মিডলওয়্যার)

### What? (কী?)
HTTP রিকোয়েস্ট এবং রেসপন্স ফিল্টার করার জন্য ব্যবহৃত মেকানিজম। রিকোয়েস্ট প্রসেস করার আগে এবং রেসপন্স পাঠানোর আগে চেক করে।

### Why? (কেন?)
- অথেনটিকেশন চেক
- CSRF প্রটেকশন
- রেট লিমিটিং
- রিকোয়েস্ট ভ্যালিডেশন
- লগিং এবং মনিটরিং

### How? (কিভাবে?)
```php
// কাস্টম মিডলওয়্যার তৈরি
class CheckAge
{
    public function handle($request, Closure $next)
    {
        if ($request->age < 18) {
            return redirect('home');
        }
        return $next($request);
    }
}

// রাউটে মিডলওয়্যার অ্যাপ্লাই
Route::get('profile', function () {
    // Profile logic
})->middleware('check.age');

// গ্লোবাল মিডলওয়্যার
protected $middleware = [
    \App\Http\Middleware\CheckAge::class,
];

// মিডলওয়্যার গ্রুপ
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
    Route::get('/profile', [ProfileController::class, 'show']);
});
```

### When? (কখন?)
- ইউজার অথেনটিকেশন চেক করার সময়
- API রেট লিমিটিং করার সময়
- রিকোয়েস্ট লগিং করার সময়
- রেসপন্স হেডার মডিফাই করার সময়

---

## 9. CSRF Protection (CSRF প্রটেকশন)

### What? (কী?)
Cross-Site Request Forgery (CSRF) আক্রমণ থেকে রক্ষা করার জন্য Laravel এর বিল্ট-ইন সুরক্ষা ব্যবস্থা।

### Why? (কেন?)
- সিকিউরিটি রক্ষা
- অননুমোদিত রিকোয়েস্ট প্রতিরোধ
- ডেটা ইন্টিগ্রিটি নিশ্চিত করা

### How? (কিভাবে?)
```php
// Blade টেমপ্লেটে CSRF টোকেন
<form method="POST" action="/users">
    @csrf
    <input type="text" name="name">
    <button type="submit">Submit</button>
</form>

// API রিকোয়েস্টে CSRF টোকেন
$.ajax({
    url: '/api/users',
    method: 'POST',
    headers: {
        'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
    },
    data: formData
});

// CSRF টোকেন মেটা ট্যাগ
<meta name="csrf-token" content="{{ csrf_token() }}">

// কাস্টম CSRF মিডলওয়্যার
class CustomCsrfMiddleware
{
    public function handle($request, Closure $next)
    {
        if ($request->isMethod('POST')) {
            if (!$request->hasValidSignature()) {
                abort(419, 'CSRF token mismatch');
            }
        }
        return $next($request);
    }
}
```

### When? (কখন?)
- ফর্ম সাবমিশন হ্যান্ডল করার সময়
- API এনডপয়েন্ট তৈরি করার সময়
- সিকিউরিটি নিশ্চিত করার সময়

---

## 10. Asset Bundling (অ্যাসেট বান্ডলিং)

### What? (কী?)
CSS, JavaScript এবং অন্যান্য অ্যাসেট ফাইলগুলি বান্ডল এবং অপটিমাইজ করার জন্য Laravel এর সিস্টেম।

### Why? (কেন?)
- পারফরম্যান্স অপটিমাইজেশন
- ফাইল সাইজ কমানো
- ক্যাশিং
- ডেভেলপমেন্ট এক্সপেরিয়েন্স

### How? (কিভাবে?)
```php
// Vite কনফিগারেশন (vite.config.js)
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: [
                'resources/css/app.css',
                'resources/js/app.js',
            ],
            refresh: true,
        }),
    ],
});

// Blade টেমপ্লেটে অ্যাসেট লোড
<!DOCTYPE html>
<html>
<head>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
<body>
    <!-- Content -->
</body>
</html>

// কাস্টম অ্যাসেট বান্ডল
@vite(['resources/css/admin.css', 'resources/js/admin.js'])

// কন্ডিশনাল অ্যাসেট লোডিং
@if(config('app.debug'))
    @vite(['resources/css/debug.css'])
@endif
```

### When? (কখন?)
- ফ্রন্টএন্ড অ্যাসেট ম্যানেজ করতে
- পারফরম্যান্স অপটিমাইজ করতে
- ডেভেলপমেন্ট এবং প্রোডাকশন এনভায়রনমেন্ট সেটআপ করতে

---

## 11. URL Generation (URL জেনারেশন)

### What? (কী?)
Laravel এ ডাইনামিক URL তৈরি করার সিস্টেম। রাউট নাম, প্যারামিটার এবং কুয়েরি স্ট্রিং সহ URL তৈরি করে।

### Why? (কেন?)
- ডাইনামিক URL তৈরি
- রাউট নাম ব্যবহার
- কুয়েরি প্যারামিটার যোগ
- URL স্ট্রাকচার পরিবর্তন সহজ

### How? (কিভাবে?)
```php
// রাউট নাম থেকে URL
Route::get('/users/{id}', [UserController::class, 'show'])->name('users.show');

// URL জেনারেশন
$url = route('users.show', ['id' => 1]);
// Output: /users/1

// কুয়েরি প্যারামিটার সহ URL
$url = route('users.index', ['page' => 2, 'search' => 'john']);
// Output: /users?page=2&search=john

// Blade টেমপ্লেটে URL
<a href="{{ route('users.show', $user) }}">View User</a>

// কন্ট্রোলারে URL জেনারেশন
public function store(Request $request)
{
    $user = User::create($request->validated());
    return redirect()->route('users.show', $user);
}

// কাস্টম URL জেনারেশন
URL::forceRootUrl('https://example.com');
URL::forceScheme('https');
```

### When? (কখন?)
- লিংক তৈরি করার সময়
- রিডাইরেক্ট করার সময়
- API এনডপয়েন্ট তৈরি করার সময়

---

## 12. Session (সেশন)

### What? (কী?)
ইউজার সেশন ডেটা ম্যানেজ করার জন্য Laravel এর সিস্টেম। রিকোয়েস্টের মধ্যে ডেটা সংরক্ষণ করে।

### Why? (কেন?)
- ইউজার স্টেট ম্যানেজমেন্ট
- ফ্ল্যাশ মেসেজ
- টেম্পোরারি ডেটা সংরক্ষণ
- ইউজার এক্সপেরিয়েন্স

### How? (কিভাবে?)
```php
// সেশন ডেটা সেট
session(['user_id' => 1]);
session()->put('cart', ['item1', 'item2']);

// সেশন ডেটা অ্যাক্সেস
$userId = session('user_id');
$cart = session()->get('cart');

// ফ্ল্যাশ মেসেজ
session()->flash('success', 'User created successfully');
session()->flash('error', 'Something went wrong');

// Blade টেমপ্লেটে ফ্ল্যাশ মেসেজ
@if(session('success'))
    <div class="alert alert-success">
        {{ session('success') }}
    </div>
@endif

// সেশন কনফিগারেশন
'session' => [
    'driver' => env('SESSION_DRIVER', 'file'),
    'lifetime' => env('SESSION_LIFETIME', 120),
    'expire_on_close' => false,
    'encrypt' => false,
    'files' => storage_path('framework/sessions'),
    'connection' => env('SESSION_CONNECTION'),
    'table' => 'sessions',
    'store' => env('SESSION_STORE'),
    'lottery' => [2, 100],
    'cookie' => env(
        'SESSION_COOKIE',
        Str::slug(env('APP_NAME', 'laravel'), '_').'_session'
    ),
    'path' => '/',
    'domain' => env('SESSION_DOMAIN'),
    'secure' => env('SESSION_SECURE_COOKIE'),
    'http_only' => true,
    'same_site' => 'lax',
],
```

### When? (কখন?)
- ইউজার লগইন স্টেট ম্যানেজ করতে
- ফ্ল্যাশ মেসেজ দেখাতে
- টেম্পোরারি ডেটা সংরক্ষণ করতে

---

## 13. Validation (ভ্যালিডেশন)

### What? (কী?)
ইনপুট ডেটা ভ্যালিডেট করার জন্য Laravel এর সিস্টেম। ফর্ম ডেটা, API রিকোয়েস্ট ইত্যাদি ভ্যালিডেট করে।

### Why? (কেন?)
- ডেটা ইন্টিগ্রিটি
- সিকিউরিটি
- ইউজার এক্সপেরিয়েন্স
- ডেটাবেস ইন্টিগ্রিটি

### How? (কিভাবে?)
```php
// কন্ট্রোলারে ভ্যালিডেশন
public function store(Request $request)
{
    $validated = $request->validate([
        'name' => 'required|string|max:255',
        'email' => 'required|email|unique:users,email',
        'password' => 'required|min:8|confirmed',
        'age' => 'required|integer|min:18|max:100',
        'avatar' => 'nullable|image|mimes:jpeg,png,jpg|max:2048',
        'terms' => 'required|accepted',
    ], [
        'name.required' => 'নাম অবশ্যই দিতে হবে',
        'email.unique' => 'এই ইমেইল আগে ব্যবহার করা হয়েছে',
        'password.min' => 'পাসওয়ার্ড কমপক্ষে ৮ অক্ষর হতে হবে',
    ]);

    User::create($validated);
    return redirect()->route('users.index');
}

// কাস্টম ভ্যালিডেশন রুল
class CustomValidationServiceProvider extends ServiceProvider
{
    public function boot()
    {
        Validator::extend('phone', function ($attribute, $value, $parameters, $validator) {
            return preg_match('/^(\+88|88)?(01[3-9]\d{8})$/', $value);
        }, 'ফোন নম্বর সঠিক নয়');
    }
}

// ফর্ম রিকোয়েস্ট ক্লাস
class StoreUserRequest extends FormRequest
{
    public function authorize()
    {
        return true;
    }

    public function rules()
    {
        return [
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8|confirmed',
        ];
    }
}
```

### When? (কখন?)
- ফর্ম সাবমিশন ভ্যালিডেট করতে
- API রিকোয়েস্ট ভ্যালিডেট করতে
- ফাইল আপলোড চেক করতে
- ডেটা ইন্টিগ্রিটি নিশ্চিত করতে

---

## 14. Error Handling (এরর হ্যান্ডলিং)

### What? (কী?)
Laravel এ এরর এবং এক্সেপশন হ্যান্ডল করার সিস্টেম। ইউজার ফ্রেন্ডলি এরর মেসেজ এবং লগিং প্রদান করে।

### Why? (কেন?)
- ইউজার এক্সপেরিয়েন্স
- ডিবাগিং
- সিকিউরিটি
- অ্যাপ্লিকেশন স্টেবিলিটি

### How? (কিভাবে?)
```php
// কাস্টম এরর হ্যান্ডলার
class Handler extends ExceptionHandler
{
    public function register()
    {
        $this->reportable(function (Throwable $e) {
            // এরর লগিং
        });

        $this->renderable(function (ModelNotFoundException $e, $request) {
            if ($request->expectsJson()) {
                return response()->json([
                    'message' => 'Resource not found'
                ], 404);
            }
        });
    }
}

// কন্ট্রোলারে এরর হ্যান্ডলিং
public function show($id)
{
    try {
        $user = User::findOrFail($id);
        return view('users.show', compact('user'));
    } catch (ModelNotFoundException $e) {
        return redirect()->route('users.index')
            ->with('error', 'User not found');
    } catch (\Exception $e) {
        Log::error('Error fetching user: ' . $e->getMessage());
        return redirect()->route('users.index')
            ->with('error', 'Something went wrong');
    }
}

// কাস্টম এক্সেপশন
class CustomException extends Exception
{
    public function render($request)
    {
        if ($request->expectsJson()) {
            return response()->json([
                'message' => $this->getMessage()
            ], 400);
        }
        
        return redirect()->back()->with('error', $this->getMessage());
    }
}
```

### When? (কখন?)
- এক্সেপশন হ্যান্ডল করতে
- ইউজার ফ্রেন্ডলি এরর মেসেজ দেখাতে
- এরর লগিং করতে
- API এরর রেসপন্স তৈরি করতে

---

## 15. Logging (লগিং)

### What? (কী?)
Laravel এ অ্যাপ্লিকেশন ইভেন্ট, এরর এবং ডিবাগিং ইনফরমেশন লগ করার সিস্টেম।

### Why? (কেন?)
- ডিবাগিং
- মনিটরিং
- অডিট ট্রেইল
- পারফরম্যান্স ট্র্যাকিং

### How? (কিভাবে?)
```php
// বেসিক লগিং
Log::info('User logged in', ['user_id' => $user->id]);
Log::error('Database connection failed', ['error' => $e->getMessage()]);
Log::warning('High memory usage detected');
Log::debug('Processing user request', ['request' => $request->all()]);

// কন্টেক্সট সহ লগিং
Log::withContext(['user_id' => $user->id])->info('User action performed');

// কাস্টম লগ চ্যানেল
'channels' => [
    'custom' => [
        'driver' => 'daily',
        'path' => storage_path('logs/custom.log'),
        'level' => env('LOG_LEVEL', 'debug'),
        'days' => 14,
    ],
],

// কন্ট্রোলারে লগিং
public function store(Request $request)
{
    Log::info('Creating new user', [
        'email' => $request->email,
        'ip' => $request->ip()
    ]);

    try {
        $user = User::create($request->validated());
        Log::info('User created successfully', ['user_id' => $user->id]);
        return redirect()->route('users.index');
    } catch (\Exception $e) {
        Log::error('Failed to create user', [
            'error' => $e->getMessage(),
            'data' => $request->validated()
        ]);
        throw $e;
    }
}

// লগ লেভেল কনফিগারেশন
LOG_LEVEL=debug
```

### When? (কখন?)
- অ্যাপ্লিকেশন ইভেন্ট ট্র্যাক করতে
- এরর ডিবাগ করতে
- ইউজার অ্যাক্টিভিটি মনিটর করতে
- পারফরম্যান্স ইস্যু ট্র্যাক করতে
