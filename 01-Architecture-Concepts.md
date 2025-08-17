# Laravel Documentation Road Map 2025 - Architecture Concepts

## 1. Request Life Cycle (রিকোয়েস্ট লাইফ সাইকেল)

### What? (কী?)
Laravel এ একটি HTTP রিকোয়েস্ট কিভাবে প্রসেস হয় তার সম্পূর্ণ প্রক্রিয়া। এটি Laravel এর মূল আর্কিটেকচার বুঝতে সাহায্য করে।

### Why? (কেন?)
- Laravel এর অভ্যন্তরীণ কাজকর্ম বুঝতে
- ডিবাগিং এবং পারফরম্যান্স অপটিমাইজেশন
- কাস্টম মিডলওয়্যার এবং সার্ভিস প্রোভাইডার তৈরি করতে

### How? (কিভাবে?)
```php
// রিকোয়েস্ট লাইফ সাইকেলের ধাপসমূহ:
// 1. public/index.php লোড হয়
// 2. Composer autoloader লোড হয়
// 3. Laravel application bootstrap হয়
// 4. HTTP kernel instantiate হয়
// 5. Request object তৈরি হয়
// 6. Middleware stack প্রসেস হয়
// 7. Router dispatch হয়
// 8. Controller method কল হয়
// 9. Response return হয়
```

### When? (কখন?)
- নতুন Laravel প্রজেক্ট শুরু করার সময়
- কাস্টম মিডলওয়্যার তৈরি করার সময়
- পারফরম্যান্স ইস্যু ডিবাগ করার সময়

---

## 2. Service Container (সার্ভিস কন্টেইনার)

### What? (কী?)
Laravel এর ডিপেন্ডেন্সি ইনজেকশন কন্টেইনার। এটি ক্লাস ইনস্ট্যান্স তৈরি করে এবং তাদের ডিপেন্ডেন্সি ম্যানেজ করে।

### Why? (কেন?)
- লুজ কাপলিং (Loose Coupling) অর্জন
- টেস্টেবিল কোড লেখা
- ডিপেন্ডেন্সি ম্যানেজমেন্ট

### How? (কিভাবে?)
```php
// সার্ভিস কন্টেইনারে বাইন্ডিং
$this->app->bind('UserRepository', function ($app) {
    return new UserRepository(new DatabaseConnection());
});

// রেজলভিং
$userRepo = app('UserRepository');

// সিঙ্গলটন বাইন্ডিং
$this->app->singleton('CacheManager', function ($app) {
    return new CacheManager();
});
```

### When? (কখন?)
- ইন্টারফেস ইমপ্লিমেন্টেশন বাইন্ড করার সময়
- কনফিগারেশন ভ্যালু ইনজেক্ট করার সময়
- টেস্টিং এর জন্য মক অবজেক্ট বাইন্ড করার সময়

---

## 3. Service Providers (সার্ভিস প্রোভাইডার)

### What? (কী?)
Laravel এ অ্যাপ্লিকেশন বুটস্ট্র্যাপ করার জন্য ব্যবহৃত ক্লাস। সার্ভিস রেজিস্ট্রেশন, বাইন্ডিং এবং কনফিগারেশন এখানে করা হয়।

### Why? (কেন?)
- অ্যাপ্লিকেশন সেটআপ এবং কনফিগারেশন
- সার্ভিস রেজিস্ট্রেশন
- বুটস্ট্র্যাপিং লজিক

### How? (কিভাবে?)
```php
// কাস্টম সার্ভিস প্রোভাইডার
class CustomServiceProvider extends ServiceProvider
{
    public function register()
    {
        $this->app->bind('custom.service', function ($app) {
            return new CustomService();
        });
    }

    public function boot()
    {
        // বুট মেথডে কনফিগারেশন
        View::composer('*', function ($view) {
            $view->with('user', auth()->user());
        });
    }
}

// config/app.php তে রেজিস্টার
'providers' => [
    App\Providers\CustomServiceProvider::class,
],
```

### When? (কখন?)
- নতুন প্যাকেজ ইন্টিগ্রেট করার সময়
- কাস্টম সার্ভিস রেজিস্টার করার সময়
- অ্যাপ্লিকেশন লেভেল কনফিগারেশন করার সময়

---

## 4. Facades (ফ্যাসেড)

### What? (কী?)
স্ট্যাটিক ইন্টারফেস যা Laravel এর সার্ভিস কন্টেইনার থেকে অবজেক্ট অ্যাক্সেস করার সুবিধা দেয়।

### Why? (কেন?)
- সহজ এবং পরিষ্কার API
- টেস্টেবিল কোড
- স্ট্যাটিক মেথড কলের সুবিধা

### How? (কিভাবে?)
```php
// বিল্ট-ইন ফ্যাসেড ব্যবহার
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;

// ক্যাশে ডেটা সেভ
Cache::put('key', 'value', 3600);

// ডেটাবেস কুয়েরি
$users = DB::table('users')->get();

// কাস্টম ফ্যাসেড তৈরি
class CustomFacade extends Facade
{
    protected static function getFacadeAccessor()
    {
        return 'custom.service';
    }
}
```

### When? (কখন?)
- সার্ভিস কন্টেইনার থেকে অবজেক্ট অ্যাক্সেস করার সময়
- ক্লিন এবং রিডেবল API তৈরি করার সময়
- টেস্টিং এর জন্য মকিং করার সময়

---

## 5. Middleware (মিডলওয়্যার)

### What? (কী?)
HTTP রিকোয়েস্ট এবং রেসপন্স ফিল্টার করার জন্য ব্যবহৃত মেকানিজম। রিকোয়েস্ট প্রসেস করার আগে এবং রেসপন্স পাঠানোর আগে চেক করে।

### Why? (কেন?)
- অথেনটিকেশন চেক
- CSRF প্রটেকশন
- রেট লিমিটিং
- রিকোয়েস্ট ভ্যালিডেশন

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
```

### When? (কখন?)
- ইউজার অথেনটিকেশন চেক করার সময়
- API রেট লিমিটিং করার সময়
- রিকোয়েস্ট লগিং করার সময়
- রেসপন্স হেডার মডিফাই করার সময়
