# Laravel Documentation Road Map 2025 - Digging Deeper

## 1. Artisan Console (আর্টিসান কনসোল)

### What? (কী?)
Laravel এর কমান্ড-লাইন ইন্টারফেস যা অ্যাপ্লিকেশন ডেভেলপমেন্ট এবং মেইনটেনেন্সের জন্য ব্যবহৃত হয়।

### Why? (কেন?)
- অটোমেটেড টাস্ক পারফর্ম
- কোড জেনারেশন
- ডেটাবেস মাইগ্রেশন
- অ্যাপ্লিকেশন মেইনটেনেন্স

### How? (কিভাবে?)
```php
// কাস্টম আর্টিসান কমান্ড তৈরি
class CreateUserCommand extends Command
{
    protected $signature = 'user:create {name} {email} {--admin}';
    protected $description = 'Create a new user';

    public function handle()
    {
        $name = $this->argument('name');
        $email = $this->argument('email');
        $isAdmin = $this->option('admin');

        $user = User::create([
            'name' => $name,
            'email' => $email,
            'password' => Hash::make('password'),
            'is_admin' => $isAdmin,
        ]);

        $this->info("User {$user->name} created successfully!");
    }
}

// কমান্ড রেজিস্টার (app/Console/Kernel.php)
protected $commands = [
    \App\Console\Commands\CreateUserCommand::class,
];

// কমান্ড ব্যবহার
// php artisan user:create "John Doe" "john@example.com" --admin
```

### When? (কখন?)
- অটোমেটেড টাস্ক পারফর্ম করতে
- কোড জেনারেশন করতে
- ডেটাবেস সিডিং করতে
- অ্যাডমিন টাস্ক পারফর্ম করতে

---

## 2. Broadcasting (ব্রডকাস্টিং)

### What? (কী?)
রিয়েল-টাইম ইভেন্ট ব্রডকাস্টিং সিস্টেম যা WebSocket, Pusher, Redis ইত্যাদি ব্যবহার করে।

### Why? (কেন?)
- রিয়েল-টাইম নোটিফিকেশন
- লাইভ চ্যাট
- লাইভ আপডেট
- ইন্টারেক্টিভ ইউজার এক্সপেরিয়েন্স

### How? (কিভাবে?)
```php
// ইভেন্ট ক্লাস
class UserRegistered implements ShouldBroadcast
{
    use InteractsWithSockets, SerializesModels;

    public $user;

    public function __construct($user)
    {
        $this->user = $user;
    }

    public function broadcastOn()
    {
        return new Channel('users');
    }

    public function broadcastAs()
    {
        return 'user.registered';
    }
}

// কন্ট্রোলারে ইভেন্ট ব্রডকাস্ট
public function store(Request $request)
{
    $user = User::create($request->validated());
    
    event(new UserRegistered($user));
    
    return response()->json(['message' => 'User created']);
}

// JavaScript এ লিসেন
Echo.channel('users')
    .listen('user.registered', (e) => {
        console.log('New user:', e.user);
        // UI আপডেট
    });
```

### When? (কখন?)
- রিয়েল-টাইম নোটিফিকেশন তৈরি করতে
- লাইভ চ্যাট অ্যাপ্লিকেশন তৈরি করতে
- লাইভ ড্যাশবোর্ড তৈরি করতে
- রিয়েল-টাইম আপডেট প্রদান করতে

---

## 3. Cache (ক্যাশ)

### What? (কী?)
ডেটা ক্যাশিং সিস্টেম যা অ্যাপ্লিকেশন পারফরম্যান্স বাড়ায়। Redis, Memcached, Database ইত্যাদি ব্যবহার করে।

### Why? (কেন?)
- পারফরম্যান্স অপটিমাইজেশন
- ডেটাবেস লোড কমানো
- রেসপন্স টাইম কমানো
- স্কেলেবিলিটি

### How? (কিভাবে?)
```php
// ক্যাশ ব্যবহার
class UserController extends Controller
{
    public function index()
    {
        $users = Cache::remember('users.all', 3600, function () {
            return User::all();
        });

        return view('users.index', compact('users'));
    }

    public function show($id)
    {
        $user = Cache::remember("user.{$id}", 1800, function () use ($id) {
            return User::findOrFail($id);
        });

        return view('users.show', compact('user'));
    }

    public function store(Request $request)
    {
        $user = User::create($request->validated());
        
        // ক্যাশ ইনভ্যালিডেট
        Cache::forget('users.all');
        
        return redirect()->route('users.index');
    }
}

// ক্যাশ ট্যাগ ব্যবহার
Cache::tags(['users', 'admin'])->put('key', 'value', 3600);
Cache::tags('users')->flush();
```

### When? (কখন?)
- ডেটাবেস কুয়েরি ক্যাশ করতে
- API রেসপন্স ক্যাশ করতে
- কমপিউটেশনালি এক্সপেনসিভ অপারেশন ক্যাশ করতে
- পারফরম্যান্স অপটিমাইজ করতে

---

## 4. Collections (কলেকশন)

### What? (কী?)
PHP অ্যারে ম্যানিপুলেশন এর জন্য Laravel এর শক্তিশালী ক্লাস। ফ্লুয়েন্ট API এবং চেইনিং মেথড প্রদান করে।

### Why? (কেন?)
- অ্যারে ম্যানিপুলেশন
- ফ্লুয়েন্ট API
- চেইনিং মেথড
- রিডেবল কোড

### How? (কিভাবে?)
```php
// কলেকশন ব্যবহার
$users = User::all();

// ফিল্টারিং
$activeUsers = $users->filter(function ($user) {
    return $user->is_active;
});

// ম্যাপিং
$userNames = $users->map(function ($user) {
    return $user->name;
});

// গ্রুপিং
$usersByRole = $users->groupBy('role');

// চেইনিং
$result = $users
    ->filter(fn($user) => $user->is_active)
    ->map(fn($user) => [
        'id' => $user->id,
        'name' => $user->name,
        'email' => $user->email
    ])
    ->sortBy('name')
    ->values();

// কাস্টম কলেকশন
class UserCollection extends Collection
{
    public function active()
    {
        return $this->filter(fn($user) => $user->is_active);
    }

    public function admins()
    {
        return $this->filter(fn($user) => $user->is_admin);
    }
}
```

### When? (কখন?)
- অ্যারে ডেটা ম্যানিপুলেট করতে
- ডেটা ফিল্টারিং এবং সর্টিং করতে
- ডেটা ট্রান্সফরমেশন করতে
- কমপ্লেক্স ডেটা অপারেশন পারফর্ম করতে

---

## 5. Events (ইভেন্ট)

### What? (কী?)
অ্যাপ্লিকেশনের বিভিন্ন অংশের মধ্যে লুজ কাপলিং যোগাযোগের জন্য ব্যবহৃত সিস্টেম।

### Why? (কেন?)
- লুজ কাপলিং
- কোড অরগানাইজেশন
- এক্সটেনসিবিলিটি
- টেস্টেবিলিটি

### How? (কিভাবে?)
```php
// ইভেন্ট ক্লাস
class UserRegistered
{
    use SerializesModels;

    public $user;

    public function __construct($user)
    {
        $this->user = $user;
    }
}

// লিসেনার ক্লাস
class SendWelcomeEmail
{
    public function handle(UserRegistered $event)
    {
        Mail::to($event->user->email)->send(new WelcomeMail($event->user));
    }
}

// ইভেন্ট রেজিস্টার (EventServiceProvider)
protected $listen = [
    UserRegistered::class => [
        SendWelcomeEmail::class,
        CreateUserProfile::class,
        SendAdminNotification::class,
    ],
];

// ইভেন্ট ফায়ার
public function store(Request $request)
{
    $user = User::create($request->validated());
    
    event(new UserRegistered($user));
    
    return redirect()->route('users.index');
}
```

### When? (কখন?)
- অ্যাপ্লিকেশন লজিক ডিকাপল করতে
- নোটিফিকেশন সিস্টেম তৈরি করতে
- অডিট লগিং করতে
- এক্সটার্নাল সার্ভিস ইন্টিগ্রেট করতে

---

## 6. File Storage (ফাইল স্টোরেজ)

### What? (কী?)
ফাইল আপলোড এবং স্টোরেজ ম্যানেজমেন্ট সিস্টেম। লোকাল, S3, FTP ইত্যাদি ড্রাইভার সাপোর্ট করে।

### Why? (কেন?)
- ফাইল ম্যানেজমেন্ট
- মাল্টিপল স্টোরেজ অপশন
- সিকিউর ফাইল হ্যান্ডলিং
- স্কেলেবিলিটি

### How? (কিভাবে?)
```php
// ফাইল আপলোড
public function store(Request $request)
{
    $request->validate([
        'avatar' => 'required|image|max:2048',
        'document' => 'nullable|file|mimes:pdf,doc,docx|max:5120',
    ]);

    $user = new User($request->except(['avatar', 'document']));

    // অ্যাভাটার স্টোর
    if ($request->hasFile('avatar')) {
        $avatarPath = $request->file('avatar')->store('avatars', 'public');
        $user->avatar = $avatarPath;
    }

    // ডকুমেন্ট স্টোর
    if ($request->hasFile('document')) {
        $docPath = $request->file('document')->store('documents', 's3');
        $user->document = $docPath;
    }

    $user->save();
}

// ফাইল ডাউনলোড
public function download($id)
{
    $user = User::findOrFail($id);
    
    if (Storage::disk('s3')->exists($user->document)) {
        return Storage::disk('s3')->download($user->document);
    }
    
    abort(404, 'File not found');
}

// ফাইল ডিলিট
public function destroy($id)
{
    $user = User::findOrFail($id);
    
    if ($user->avatar) {
        Storage::disk('public')->delete($user->avatar);
    }
    
    if ($user->document) {
        Storage::disk('s3')->delete($user->document);
    }
    
    $user->delete();
}
```

### When? (কখন?)
- ইউজার প্রোফাইল পিকচার আপলোড করতে
- ডকুমেন্ট আপলোড করতে
- ইমেজ প্রসেসিং করতে
- ফাইল শেয়ারিং সিস্টেম তৈরি করতে

---

## 7. Queues (কিউ)

### What? (কী?)
ব্যাকগ্রাউন্ড জব প্রসেসিং সিস্টেম যা অ্যাপ্লিকেশন পারফরম্যান্স বাড়ায়।

### Why? (কেন?)
- পারফরম্যান্স অপটিমাইজেশন
- ব্যাকগ্রাউন্ড প্রসেসিং
- স্কেলেবিলিটি
- ইউজার এক্সপেরিয়েন্স

### How? (কিভাবে?)
```php
// জব ক্লাস
class SendWelcomeEmail implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public $user;
    public $tries = 3;
    public $timeout = 30;

    public function __construct($user)
    {
        $this->user = $user;
    }

    public function handle()
    {
        Mail::to($this->user->email)->send(new WelcomeMail($this->user));
    }

    public function failed(Throwable $exception)
    {
        Log::error('Welcome email failed for user: ' . $this->user->id);
    }
}

// কন্ট্রোলারে জব ডিসপ্যাচ
public function store(Request $request)
{
    $user = User::create($request->validated());
    
    SendWelcomeEmail::dispatch($user)->delay(now()->addMinutes(5));
    
    return redirect()->route('users.index');
}

// ব্যাচ জব
class ProcessUsers implements ShouldQueue
{
    use Batchable, Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public function handle()
    {
        User::chunk(100, function ($users) {
            foreach ($users as $user) {
                ProcessUser::dispatch($user);
            }
        });
    }
}
```

### When? (কখন?)
- ইমেইল সেন্ডিং করতে
- হেভি প্রসেসিং টাস্ক পারফর্ম করতে
- রিপোর্ট জেনারেশন করতে
- ডেটা ইমপোর্ট/এক্সপোর্ট করতে

---

## 8. Task Scheduling (টাস্ক স্কেডুলিং)

### What? (কী?)
অটোমেটেড টাস্ক স্কেডুলিং সিস্টেম যা ক্রন জবের মতো কাজ করে।

### Why? (কেন?)
- অটোমেটেড টাস্ক এক্সিকিউশন
- রেগুলার মেইনটেনেন্স
- ডেটা ক্লিনআপ
- রিপোর্ট জেনারেশন

### How? (কিভাবে?)
```php
// স্কেডুলার কনফিগার (app/Console/Kernel.php)
protected function schedule(Schedule $schedule)
{
    // ডেইলি ব্যাকআপ
    $schedule->command('backup:run')->daily();
    
    // হোর্লি ক্যাশ ক্লিয়ার
    $schedule->command('cache:clear')->hourly();
    
    // উইকলি রিপোর্ট
    $schedule->command('report:generate')->weekly();
    
    // কাস্টম কমান্ড
    $schedule->call(function () {
        User::where('last_login', '<', now()->subMonths(6))->delete();
    })->monthly();
    
    // আর্টিসান কমান্ড
    $schedule->command('emails:send')->everyMinute();
    
    // ক্লোজার
    $schedule->call(function () {
        DB::table('temp_files')->where('created_at', '<', now()->subDays(7))->delete();
    })->daily();
}

// স্কেডুলার রান
// php artisan schedule:run
// বা cron job: * * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```

### When? (কখন?)
- রেগুলার ব্যাকআপ নিতে
- ডেটা ক্লিনআপ করতে
- রিপোর্ট জেনারেট করতে
- সিস্টেম মেইনটেনেন্স করতে

---

## 9. Rate Limiting (রেট লিমিটিং)

### What? (কী?)
API এবং রাউটে রিকোয়েস্ট লিমিটিং সিস্টেম যা অ্যাবিউজ প্রতিরোধ করে।

### Why? (কেন?)
- সিকিউরিটি
- রিসোর্স প্রটেকশন
- API অ্যাবিউজ প্রতিরোধ
- পারফরম্যান্স প্রটেকশন

### How? (কিভাবে?)
```php
// রাউটে রেট লিমিটিং
Route::middleware(['throttle:60,1'])->group(function () {
    Route::get('/api/users', [UserController::class, 'index']);
});

// কাস্টম রেট লিমিটার
class CustomRateLimiter
{
    public function handle($request, Closure $next)
    {
        $key = 'api:' . $request->ip();
        $maxAttempts = 100;
        $decayMinutes = 1;

        if (RateLimiter::tooManyAttempts($key, $maxAttempts)) {
            return response()->json([
                'message' => 'Too many requests'
            ], 429);
        }

        RateLimiter::hit($key, $decayMinutes * 60);

        $response = $next($request);

        return $response->header('X-RateLimit-Limit', $maxAttempts)
                       ->header('X-RateLimit-Remaining', RateLimiter::remaining($key, $maxAttempts));
    }
}

// কন্ট্রোলারে রেট লিমিটিং
class ApiController extends Controller
{
    public function __construct()
    {
        $this->middleware('throttle:api');
    }

    public function index()
    {
        return response()->json(User::all());
    }
}
```

### When? (কখন?)
- API এন্ডপয়েন্ট প্রটেক্ট করতে
- লগিন অ্যাটেম্পট লিমিট করতে
- ফাইল আপলোড লিমিট করতে
- স্প্যাম প্রতিরোধ করতে

---

## 10. Localization (লোকালাইজেশন)

### What? (কী?)
মাল্টি-ল্যাঙ্গুয়েজ সাপোর্ট সিস্টেম যা অ্যাপ্লিকেশনকে বিভিন্ন ভাষায় প্রদান করতে সাহায্য করে।

### Why? (কেন?)
- গ্লোবাল অডিয়েন্স
- ইউজার এক্সপেরিয়েন্স
- মার্কেট এক্সপ্যানশন
- অ্যাক্সেসিবিলিটি

### How? (কিভাবে?)
```php
// ভাষা ফাইল (resources/lang/bn/messages.php)
return [
    'welcome' => 'স্বাগতম',
    'users' => 'ব্যবহারকারী',
    'create' => 'তৈরি করুন',
    'edit' => 'সম্পাদনা করুন',
    'delete' => 'মুছুন',
    'save' => 'সংরক্ষণ করুন',
    'cancel' => 'বাতিল করুন',
];

// কন্ট্রোলারে ভাষা সেট
public function index()
{
    App::setLocale('bn');
    
    $users = User::all();
    return view('users.index', compact('users'));
}

// Blade টেমপ্লেটে ভাষা ব্যবহার
<h1>{{ __('messages.welcome') }}</h1>
<p>{{ trans_choice('messages.users', $users->count()) }}</p>

// রাউটে ভাষা প্যারামিটার
Route::get('{locale}/users', [UserController::class, 'index'])
    ->where('locale', '[a-z]{2}');

// মিডলওয়্যারে ভাষা সেট
class SetLocale
{
    public function handle($request, Closure $next)
    {
        $locale = $request->segment(1);
        
        if (in_array($locale, ['en', 'bn'])) {
            App::setLocale($locale);
        }
        
        return $next($request);
    }
}
```

### When? (কখন?)
- মাল্টি-ল্যাঙ্গুয়েজ অ্যাপ্লিকেশন তৈরি করতে
- গ্লোবাল মার্কেটে অ্যাপ্লিকেশন লঞ্চ করতে
- ইউজার প্রেফারেন্স অনুযায়ী ভাষা প্রদান করতে
- অ্যাক্সেসিবিলিটি বাড়াতে

---

## 11. Concurrency (কনকারেন্সি)

### What? (কী?)
একই সময়ে একাধিক প্রসেস বা থ্রেড একসাথে কাজ করার ক্ষমতা। Laravel এ কনকারেন্সি ম্যানেজমেন্টের বিভিন্ন পদ্ধতি।

### Why? (কেন?)
- পারফরম্যান্স অপটিমাইজেশন
- রিসোর্স ইউটিলাইজেশন
- স্কেলেবিলিটি
- ইউজার এক্সপেরিয়েন্স

### How? (কিভাবে?)
```php
// কনকারেন্ট জব প্রসেসিং
class ProcessUsersJob implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public $timeout = 120;
    public $tries = 3;

    public function handle()
    {
        User::chunk(100, function ($users) {
            foreach ($users as $user) {
                ProcessUserJob::dispatch($user);
            }
        });
    }
}

// কনকারেন্ট ডেটাবেস অপারেশন
DB::transaction(function () {
    $user = User::lockForUpdate()->find(1);
    $user->balance += 100;
    $user->save();
});

// কনকারেন্ট ক্যাশ অপারেশন
Cache::lock('user-update-' . $userId, 10)->get(function () {
    $user = User::find($userId);
    $user->update($data);
});

// কনকারেন্ট API কল
$promises = [
    'users' => Http::async()->get('/api/users'),
    'posts' => Http::async()->get('/api/posts'),
    'comments' => Http::async()->get('/api/comments'),
];

$responses = Promise\Utils::unwrap($promises);
```

### When? (কখন?)
- বড় ডেটা প্রসেস করতে
- একাধিক API কল করতে
- ব্যাকগ্রাউন্ড জব প্রসেস করতে
- পারফরম্যান্স ক্রিটিক্যাল অপারেশন করতে

---

## 12. Context (কনটেক্সট)

### What? (কী?)
অ্যাপ্লিকেশন কনটেক্সট ম্যানেজমেন্ট সিস্টেম যা রিকোয়েস্ট, জব, এবং অন্যান্য প্রসেসের মধ্যে ডেটা শেয়ার করে।

### Why? (কেন?)
- ডেটা শেয়ারিং
- স্টেট ম্যানেজমেন্ট
- ডিবাগিং
- ট্রেসিং

### How? (কিভাবে?)
```php
// কনটেক্সট সেট এবং অ্যাক্সেস
Context::add('user_id', $user->id);
Context::add('request_id', Str::uuid());

$userId = Context::get('user_id');

// কনটেক্সট সহ লগিং
Log::withContext([
    'user_id' => $user->id,
    'request_id' => $requestId,
    'action' => 'user_created'
])->info('User created successfully');

// কনটেক্সট মিডলওয়্যার
class AddContextMiddleware
{
    public function handle($request, Closure $next)
    {
        Context::add('ip', $request->ip());
        Context::add('user_agent', $request->userAgent());
        Context::add('request_id', Str::uuid());

        return $next($request);
    }
}

// কনটেক্সট সহ কাস্টম এক্সেপশন
class CustomException extends Exception
{
    public function report()
    {
        Log::error($this->getMessage(), [
            'context' => Context::all(),
            'trace' => $this->getTraceAsString()
        ]);
    }
}
```

### When? (কখন?)
- রিকোয়েস্ট ট্রেসিং করতে
- ডিবাগিং ইনফরমেশন সংগ্রহ করতে
- অডিট লগ তৈরি করতে
- পারফরম্যান্স মনিটরিং করতে

---

## 13. Contracts (কন্ট্রাক্টস)

### What? (কী?)
Laravel এর ইন্টারফেস সিস্টেম যা ক্লাসের মধ্যে লুজ কাপলিং এবং টেস্টেবিল কোড তৈরি করতে সাহায্য করে।

### Why? (কেন?)
- লুজ কাপলিং
- টেস্টেবিল কোড
- ডিপেন্ডেন্সি ইনজেকশন
- কোড রিইউজেবিলিটি

### How? (কিভাবে?)
```php
// কন্ট্রাক্ট ইন্টারফেস
interface UserRepositoryInterface
{
    public function all();
    public function find($id);
    public function create(array $data);
    public function update($id, array $data);
    public function delete($id);
}

// কন্ট্রাক্ট ইমপ্লিমেন্টেশন
class EloquentUserRepository implements UserRepositoryInterface
{
    public function all()
    {
        return User::all();
    }

    public function find($id)
    {
        return User::findOrFail($id);
    }

    public function create(array $data)
    {
        return User::create($data);
    }

    public function update($id, array $data)
    {
        $user = User::findOrFail($id);
        $user->update($data);
        return $user;
    }

    public function delete($id)
    {
        return User::findOrFail($id)->delete();
    }
}

// সার্ভিস প্রোভাইডারে বাইন্ডিং
class AppServiceProvider extends ServiceProvider
{
    public function register()
    {
        $this->app->bind(UserRepositoryInterface::class, EloquentUserRepository::class);
    }
}

// কন্ট্রোলারে ব্যবহার
class UserController extends Controller
{
    protected $userRepository;

    public function __construct(UserRepositoryInterface $userRepository)
    {
        $this->userRepository = $userRepository;
    }

    public function index()
    {
        $users = $this->userRepository->all();
        return view('users.index', compact('users'));
    }
}
```

### When? (কখন?)
- টেস্টেবিল কোড লিখতে
- লুজ কাপলিং অর্জন করতে
- ডিপেন্ডেন্সি ইনজেকশন ব্যবহার করতে
- কোড রিইউজেবিলিটি বাড়াতে

---

## 14. Helpers (হেল্পারস)

### What? (কী?)
Laravel এর বিল্ট-ইন হেল্পার ফাংশনগুলি যা সাধারণ টাস্কগুলি সহজ করে দেয়।

### Why? (কেন?)
- কোড সিম্পলিফিকেশন
- রিইউজেবিলিটি
- কনসিস্টেন্সি
- প্রোডাক্টিভিটি

### How? (কিভাবে?)
```php
// স্ট্রিং হেল্পারস
$name = str('John Doe')->title();
$slug = str('Hello World')->slug();
$random = str()->random(10);

// অ্যারে হেল্পারস
$array = ['a', 'b', 'c'];
$first = head($array);
$last = last($array);
$data = data_get($array, '0');

// পাথ হেল্পারস
$path = app_path('Models/User.php');
$config = config_path('app.php');
$storage = storage_path('logs/laravel.log');

// URL হেল্পারস
$url = url('/users');
$secure = secure_url('/api/users');
$asset = asset('css/app.css');

// কাস্টম হেল্পার ফাংশন
// app/helpers.php
if (!function_exists('format_currency')) {
    function format_currency($amount, $currency = 'BDT')
    {
        return number_format($amount, 2) . ' ' . $currency;
    }
}

// কনফিগারেশন ফাইলে লোড
// composer.json
"autoload": {
    "files": [
        "app/helpers.php"
    ]
}
```

### When? (কখন?)
- সাধারণ টাস্ক সিম্পলিফাই করতে
- কোড রিইউজেবিলিটি বাড়াতে
- কনসিস্টেন্ট কোড লিখতে
- প্রোডাক্টিভিটি বাড়াতে

---

## 15. HTTP Client (HTTP ক্লায়েন্ট)

### What? (কী?)
Laravel এর HTTP ক্লায়েন্ট যা এক্সটার্নাল API কল এবং HTTP রিকোয়েস্ট হ্যান্ডল করার জন্য ব্যবহৃত হয়।

### Why? (কেন?)
- এক্সটার্নাল API ইন্টিগ্রেশন
- HTTP রিকোয়েস্ট হ্যান্ডলিং
- রেসপন্স প্রসেসিং
- এরর হ্যান্ডলিং

### How? (কিভাবে?)
```php
// বেসিক HTTP রিকোয়েস্ট
$response = Http::get('https://api.example.com/users');
$users = $response->json();

// POST রিকোয়েস্ট
$response = Http::post('https://api.example.com/users', [
    'name' => 'John Doe',
    'email' => 'john@example.com'
]);

// হেডার সহ রিকোয়েস্ট
$response = Http::withHeaders([
    'Authorization' => 'Bearer ' . $token,
    'Accept' => 'application/json'
])->get('https://api.example.com/users');

// ফাইল আপলোড
$response = Http::attach(
    'avatar',
    file_get_contents('path/to/file.jpg'),
    'avatar.jpg'
)->post('https://api.example.com/users');

// টাইমআউট এবং রিট্রাই
$response = Http::timeout(30)
    ->retry(3, 1000)
    ->get('https://api.example.com/users');

// এরর হ্যান্ডলিং
try {
    $response = Http::get('https://api.example.com/users');
    
    if ($response->successful()) {
        $users = $response->json();
    } else {
        Log::error('API request failed', [
            'status' => $response->status(),
            'body' => $response->body()
        ]);
    }
} catch (\Exception $e) {
    Log::error('HTTP request failed', ['error' => $e->getMessage()]);
}

// কাস্টম HTTP ক্লায়েন্ট
class ApiClient
{
    protected $baseUrl;
    protected $token;

    public function __construct($baseUrl, $token)
    {
        $this->baseUrl = $baseUrl;
        $this->token = $token;
    }

    public function getUsers()
    {
        return Http::withToken($this->token)
            ->get($this->baseUrl . '/users');
    }
}
```

### When? (কখন?)
- এক্সটার্নাল API কল করতে
- থার্ড-পার্টি সার্ভিস ইন্টিগ্রেট করতে
- মাইক্রোসার্ভিস কমিউনিকেশন করতে
- ওয়েবহুক হ্যান্ডল করতে

---

## 16. Mail (মেইল)

### What? (কী?)
Laravel এর মেইল সিস্টেম যা ইমেইল পাঠানোর জন্য ব্যবহৃত হয়। বিভিন্ন মেইল ড্রাইভার সাপোর্ট করে।

### Why? (কেন?)
- ইমেইল নোটিফিকেশন
- মার্কেটিং ইমেইল
- সিস্টেম নোটিফিকেশন
- ইউজার কমিউনিকেশন

### How? (কিভাবে?)
```php
// মেইল ক্লাস
class WelcomeMail extends Mailable
{
    use Queueable, SerializesModels;

    public $user;

    public function __construct($user)
    {
        $this->user = $user;
    }

    public function build()
    {
        return $this->markdown('emails.welcome')
                    ->subject('Welcome to Our Application')
                    ->with([
                        'user' => $this->user,
                        'loginUrl' => url('/login')
                    ]);
    }
}

// মেইল টেমপ্লেট (resources/views/emails/welcome.blade.php)
@component('mail::message')
# Welcome {{ $user->name }}!

Thank you for joining our application.

@component('mail::button', ['url' => $loginUrl])
Login Now
@endcomponent

Thanks,<br>
{{ config('app.name') }}
@endcomponent

// কন্ট্রোলারে মেইল পাঠানো
public function store(Request $request)
{
    $user = User::create($request->validated());
    
    Mail::to($user->email)->send(new WelcomeMail($user));
    
    return redirect()->route('users.index');
}

// কুয়েড মেইল
Mail::to($user->email)->queue(new WelcomeMail($user));

// মেইল কনফিগারেশন
'mail' => [
    'default' => env('MAIL_MAILER', 'smtp'),
    'mailers' => [
        'smtp' => [
            'transport' => 'smtp',
            'host' => env('MAIL_HOST', 'smtp.mailgun.org'),
            'port' => env('MAIL_PORT', 587),
            'encryption' => env('MAIL_ENCRYPTION', 'tls'),
            'username' => env('MAIL_USERNAME'),
            'password' => env('MAIL_PASSWORD'),
            'timeout' => null,
            'local_domain' => env('MAIL_EHLO_DOMAIN'),
        ],
    ],
    'from' => [
        'address' => env('MAIL_FROM_ADDRESS', 'hello@example.com'),
        'name' => env('MAIL_FROM_NAME', 'Example'),
    ],
],
```

### When? (কখন?)
- ইউজার রেজিস্ট্রেশন নোটিফিকেশন পাঠাতে
- পাসওয়ার্ড রিসেট ইমেইল পাঠাতে
- মার্কেটিং ইমেইল পাঠাতে
- সিস্টেম নোটিফিকেশন পাঠাতে

---

## 17. Notifications (নোটিফিকেশনস)

### What? (কী?)
Laravel এর নোটিফিকেশন সিস্টেম যা বিভিন্ন চ্যানেলে (ইমেইল, ডাটাবেস, স্ল্যাক, SMS) নোটিফিকেশন পাঠাতে সাহায্য করে।

### Why? (কেন?)
- মাল্টি-চ্যানেল নোটিফিকেশন
- ইউজার এনগেজমেন্ট
- সিস্টেম অ্যালার্ট
- মার্কেটিং কমিউনিকেশন

### How? (কিভাবে?)
```php
// নোটিফিকেশন ক্লাস
class UserRegistered extends Notification
{
    use Queueable;

    public $user;

    public function __construct($user)
    {
        $this->user = $user;
    }

    public function via($notifiable)
    {
        return ['mail', 'database', 'slack'];
    }

    public function toMail($notifiable)
    {
        return (new MailMessage)
            ->subject('Welcome to Our Application')
            ->greeting('Hello ' . $this->user->name)
            ->line('Thank you for registering with us.')
            ->action('Login Now', url('/login'))
            ->line('Thank you for using our application!');
    }

    public function toDatabase($notifiable)
    {
        return [
            'user_id' => $this->user->id,
            'message' => 'New user registered: ' . $this->user->name,
            'type' => 'user_registered'
        ];
    }

    public function toSlack($notifiable)
    {
        return (new SlackMessage)
            ->content('New user registered: ' . $this->user->name)
            ->attachment(function ($attachment) {
                $attachment
                    ->title('User Details')
                    ->fields([
                        'Name' => $this->user->name,
                        'Email' => $this->user->email,
                        'Registered At' => $this->user->created_at->format('Y-m-d H:i:s')
                    ]);
            });
    }
}

// ইউজার মডেলে নোটিফিকেশন সেটআপ
class User extends Authenticatable
{
    use Notifiable;

    public function routeNotificationForMail()
    {
        return $this->email;
    }

    public function routeNotificationForSlack()
    {
        return env('SLACK_WEBHOOK_URL');
    }
}

// কন্ট্রোলারে নোটিফিকেশন পাঠানো
public function store(Request $request)
{
    $user = User::create($request->validated());
    
    $user->notify(new UserRegistered($user));
    
    return redirect()->route('users.index');
}

// নোটিফিকেশন ডাটাবেস মাইগ্রেশন
Schema::create('notifications', function (Blueprint $table) {
    $table->uuid('id')->primary();
    $table->string('type');
    $table->morphs('notifiable');
    $table->text('data');
    $table->timestamp('read_at')->nullable();
    $table->timestamps();
});
```

### When? (কখন?)
- ইউজার নোটিফিকেশন পাঠাতে
- সিস্টেম অ্যালার্ট পাঠাতে
- মার্কেটিং কমিউনিকেশন করতে
- টিম নোটিফিকেশন পাঠাতে

---

## 18. Package Development (প্যাকেজ ডেভেলপমেন্ট)

### What? (কী?)
Laravel প্যাকেজ ডেভেলপমেন্ট সিস্টেম যা রিইউজেবল কোড তৈরি এবং শেয়ার করার জন্য ব্যবহৃত হয়।

### Why? (কেন?)
- কোড রিইউজেবিলিটি
- কমিউনিটি কন্ট্রিবিউশন
- স্ট্যান্ডার্ডাইজেশন
- ডেভেলপমেন্ট স্পিড

### How? (কিভাবে?)
```php
// প্যাকেজ স্ট্রাকচার
my-package/
├── src/
│   ├── MyPackageServiceProvider.php
│   ├── Commands/
│   ├── Models/
│   └── Views/
├── config/
│   └── my-package.php
├── database/
│   └── migrations/
├── resources/
│   └── views/
├── routes/
│   └── web.php
├── composer.json
└── README.md

// সার্ভিস প্রোভাইডার
class MyPackageServiceProvider extends ServiceProvider
{
    public function register()
    {
        $this->mergeConfigFrom(
            __DIR__.'/../config/my-package.php', 'my-package'
        );

        $this->app->singleton('my-package', function ($app) {
            return new MyPackageService();
        });
    }

    public function boot()
    {
        $this->loadMigrationsFrom(__DIR__.'/../database/migrations');
        $this->loadViewsFrom(__DIR__.'/../resources/views', 'my-package');
        $this->loadRoutesFrom(__DIR__.'/../routes/web.php');

        $this->publishes([
            __DIR__.'/../config/my-package.php' => config_path('my-package.php'),
        ], 'my-package-config');
    }
}

// কনফিগারেশন ফাইল
return [
    'api_key' => env('MY_PACKAGE_API_KEY'),
    'webhook_url' => env('MY_PACKAGE_WEBHOOK_URL'),
    'timeout' => env('MY_PACKAGE_TIMEOUT', 30),
];

// কমান্ড
class MyPackageCommand extends Command
{
    protected $signature = 'my-package:install';
    protected $description = 'Install MyPackage';

    public function handle()
    {
        $this->info('Installing MyPackage...');
        
        // Installation logic
        
        $this->info('MyPackage installed successfully!');
    }
}

// composer.json
{
    "name": "vendor/my-package",
    "description": "A Laravel package",
    "type": "library",
    "license": "MIT",
    "autoload": {
        "psr-4": {
            "Vendor\\MyPackage\\": "src/"
        }
    },
    "extra": {
        "laravel": {
            "providers": [
                "Vendor\\MyPackage\\MyPackageServiceProvider"
            ]
        }
    }
}
```

### When? (কখন?)
- রিইউজেবল কোড তৈরি করতে
- কমিউনিটি কন্ট্রিবিউট করতে
- স্ট্যান্ডার্ড ফিচার তৈরি করতে
- কোড শেয়ার করতে

---

## 19. Processes (প্রসেস)

### What? (কী?)
Laravel এ এক্সটার্নাল প্রসেস এবং কমান্ড রান করার সিস্টেম। সিস্টেম কমান্ড এবং স্ক্রিপ্ট এক্সিকিউট করতে সাহায্য করে।

### Why? (কেন?)
- সিস্টেম কমান্ড এক্সিকিউশন
- ব্যাকগ্রাউন্ড প্রসেসিং
- ফাইল অপারেশন
- সিস্টেম ইন্টিগ্রেশন

### How? (কিভাবে?)
```php
// বেসিক প্রসেস এক্সিকিউশন
$result = Process::run('ls -la');

if ($result->successful()) {
    echo $result->output();
} else {
    echo $result->errorOutput();
}

// প্রসেস পুল
$processes = [
    Process::run('php artisan queue:work'),
    Process::run('php artisan schedule:run'),
    Process::run('npm run dev'),
];

foreach ($processes as $process) {
    if ($process->successful()) {
        echo "Process completed successfully\n";
    }
}

// টাইমআউট সহ প্রসেস
$result = Process::timeout(60)->run('long-running-command');

// ইনপুট সহ প্রসেস
$result = Process::input('yes')->run('interactive-command');

// কাস্টম প্রসেস ক্লাস
class BackupProcess
{
    public function run()
    {
        $result = Process::run([
            'mysqldump',
            '-u' . config('database.connections.mysql.username'),
            '-p' . config('database.connections.mysql.password'),
            config('database.connections.mysql.database'),
            '>',
            storage_path('backups/backup.sql')
        ]);

        if ($result->successful()) {
            Log::info('Database backup completed');
            return true;
        } else {
            Log::error('Database backup failed: ' . $result->errorOutput());
            return false;
        }
    }
}

// প্রসেস মনিটরিং
$process = Process::run('long-running-command');

while ($process->running()) {
    echo "Process is still running...\n";
    sleep(1);
}

if ($process->successful()) {
    echo "Process completed successfully\n";
}
```

### When? (কখন?)
- সিস্টেম কমান্ড এক্সিকিউট করতে
- ব্যাকগ্রাউন্ড প্রসেস রান করতে
- ফাইল অপারেশন করতে
- সিস্টেম ইন্টিগ্রেশন করতে

---

## 20. Strings (স্ট্রিং)

### What? (কী?)
Laravel এর স্ট্রিং হ্যান্ডলিং সিস্টেম যা স্ট্রিং ম্যানিপুলেশন, ফরম্যাটিং এবং ভ্যালিডেশন প্রদান করে।

### Why? (কেন?)
- স্ট্রিং ম্যানিপুলেশন
- ডেটা ফরম্যাটিং
- ভ্যালিডেশন
- কোড সিম্পলিফিকেশন

### How? (কিভাবে?)
```php
// স্ট্রিং হেল্পারস
use Illuminate\Support\Str;

// কেস কনভার্শন
$name = Str::title('john doe'); // John Doe
$slug = Str::slug('Hello World'); // hello-world
$snake = Str::snake('HelloWorld'); // hello_world
$camel = Str::camel('hello_world'); // helloWorld

// স্ট্রিং জেনারেশন
$random = Str::random(10);
$uuid = Str::uuid();
$ulid = Str::ulid();

// স্ট্রিং চেকিং
$isEmail = Str::is('*@*', 'john@example.com'); // true
$startsWith = Str::startsWith('Hello World', 'Hello'); // true
$endsWith = Str::endsWith('Hello World', 'World'); // true

// স্ট্রিং রিপ্লেসমেন্ট
$text = Str::replace('Hello', 'Hi', 'Hello World'); // Hi World
$text = Str::replaceArray('?', ['John', 'Doe'], 'Hello ? ?'); // Hello John Doe

// স্ট্রিং ফরম্যাটিং
$text = Str::limit('This is a very long text', 20); // This is a very long...
$text = Str::words('This is a very long text', 3); // This is a...

// কাস্টম স্ট্রিং ম্যাক্রো
Str::macro('phone', function ($value) {
    return preg_replace('/[^0-9]/', '', $value);
});

$phone = Str::phone('+1 (555) 123-4567'); // 15551234567

// স্ট্রিং ভ্যালিডেশন
$validator = Validator::make($request->all(), [
    'name' => 'required|string|max:255',
    'email' => 'required|email',
    'phone' => 'required|regex:/^(\+88|88)?(01[3-9]\d{8})$/',
]);

// স্ট্রিং ফরম্যাটিং হেল্পার
if (!function_exists('format_phone')) {
    function format_phone($phone)
    {
        $phone = preg_replace('/[^0-9]/', '', $phone);
        
        if (strlen($phone) === 11 && substr($phone, 0, 2) === '88') {
            $phone = substr($phone, 2);
        }
        
        if (strlen($phone) === 11 && substr($phone, 0, 1) === '0') {
            return '+88' . $phone;
        }
        
        return $phone;
    }
}
```

### When? (কখন?)
- স্ট্রিং ম্যানিপুলেশন করতে
- ডেটা ফরম্যাটিং করতে
- ভ্যালিডেশন করতে
- কোড সিম্পলিফাই করতে
