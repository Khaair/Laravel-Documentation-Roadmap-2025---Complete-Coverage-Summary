# Laravel Documentation Road Map 2025 - Security

## 1. Authentication (অথেনটিকেশন)

### What? (কী?)
ইউজার লগিন এবং রেজিস্ট্রেশন সিস্টেম যা Laravel এর বিল্ট-ইন অথেনটিকেশন ফিচার ব্যবহার করে।

### Why? (কেন?)
- ইউজার সিকিউরিটি
- অ্যাক্সেস কন্ট্রোল
- সেশন ম্যানেজমেন্ট
- ইউজার এক্সপেরিয়েন্স

### How? (কিভাবে?)
```php
// অথেনটিকেশন কন্ট্রোলার
class AuthController extends Controller
{
    public function showLoginForm()
    {
        return view('auth.login');
    }

    public function login(Request $request)
    {
        $credentials = $request->validate([
            'email' => 'required|email',
            'password' => 'required',
        ]);

        if (Auth::attempt($credentials, $request->remember)) {
            $request->session()->regenerate();
            return redirect()->intended('dashboard');
        }

        return back()->withErrors([
            'email' => 'প্রদত্ত তথ্য আমাদের রেকর্ডের সাথে মিলছে না।',
        ]);
    }

    public function logout(Request $request)
    {
        Auth::logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();
        
        return redirect('/');
    }

    public function showRegistrationForm()
    {
        return view('auth.register');
    }

    public function register(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|string|email|max:255|unique:users',
            'password' => 'required|string|min:8|confirmed',
        ]);

        $user = User::create([
            'name' => $validated['name'],
            'email' => $validated['email'],
            'password' => Hash::make($validated['password']),
        ]);

        Auth::login($user);
        return redirect('dashboard');
    }
}

// মিডলওয়্যার ব্যবহার
Route::middleware(['auth'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
    Route::get('/profile', [ProfileController::class, 'show']);
});

// Blade টেমপ্লেটে অথেনটিকেশন চেক
@auth
    <p>স্বাগতম, {{ Auth::user()->name }}!</p>
    <form method="POST" action="{{ route('logout') }}">
        @csrf
        <button type="submit">লগআউট</button>
    </form>
@else
    <a href="{{ route('login') }}">লগইন</a>
    <a href="{{ route('register') }}">রেজিস্টার</a>
@endauth
```

### When? (কখন?)
- ইউজার লগিন সিস্টেম তৈরি করতে
- প্রাইভেট পেজ প্রটেক্ট করতে
- ইউজার প্রোফাইল ম্যানেজ করতে
- অ্যাডমিন প্যানেল তৈরি করতে

---

## 2. Authorization (অথরাইজেশন)

### What? (কী?)
ইউজার পারমিশন এবং রোল-বেসড অ্যাক্সেস কন্ট্রোল সিস্টেম।

### Why? (কেন?)
- রিসোর্স প্রটেকশন
- রোল-বেসড অ্যাক্সেস
- সিকিউরিটি
- ইউজার ম্যানেজমেন্ট

### How? (কিভাবে?)
```php
// পলিসি ক্লাস
class PostPolicy
{
    public function viewAny(User $user)
    {
        return true;
    }

    public function view(User $user, Post $post)
    {
        return $user->id === $post->user_id || $user->is_admin;
    }

    public function create(User $user)
    {
        return $user->is_active;
    }

    public function update(User $user, Post $post)
    {
        return $user->id === $post->user_id || $user->is_admin;
    }

    public function delete(User $user, Post $post)
    {
        return $user->id === $post->user_id || $user->is_admin;
    }
}

// কন্ট্রোলারে পলিসি ব্যবহার
class PostController extends Controller
{
    public function __construct()
    {
        $this->authorizeResource(Post::class, 'post');
    }

    public function show(Post $post)
    {
        $this->authorize('view', $post);
        return view('posts.show', compact('post'));
    }

    public function edit(Post $post)
    {
        $this->authorize('update', $post);
        return view('posts.edit', compact('post'));
    }

    public function destroy(Post $post)
    {
        $this->authorize('delete', $post);
        $post->delete();
        return redirect()->route('posts.index');
    }
}

// Blade টেমপ্লেটে অথরাইজেশন
@can('update', $post)
    <a href="{{ route('posts.edit', $post) }}">সম্পাদনা করুন</a>
@endcan

@can('delete', $post)
    <form method="POST" action="{{ route('posts.destroy', $post) }}">
        @csrf
        @method('DELETE')
        <button type="submit">মুছুন</button>
    </form>
@endcan

// রোল-বেসড অথরাইজেশন
if ($user->hasRole('admin')) {
    // অ্যাডমিন লজিক
}

if ($user->can('manage-users')) {
    // ইউজার ম্যানেজমেন্ট লজিক
}
```

### When? (কখন?)
- ইউজার পারমিশন সেট করতে
- রোল-বেসড অ্যাক্সেস কন্ট্রোল করতে
- রিসোর্স প্রটেকশন করতে
- অ্যাডমিন ফিচার তৈরি করতে

---

## 3. Email Verification (ইমেইল ভেরিফিকেশন)

### What? (কী?)
ইউজার ইমেইল অ্যাড্রেস ভেরিফিকেশন সিস্টেম যা অ্যাকাউন্ট সিকিউরিটি বাড়ায়।

### Why? (কেন?)
- অ্যাকাউন্ট সিকিউরিটি
- স্প্যাম প্রতিরোধ
- ইউজার ভেরিফিকেশন
- কমিউনিকেশন চ্যানেল

### How? (কিভাবে?)
```php
// User মডেলে ইমেইল ভেরিফিকেশন
class User extends Authenticatable
{
    use HasFactory, Notifiable, MustVerifyEmail;

    protected $casts = [
        'email_verified_at' => 'datetime',
    ];
}

// রেজিস্ট্রেশন কন্ট্রোলার
class RegisterController extends Controller
{
    public function register(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|string|email|max:255|unique:users',
            'password' => 'required|string|min:8|confirmed',
        ]);

        $user = User::create([
            'name' => $validated['name'],
            'email' => $validated['email'],
            'password' => Hash::make($validated['password']),
        ]);

        event(new Registered($user));

        Auth::login($user);

        return redirect(RouteServiceProvider::HOME);
    }
}

// ইমেইল ভেরিফিকেশন রাউট
Route::get('/email/verify', function () {
    return view('auth.verify-email');
})->middleware('auth')->name('verification.notice');

Route::get('/email/verify/{id}/{hash}', function (EmailVerificationRequest $request) {
    $request->fulfill();
    return redirect('/home');
})->middleware(['auth', 'signed'])->name('verification.verify');

Route::post('/email/verification-notification', function (Request $request) {
    $request->user()->sendEmailVerificationNotification();
    return back()->with('message', 'ভেরিফিকেশন লিংক পাঠানো হয়েছে!');
})->middleware(['auth', 'throttle:6,1'])->name('verification.send');

// মিডলওয়্যার ব্যবহার
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
});

// কাস্টম ইমেইল ভেরিফিকেশন
class CustomEmailVerification extends Mailable
{
    public $user;
    public $verificationUrl;

    public function __construct($user)
    {
        $this->user = $user;
        $this->verificationUrl = URL::temporarySignedRoute(
            'verification.verify',
            now()->addMinutes(60),
            ['id' => $user->id, 'hash' => sha1($user->email)]
        );
    }

    public function build()
    {
        return $this->markdown('emails.verify-email')
                    ->subject('ইমেইল ভেরিফিকেশন');
    }
}
```

### When? (কখন?)
- ইউজার অ্যাকাউন্ট ভেরিফিকেশন করতে
- স্প্যাম অ্যাকাউন্ট প্রতিরোধ করতে
- সিকিউর কমিউনিকেশন চ্যানেল তৈরি করতে
- অ্যাকাউন্ট সিকিউরিটি বাড়াতে

---

## 4. Encryption (এনক্রিপশন)

### What? (কী?)
ডেটা এনক্রিপশন এবং ডিক্রিপশন সিস্টেম যা সেনসিটিভ ডেটা প্রটেক্ট করে।

### Why? (কেন?)
- ডেটা সিকিউরিটি
- প্রাইভেসি প্রটেকশন
- কমপ্লায়েন্স
- ট্রাস্ট

### How? (কিভাবে?)
```php
// এনক্রিপশন ব্যবহার
class UserController extends Controller
{
    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'ssn' => 'required|string', // সেনসিটিভ ডেটা
        ]);

        $user = User::create([
            'name' => $validated['name'],
            'email' => $validated['email'],
            'ssn' => Crypt::encryptString($validated['ssn']), // এনক্রিপ্ট
        ]);

        return redirect()->route('users.index');
    }

    public function show($id)
    {
        $user = User::findOrFail($id);
        
        // ডিক্রিপ্ট
        $ssn = Crypt::decryptString($user->ssn);
        
        return view('users.show', compact('user', 'ssn'));
    }
}

// মডেলে এনক্রিপশন কাস্ট
class User extends Model
{
    protected $casts = [
        'ssn' => 'encrypted',
        'credit_card' => 'encrypted',
        'personal_data' => 'encrypted:array',
    ];
}

// কাস্টম এনক্রিপশন
class CustomEncryption
{
    public static function encrypt($data, $key = null)
    {
        $key = $key ?: config('app.key');
        $cipher = config('app.cipher');
        
        return openssl_encrypt($data, $cipher, $key, 0, random_bytes(16));
    }

    public static function decrypt($data, $key = null)
    {
        $key = $key ?: config('app.key');
        $cipher = config('app.cipher');
        
        return openssl_decrypt($data, $cipher, $key, 0, substr($data, 0, 16));
    }
}

// এনক্রিপ্টেড কনফিগারেশন
// config/app.php
'encrypted_config' => env('ENCRYPTED_CONFIG'),
```

### When? (কখন?)
- সেনসিটিভ ডেটা স্টোর করতে
- API টোকেন এনক্রিপ্ট করতে
- পারসোনাল ইনফরমেশন প্রটেক্ট করতে
- কমপ্লায়েন্স রিকোয়ারমেন্ট মেট করতে

---

## 5. Hashing (হ্যাশিং)

### What? (কী?)
পাসওয়ার্ড এবং সেনসিটিভ ডেটা হ্যাশিং সিস্টেম যা রিভার্স ইঞ্জিনিয়ারিং প্রতিরোধ করে।

### Why? (কেন?)
- পাসওয়ার্ড সিকিউরিটি
- ডেটা প্রটেকশন
- রিভার্স ইঞ্জিনিয়ারিং প্রতিরোধ
- সিকিউরিটি স্ট্যান্ডার্ড

### How? (কিভাবে?)
```php
// পাসওয়ার্ড হ্যাশিং
class UserController extends Controller
{
    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|string|min:8|confirmed',
        ]);

        $user = User::create([
            'name' => $validated['name'],
            'email' => $validated['email'],
            'password' => Hash::make($validated['password']), // হ্যাশ
        ]);

        return redirect()->route('users.index');
    }

    public function updatePassword(Request $request)
    {
        $request->validate([
            'current_password' => 'required',
            'password' => 'required|string|min:8|confirmed',
        ]);

        $user = auth()->user();

        if (!Hash::check($request->current_password, $user->password)) {
            return back()->withErrors(['current_password' => 'বর্তমান পাসওয়ার্ড সঠিক নয়']);
        }

        $user->update([
            'password' => Hash::make($request->password),
        ]);

        return back()->with('success', 'পাসওয়ার্ড আপডেট করা হয়েছে');
    }
}

// পাসওয়ার্ড ভেরিফিকেশন
if (Hash::check($plainPassword, $hashedPassword)) {
    // পাসওয়ার্ড সঠিক
}

// কাস্টম হ্যাশিং
class CustomHasher
{
    public static function hash($value, $options = [])
    {
        return password_hash($value, PASSWORD_BCRYPT, $options);
    }

    public static function check($value, $hashedValue)
    {
        return password_verify($value, $hashedValue);
    }

    public static function needsRehash($hashedValue, $options = [])
    {
        return password_needs_rehash($hashedValue, PASSWORD_BCRYPT, $options);
    }
}

// মডেলে পাসওয়ার্ড হ্যাশিং
class User extends Model
{
    protected function password(): Attribute
    {
        return new Attribute(
            set: fn ($value) => Hash::make($value),
        );
    }
}
```

### When? (কখন?)
- পাসওয়ার্ড স্টোর করতে
- সেনসিটিভ ডেটা হ্যাশ করতে
- পাসওয়ার্ড ভেরিফিকেশন করতে
- সিকিউরিটি স্ট্যান্ডার্ড মেনে চলতে

---

## 6. Password Reset (পাসওয়ার্ড রিসেট)

### What? (কী?)
ইউজার পাসওয়ার্ড রিসেট সিস্টেম যা ইমেইল ভেরিফিকেশন এর মাধ্যমে কাজ করে।

### Why? (কেন?)
- ইউজার এক্সপেরিয়েন্স
- অ্যাকাউন্ট রিকভারি
- সিকিউরিটি
- অ্যাকাউন্ট ম্যানেজমেন্ট

### How? (কিভাবে?)
```php
// পাসওয়ার্ড রিসেট কন্ট্রোলার
class PasswordResetController extends Controller
{
    public function showLinkRequestForm()
    {
        return view('auth.passwords.email');
    }

    public function sendResetLinkEmail(Request $request)
    {
        $request->validate([
            'email' => 'required|email',
        ]);

        $status = Password::sendResetLink(
            $request->only('email')
        );

        return $status === Password::RESET_LINK_SENT
            ? back()->with(['status' => __($status)])
            : back()->withErrors(['email' => __($status)]);
    }

    public function showResetForm(Request $request, $token)
    {
        return view('auth.passwords.reset', ['token' => $token, 'email' => $request->email]);
    }

    public function reset(Request $request)
    {
        $request->validate([
            'token' => 'required',
            'email' => 'required|email',
            'password' => 'required|confirmed|min:8',
        ]);

        $status = Password::reset(
            $request->only('email', 'password', 'password_confirmation', 'token'),
            function ($user, $password) {
                $user->forceFill([
                    'password' => Hash::make($password),
                    'remember_token' => Str::random(60),
                ])->save();

                event(new PasswordReset($user));
            }
        );

        return $status === Password::PASSWORD_RESET
            ? redirect()->route('login')->with('status', __($status))
            : back()->withErrors(['email' => [__($status)]]);
    }
}

// পাসওয়ার্ড রিসেট রাউট
Route::get('forgot-password', [PasswordResetController::class, 'showLinkRequestForm'])
    ->name('password.request');

Route::post('forgot-password', [PasswordResetController::class, 'sendResetLinkEmail'])
    ->name('password.email');

Route::get('reset-password/{token}', [PasswordResetController::class, 'showResetForm'])
    ->name('password.reset');

Route::post('reset-password', [PasswordResetController::class, 'reset'])
    ->name('password.update');

// কাস্টম পাসওয়ার্ড রিসেট ইমেইল
class CustomPasswordReset extends Mailable
{
    public $token;
    public $user;

    public function __construct($token, $user)
    {
        $this->token = $token;
        $this->user = $user;
    }

    public function build()
    {
        return $this->markdown('emails.password-reset')
                    ->subject('পাসওয়ার্ড রিসেট লিংক');
    }
}

// Blade টেমপ্লেট (resources/views/auth/passwords/email.blade.php)
@extends('layouts.app')

@section('content')
<div class="container">
    <div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card">
                <div class="card-header">পাসওয়ার্ড রিসেট</div>

                <div class="card-body">
                    @if (session('status'))
                        <div class="alert alert-success" role="alert">
                            {{ session('status') }}
                        </div>
                    @endif

                    <form method="POST" action="{{ route('password.email') }}">
                        @csrf

                        <div class="form-group">
                            <label for="email">ইমেইল অ্যাড্রেস</label>
                            <input id="email" type="email" class="form-control @error('email') is-invalid @enderror" 
                                   name="email" value="{{ old('email') }}" required autocomplete="email" autofocus>

                            @error('email')
                                <span class="invalid-feedback" role="alert">
                                    <strong>{{ $message }}</strong>
                                </span>
                            @enderror
                        </div>

                        <div class="form-group">
                            <button type="submit" class="btn btn-primary">
                                পাসওয়ার্ড রিসেট লিংক পাঠান
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
@endsection
```

### When? (কখন?)
- ইউজার পাসওয়ার্ড ভুলে গেলে
- অ্যাকাউন্ট সিকিউরিটি বাড়াতে
- ইউজার এক্সপেরিয়েন্স উন্নত করতে
- অ্যাকাউন্ট রিকভারি সিস্টেম তৈরি করতে

---

## 7. CSRF Protection (CSRF প্রটেকশন)

### What? (কী?)
Cross-Site Request Forgery আক্রমণ প্রতিরোধ করার জন্য Laravel এর বিল্ট-ইন সিকিউরিটি সিস্টেম।

### Why? (কেন?)
- সিকিউরিটি
- অথেনটিকেশন প্রটেকশন
- ডেটা ইন্টিগ্রিটি
- অ্যাটাক প্রতিরোধ

### How? (কিভাবে?)
```php
// CSRF টোকেন ব্যবহার
<form method="POST" action="{{ route('users.store') }}">
    @csrf
    <input type="text" name="name" required>
    <input type="email" name="email" required>
    <button type="submit">সাবমিট</button>
</form>

// AJAX রিকোয়েস্টে CSRF টোকেন
$.ajaxSetup({
    headers: {
        'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
    }
});

// মেটা ট্যাগ (layout.blade.php)
<meta name="csrf-token" content="{{ csrf_token() }}">

// কন্ট্রোলারে CSRF এক্সেম্পশন
class ApiController extends Controller
{
    public function __construct()
    {
        $this->middleware('auth:sanctum');
        $this->middleware('csrf')->except(['publicEndpoint']);
    }
}

// কাস্টম CSRF মিডলওয়্যার
class CustomCsrfMiddleware
{
    public function handle($request, Closure $next)
    {
        if ($request->isMethod('POST') || $request->isMethod('PUT') || $request->isMethod('DELETE')) {
            if (!$request->hasValidSignature()) {
                abort(419, 'CSRF token mismatch');
            }
        }

        return $next($request);
    }
}

// CSRF টোকেন ভ্যালিডেশন
if (!Hash::check($request->input('_token'), $request->session()->token())) {
    throw new TokenMismatchException('CSRF token mismatch');
}
```

### When? (কখন?)
- ফর্ম সাবমিশন প্রটেক্ট করতে
- API এন্ডপয়েন্ট সিকিউর করতে
- অথেনটিকেশন প্রটেকশন করতে
- সিকিউর ওয়েব অ্যাপ্লিকেশন তৈরি করতে

---

## 8. XSS Protection (XSS প্রটেকশন)

### What? (কী?)
Cross-Site Scripting আক্রমণ প্রতিরোধ করার জন্য Laravel এর বিল্ট-ইন সিকিউরিটি ফিচার।

### Why? (কেন?)
- সিকিউরিটি
- ইউজার ডেটা প্রটেকশন
- অ্যাটাক প্রতিরোধ
- ওয়েব অ্যাপ্লিকেশন সিকিউরিটি

### How? (কিভাবে?)
```php
// Blade টেমপ্লেটে XSS প্রটেকশন
{{-- সেফ আউটপুট --}}
{{ $user->name }}

{{-- HTML আউটপুট (সাবধানতার সাথে) --}}
{!! $user->bio !!}

{{-- সেফ HTML --}}
{!! e($user->bio) !!}

// কন্ট্রোলারে ডেটা স্যানিটাইজেশন
class UserController extends Controller
{
    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'bio' => 'nullable|string|max:1000',
        ]);

        // HTML স্যানিটাইজেশন
        $sanitizedBio = strip_tags($validated['bio'], '<p><br><strong><em>');

        $user = User::create([
            'name' => $validated['name'],
            'bio' => $sanitizedBio,
        ]);

        return redirect()->route('users.index');
    }
}

// কাস্টম XSS প্রটেকশন
class XssProtection
{
    public static function sanitize($input, $allowedTags = [])
    {
        if (is_array($input)) {
            return array_map([self::class, 'sanitize'], $input);
        }

        if (is_string($input)) {
            return strip_tags($input, implode('', $allowedTags));
        }

        return $input;
    }

    public static function escape($input)
    {
        return htmlspecialchars($input, ENT_QUOTES, 'UTF-8');
    }
}

// মিডলওয়্যারে XSS প্রটেকশন
class XssMiddleware
{
    public function handle($request, Closure $next)
    {
        $input = $request->all();
        $sanitized = XssProtection::sanitize($input, ['<p>', '<br>', '<strong>', '<em>']);
        $request->merge($sanitized);

        return $next($request);
    }
}
```

### When? (কখন?)
- ইউজার ইনপুট প্রসেস করতে
- HTML কন্টেন্ট রেন্ডার করতে
- ইউজার জেনারেটেড কন্টেন্ট ডিসপ্লে করতে
- সিকিউর ওয়েব অ্যাপ্লিকেশন তৈরি করতে

---

## 9. SQL Injection Protection (SQL ইনজেকশন প্রটেকশন)

### What? (কী?)
SQL ইনজেকশন আক্রমণ প্রতিরোধ করার জন্য Laravel এর বিল্ট-ইন প্রটেকশন সিস্টেম।

### Why? (কেন?)
- ডেটাবেস সিকিউরিটি
- ডেটা ইন্টিগ্রিটি
- অ্যাটাক প্রতিরোধ
- সিকিউর কোডিং

### How? (কিভাবে?)
```php
// Eloquent ORM ব্যবহার (সেফ)
$users = User::where('email', $email)->get();

// Query Builder ব্যবহার (সেফ)
$users = DB::table('users')->where('email', $email)->get();

// Prepared Statements ব্যবহার
$users = DB::select('SELECT * FROM users WHERE email = ?', [$email]);

// কন্ট্রোলারে সেফ কুয়েরি
class UserController extends Controller
{
    public function search(Request $request)
    {
        $query = $request->get('q');
        
        // সেফ সার্চ
        $users = User::where('name', 'LIKE', "%{$query}%")
                    ->orWhere('email', 'LIKE', "%{$query}%")
                    ->get();

        return view('users.search', compact('users'));
    }

    public function filter(Request $request)
    {
        $filters = $request->only(['role', 'status', 'created_at']);
        
        $query = User::query();
        
        foreach ($filters as $field => $value) {
            if ($value) {
                $query->where($field, $value);
            }
        }
        
        $users = $query->get();
        
        return response()->json($users);
    }
}

// কাস্টম কুয়েরি স্কোপ
class User extends Model
{
    public function scopeActive($query)
    {
        return $query->where('is_active', true);
    }

    public function scopeByRole($query, $role)
    {
        return $query->where('role', $role);
    }

    public function scopeSearch($query, $term)
    {
        return $query->where(function ($q) use ($term) {
            $q->where('name', 'LIKE', "%{$term}%")
              ->orWhere('email', 'LIKE', "%{$term}%");
        });
    }
}

// রাও কুয়েরি (সাবধানতার সাথে)
$users = DB::select("
    SELECT u.*, COUNT(p.id) as post_count 
    FROM users u 
    LEFT JOIN posts p ON u.id = p.user_id 
    WHERE u.created_at > ? 
    GROUP BY u.id
", [now()->subDays(30)]);
```

### When? (কখন?)
- ডেটাবেস কুয়েরি লিখতে
- ইউজার ইনপুট প্রসেস করতে
- সার্চ ফাংশনালিটি তৈরি করতে
- ডেটা ফিল্টারিং করতে

---

## 10. Security Headers (সিকিউরিটি হেডার)

### What? (কী?)
HTTP সিকিউরিটি হেডার যা ওয়েব অ্যাপ্লিকেশন সিকিউরিটি বাড়ায়।

### Why? (কেন?)
- ওয়েব সিকিউরিটি
- অ্যাটাক প্রতিরোধ
- ব্রাউজার সিকিউরিটি
- কমপ্লায়েন্স

### How? (কিভাবে?)
```php
// মিডলওয়্যারে সিকিউরিটি হেডার
class SecurityHeaders
{
    public function handle($request, Closure $next)
    {
        $response = $next($request);

        $response->headers->set('X-Frame-Options', 'SAMEORIGIN');
        $response->headers->set('X-Content-Type-Options', 'nosniff');
        $response->headers->set('X-XSS-Protection', '1; mode=block');
        $response->headers->set('Referrer-Policy', 'strict-origin-when-cross-origin');
        $response->headers->set('Content-Security-Policy', "default-src 'self'");
        $response->headers->set('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');

        return $response;
    }
}

// কনফিগারেশন ফাইলে সিকিউরিটি হেডার
// config/security.php
return [
    'headers' => [
        'X-Frame-Options' => 'SAMEORIGIN',
        'X-Content-Type-Options' => 'nosniff',
        'X-XSS-Protection' => '1; mode=block',
        'Referrer-Policy' => 'strict-origin-when-cross-origin',
        'Content-Security-Policy' => "default-src 'self'; script-src 'self' 'unsafe-inline'",
        'Strict-Transport-Security' => 'max-age=31536000; includeSubDomains',
    ],
];

// কন্ট্রোলারে সিকিউরিটি হেডার
class SecureController extends Controller
{
    public function index()
    {
        $response = response()->view('secure.index');
        
        $response->headers->set('X-Custom-Security-Header', 'value');
        
        return $response;
    }
}

// কাস্টম সিকিউরিটি মিডলওয়্যার
class CustomSecurityMiddleware
{
    public function handle($request, Closure $next)
    {
        $response = $next($request);

        // CORS হেডার
        $response->headers->set('Access-Control-Allow-Origin', config('app.url'));
        $response->headers->set('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS');
        $response->headers->set('Access-Control-Allow-Headers', 'Content-Type, Authorization');

        // কাস্টম সিকিউরিটি হেডার
        $response->headers->set('X-Powered-By', 'Laravel');
        $response->headers->set('X-Application-Version', config('app.version'));

        return $response;
    }
}
```

### When? (কখন?)
- ওয়েব অ্যাপ্লিকেশন সিকিউর করতে
- ব্রাউজার সিকিউরিটি বাড়াতে
- অ্যাটাক প্রতিরোধ করতে
- সিকিউরিটি কমপ্লায়েন্স মেট করতে
