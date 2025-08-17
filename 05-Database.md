# Laravel Documentation Road Map 2025 - Database

## 1. Getting Started (শুরু করা)

### What? (কী?)
Laravel এ ডেটাবেস কনফিগারেশন এবং কানেকশন সেটআপ করার প্রক্রিয়া।

### Why? (কেন?)
- ডেটা স্টোরেজ
- অ্যাপ্লিকেশন ডেটা ম্যানেজমেন্ট
- ডেটা পারসিস্টেন্স
- স্কেলেবিলিটি

### How? (কিভাবে?)
```php
// ডেটাবেস কনফিগারেশন (.env ফাইল)
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_app
DB_USERNAME=root
DB_PASSWORD=

// config/database.php
'default' => env('DB_CONNECTION', 'mysql'),

'connections' => [
    'mysql' => [
        'driver' => 'mysql',
        'url' => env('DATABASE_URL'),
        'host' => env('DB_HOST', '127.0.0.1'),
        'port' => env('DB_PORT', '3306'),
        'database' => env('DB_DATABASE', 'forge'),
        'username' => env('DB_USERNAME', 'forge'),
        'password' => env('DB_PASSWORD', ''),
        'unix_socket' => env('DB_SOCKET', ''),
        'charset' => 'utf8mb4',
        'collation' => 'utf8mb4_unicode_ci',
        'prefix' => '',
        'prefix_indexes' => true,
        'strict' => true,
        'engine' => null,
        'options' => extension_loaded('pdo_mysql') ? array_filter([
            PDO::MYSQL_ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA'),
        ]) : [],
    ],
],

// ডেটাবেস কানেকশন টেস্ট
class DatabaseController extends Controller
{
    public function testConnection()
    {
        try {
            DB::connection()->getPdo();
            return "ডেটাবেস কানেকশন সফল!";
        } catch (\Exception $e) {
            return "ডেটাবেস কানেকশন ব্যর্থ: " . $e->getMessage();
        }
    }

    public function getDatabaseInfo()
    {
        $connection = DB::connection();
        $database = $connection->getDatabaseName();
        $driver = $connection->getDriverName();
        
        return [
            'database' => $database,
            'driver' => $driver,
            'version' => $connection->getServerVersion(),
        ];
    }
}
```

### When? (কখন?)
- নতুন Laravel প্রজেক্ট শুরু করার সময়
- ডেটাবেস কানেকশন সেটআপ করার সময়
- মাল্টিপল ডেটাবেস ব্যবহার করার সময়
- ডেটাবেস কনফিগারেশন পরিবর্তন করার সময়

---

## 2. Query Builder (কুয়েরি বিল্ডার)

### What? (কী?)
Laravel এর ফ্লুয়েন্ট ইন্টারফেস যা ডেটাবেস কুয়েরি তৈরি এবং এক্সিকিউট করার জন্য ব্যবহৃত হয়।

### Why? (কেন?)
- সিকিউর ডেটাবেস কুয়েরি
- ফ্লুয়েন্ট API
- কোড রিডেবিলিটি
- পারফরম্যান্স

### How? (কিভাবে?)
```php
// বেসিক কুয়েরি বিল্ডার
class UserController extends Controller
{
    public function index()
    {
        // সব ইউজার
        $users = DB::table('users')->get();

        // ফিল্টারিং
        $activeUsers = DB::table('users')
            ->where('is_active', true)
            ->where('created_at', '>', now()->subDays(30))
            ->get();

        // সর্টিং
        $sortedUsers = DB::table('users')
            ->orderBy('name', 'asc')
            ->orderBy('created_at', 'desc')
            ->get();

        // পেজিনেশন
        $paginatedUsers = DB::table('users')
            ->paginate(15);

        // অ্যাগ্রিগেশন
        $userCount = DB::table('users')->count();
        $activeUserCount = DB::table('users')
            ->where('is_active', true)
            ->count();

        // জয়েন
        $usersWithPosts = DB::table('users')
            ->join('posts', 'users.id', '=', 'posts.user_id')
            ->select('users.*', 'posts.title as post_title')
            ->get();

        // গ্রুপিং
        $usersByRole = DB::table('users')
            ->select('role', DB::raw('count(*) as total'))
            ->groupBy('role')
            ->get();

        return view('users.index', compact('users', 'activeUsers', 'paginatedUsers'));
    }

    public function search(Request $request)
    {
        $query = $request->get('q');
        
        $users = DB::table('users')
            ->where('name', 'LIKE', "%{$query}%")
            ->orWhere('email', 'LIKE', "%{$query}%")
            ->orWhere('phone', 'LIKE', "%{$query}%")
            ->get();

        return response()->json($users);
    }

    public function filter(Request $request)
    {
        $filters = $request->only(['role', 'status', 'created_at']);

        $query = DB::table('users');

        if (isset($filters['role'])) {
            $query->where('role', $filters['role']);
        }

        if (isset($filters['status'])) {
            $query->where('is_active', $filters['status']);
        }

        if (isset($filters['created_at'])) {
            $query->whereDate('created_at', $filters['created_at']);
        }

        $users = $query->get();

        return response()->json($users);
    }
}

// রাও কুয়েরি
$users = DB::select('SELECT * FROM users WHERE is_active = ?', [true]);

$userCount = DB::scalar('SELECT COUNT(*) FROM users WHERE is_active = ?', [true]);

// ট্রানজেকশন
DB::transaction(function () {
    $user = DB::table('users')->insertGetId([
        'name' => 'John Doe',
        'email' => 'john@example.com',
    ]);

    DB::table('profiles')->insert([
        'user_id' => $user,
        'bio' => 'User bio',
    ]);
});

// চাঙ্কিং (বড় ডেটা প্রসেসিং)
DB::table('users')->orderBy('id')->chunk(100, function ($users) {
    foreach ($users as $user) {
        // প্রসেসিং লজিক
    }
});
```

### When? (কখন?)
- ডেটাবেস কুয়েরি লিখতে
- ডেটা ফিল্টারিং এবং সর্টিং করতে
- কমপ্লেক্স জয়েন কুয়েরি লিখতে
- অ্যাগ্রিগেশন কুয়েরি লিখতে

---

## 3. Relationships (রিলেশনশিপ)

### What? (কী?)
ডেটাবেস টেবিলের মধ্যে সম্পর্ক ডিফাইন করার জন্য Eloquent ORM এর সিস্টেম।

### Why? (কেন?)
- ডেটা অরগানাইজেশন
- কোড সিম্প্লিসিটি
- পারফরম্যান্স অপটিমাইজেশন
- ডেটা ইন্টিগ্রিটি

### How? (কিভাবে?)
```php
// User মডেল
class User extends Model
{
    // One-to-Many
    public function posts()
    {
        return $this->hasMany(Post::class);
    }

    // One-to-One
    public function profile()
    {
        return $this->hasOne(Profile::class);
    }

    // Many-to-Many
    public function roles()
    {
        return $this->belongsToMany(Role::class);
    }

    // Has Many Through
    public function comments()
    {
        return $this->hasManyThrough(Comment::class, Post::class);
    }

    // Polymorphic
    public function images()
    {
        return $this->morphMany(Image::class, 'imageable');
    }
}

// Post মডেল
class Post extends Model
{
    // Belongs To
    public function user()
    {
        return $this->belongsTo(User::class);
    }

    // Has Many
    public function comments()
    {
        return $this->hasMany(Comment::class);
    }

    // Many-to-Many
    public function tags()
    {
        return $this->belongsToMany(Tag::class);
    }

    // Polymorphic
    public function images()
    {
        return $this->morphMany(Image::class, 'imageable');
    }
}

// কন্ট্রোলারে রিলেশনশিপ ব্যবহার
class UserController extends Controller
{
    public function show($id)
    {
        // Eager Loading
        $user = User::with(['posts', 'profile', 'roles'])
            ->findOrFail($id);

        // Lazy Loading
        $posts = $user->posts;
        $profile = $user->profile;

        return view('users.show', compact('user'));
    }

    public function posts($userId)
    {
        $user = User::findOrFail($userId);
        $posts = $user->posts()->with('comments')->paginate(10);

        return view('users.posts', compact('user', 'posts'));
    }

    public function createPost(Request $request, $userId)
    {
        $user = User::findOrFail($userId);
        
        $post = $user->posts()->create([
            'title' => $request->title,
            'content' => $request->content,
        ]);

        return redirect()->route('users.posts', $user);
    }
}

// রিলেশনশিপ কুয়েরি
$usersWithPosts = User::has('posts')->get();

$usersWithManyPosts = User::has('posts', '>', 5)->get();

$usersWithoutPosts = User::doesntHave('posts')->get();

$usersWithRecentPosts = User::whereHas('posts', function ($query) {
    $query->where('created_at', '>', now()->subDays(7));
})->get();

// কাউন্টিং রিলেশনশিপ
$users = User::withCount('posts')->get();

$users = User::withCount([
    'posts',
    'posts as published_posts_count' => function ($query) {
        $query->where('status', 'published');
    }
])->get();
```

### When? (কখন?)
- ডেটাবেস টেবিলের মধ্যে সম্পর্ক তৈরি করতে
- ডেটা লোডিং অপটিমাইজ করতে
- কমপ্লেক্স কুয়েরি লিখতে
- ডেটা অরগানাইজেশন করতে

---

## 4. Pagination (পেজিনেশন)

### What? (কী?)
বড় ডেটা সেটকে ছোট পেজে ভাগ করে প্রদর্শন করার সিস্টেম।

### Why? (কেন?)
- পারফরম্যান্স
- ইউজার এক্সপেরিয়েন্স
- মেমরি অপটিমাইজেশন
- স্কেলেবিলিটি

### How? (কিভাবে?)
```php
// কন্ট্রোলারে পেজিনেশন
class UserController extends Controller
{
    public function index()
    {
        // বেসিক পেজিনেশন
        $users = User::paginate(15);

        // কাস্টম পেজিনেশন
        $users = User::where('is_active', true)
            ->orderBy('name')
            ->paginate(20);

        // সিম্পল পেজিনেশন
        $users = User::simplePaginate(15);

        // কাস্টম পেজিনেশন ভিউ
        $users = User::paginate(15)->withQueryString();

        return view('users.index', compact('users'));
    }

    public function search(Request $request)
    {
        $query = $request->get('q');
        
        $users = User::where('name', 'LIKE', "%{$query}%")
            ->orWhere('email', 'LIKE', "%{$query}%")
            ->paginate(15)
            ->withQueryString();

        return view('users.search', compact('users', 'query'));
    }
}

// Blade টেমপ্লেটে পেজিনেশন
@foreach($users as $user)
    <div class="user-card">
        <h3>{{ $user->name }}</h3>
        <p>{{ $user->email }}</p>
    </div>
@endforeach

{{-- পেজিনেশন লিংক --}}
{{ $users->links() }}

{{-- কাস্টম পেজিনেশন ভিউ --}}
{{ $users->links('pagination::bootstrap-4') }}

{{-- পেজিনেশন ইনফরমেশন --}}
<div class="pagination-info">
    Showing {{ $users->firstItem() }} to {{ $users->lastItem() }} 
    of {{ $users->total() }} results
</div>

// কাস্টম পেজিনেশন
class CustomPagination
{
    public static function paginate($query, $perPage = 15)
    {
        $page = request()->get('page', 1);
        $offset = ($page - 1) * $perPage;
        
        $total = $query->count();
        $items = $query->offset($offset)->limit($perPage)->get();
        
        return new LengthAwarePaginator(
            $items,
            $total,
            $perPage,
            $page,
            ['path' => request()->url(), 'query' => request()->query()]
        );
    }
}

// API পেজিনেশন
class ApiUserController extends Controller
{
    public function index()
    {
        $users = User::paginate(15);
        
        return response()->json([
            'data' => $users->items(),
            'pagination' => [
                'current_page' => $users->currentPage(),
                'last_page' => $users->lastPage(),
                'per_page' => $users->perPage(),
                'total' => $users->total(),
                'from' => $users->firstItem(),
                'to' => $users->lastItem(),
            ]
        ]);
    }
}
```

### When? (কখন?)
- বড় ডেটা সেট প্রদর্শন করতে
- পারফরম্যান্স অপটিমাইজ করতে
- ইউজার এক্সপেরিয়েন্স উন্নত করতে
- API রেসপন্স অপটিমাইজ করতে

---

## 5. Migration (মাইগ্রেশন)

### What? (কী?)
ডেটাবেস স্কিমা পরিবর্তন এবং ভার্সন কন্ট্রোল করার জন্য Laravel এর সিস্টেম।

### Why? (কেন?)
- ডেটাবেস ভার্সন কন্ট্রোল
- টিম কলাবরেশন
- ডেটাবেস স্কিমা ম্যানেজমেন্ট
- ডেপ্লয়মেন্ট অটোমেশন

### How? (কিভাবে?)
```php
// মাইগ্রেশন ফাইল তৈরি
// php artisan make:migration create_users_table

class CreateUsersTable extends Migration
{
    public function up()
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->string('password');
            $table->boolean('is_active')->default(true);
            $table->enum('role', ['user', 'admin'])->default('user');
            $table->timestamp('email_verified_at')->nullable();
            $table->rememberToken();
            $table->timestamps();
            
            // ইনডেক্স
            $table->index(['email', 'is_active']);
            $table->index('created_at');
        });
    }

    public function down()
    {
        Schema::dropIfExists('users');
    }
}

// টেবিল মডিফিকেশন মাইগ্রেশন
class AddPhoneToUsersTable extends Migration
{
    public function up()
    {
        Schema::table('users', function (Blueprint $table) {
            $table->string('phone')->nullable()->after('email');
            $table->text('bio')->nullable()->after('phone');
        });
    }

    public function down()
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropColumn(['phone', 'bio']);
        });
    }
}

// রিলেশনশিপ মাইগ্রেশন
class CreatePostsTable extends Migration
{
    public function up()
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->onDelete('cascade');
            $table->string('title');
            $table->text('content');
            $table->enum('status', ['draft', 'published'])->default('draft');
            $table->timestamps();
            
            $table->index(['user_id', 'status']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('posts');
    }
}

// মাইগ্রেশন কমান্ড
// php artisan migrate
// php artisan migrate:rollback
// php artisan migrate:refresh
// php artisan migrate:fresh
// php artisan migrate:status

// কাস্টম মাইগ্রেশন
class SeedUsersTable extends Migration
{
    public function up()
    {
        DB::table('users')->insert([
            [
                'name' => 'Admin User',
                'email' => 'admin@example.com',
                'password' => Hash::make('password'),
                'role' => 'admin',
                'created_at' => now(),
                'updated_at' => now(),
            ],
            [
                'name' => 'Regular User',
                'email' => 'user@example.com',
                'password' => Hash::make('password'),
                'role' => 'user',
                'created_at' => now(),
                'updated_at' => now(),
            ],
        ]);
    }

    public function down()
    {
        DB::table('users')->whereIn('email', [
            'admin@example.com',
            'user@example.com'
        ])->delete();
    }
}
```

### When? (কখন?)
- নতুন ডেটাবেস টেবিল তৈরি করতে
- টেবিল স্কিমা পরিবর্তন করতে
- ডেটা স্ট্রাকচার আপডেট করতে
- ডেটাবেস ভার্সন কন্ট্রোল করতে

---

## 6. Seeding (সিডিং)

### What? (কী?)
ডেটাবেসে টেস্ট ডেটা বা ইনিশিয়াল ডেটা ইনসার্ট করার সিস্টেম।

### Why? (কেন?)
- টেস্ট ডেটা
- ডেমো ডেটা
- ইনিশিয়াল সেটআপ
- ডেভেলপমেন্ট এনভায়রনমেন্ট

### How? (কিভাবে?)
```php
// সিডার ক্লাস তৈরি
// php artisan make:seeder UserSeeder

class UserSeeder extends Seeder
{
    public function run()
    {
        // সিঙ্গল রেকর্ড
        User::create([
            'name' => 'Admin User',
            'email' => 'admin@example.com',
            'password' => Hash::make('password'),
            'role' => 'admin',
        ]);

        // মাল্টিপল রেকর্ড
        User::insert([
            [
                'name' => 'John Doe',
                'email' => 'john@example.com',
                'password' => Hash::make('password'),
                'role' => 'user',
                'created_at' => now(),
                'updated_at' => now(),
            ],
            [
                'name' => 'Jane Smith',
                'email' => 'jane@example.com',
                'password' => Hash::make('password'),
                'role' => 'user',
                'created_at' => now(),
                'updated_at' => now(),
            ],
        ]);

        // ফ্যাক্টরি ব্যবহার
        User::factory(50)->create();

        // কন্ডিশনাল সিডিং
        if (User::count() === 0) {
            User::factory(10)->create();
        }
    }
}

// ফ্যাক্টরি ক্লাস
// php artisan make:factory UserFactory

class UserFactory extends Factory
{
    protected $model = User::class;

    public function definition()
    {
        return [
            'name' => $this->faker->name(),
            'email' => $this->faker->unique()->safeEmail(),
            'password' => Hash::make('password'),
            'role' => $this->faker->randomElement(['user', 'admin']),
            'is_active' => $this->faker->boolean(80),
            'email_verified_at' => $this->faker->optional()->dateTime(),
        ];
    }

    // স্টেট ডিফিনিশন
    public function admin()
    {
        return $this->state(function (array $attributes) {
            return [
                'role' => 'admin',
                'is_active' => true,
            ];
        });
    }

    public function inactive()
    {
        return $this->state(function (array $attributes) {
            return [
                'is_active' => false,
            ];
        });
    }
}

// ডেটাবেস সিডার
class DatabaseSeeder extends Seeder
{
    public function run()
    {
        // অর্ডার মেইনটেইন
        $this->call([
            UserSeeder::class,
            PostSeeder::class,
            CommentSeeder::class,
        ]);

        // রিলেশনশিপ সিডিং
        User::factory(10)->create()->each(function ($user) {
            $user->posts()->saveMany(
                Post::factory(rand(1, 5))->make()
            );
        });
    }
}

// সিডিং কমান্ড
// php artisan db:seed
// php artisan db:seed --class=UserSeeder
// php artisan migrate:fresh --seed

// কাস্টম সিডার
class CustomSeeder extends Seeder
{
    public function run()
    {
        // CSV ফাইল থেকে ডেটা লোড
        $csvFile = database_path('seeds/data/users.csv');
        $users = array_map('str_getcsv', file($csvFile));
        
        foreach ($users as $user) {
            User::create([
                'name' => $user[0],
                'email' => $user[1],
                'password' => Hash::make($user[2]),
            ]);
        }
    }
}
```

### When? (কখন?)
- টেস্ট ডেটা তৈরি করতে
- ডেমো অ্যাপ্লিকেশন সেটআপ করতে
- ইনিশিয়াল ডেটা লোড করতে
- ডেভেলপমেন্ট এনভায়রনমেন্ট প্রস্তুত করতে

---

## 7. Eloquent ORM (ইলোকুয়েন্ট ORM)

### What? (কী?)
Laravel এর Object-Relational Mapping সিস্টেম যা ডেটাবেস টেবিলকে PHP ক্লাস হিসেবে হ্যান্ডল করে।

### Why? (কেন?)
- অবজেক্ট-ওরিয়েন্টেড ডেটাবেস অ্যাক্সেস
- কোড সিম্প্লিসিটি
- পারফরম্যান্স
- সিকিউরিটি

### How? (কিভাবে?)
```php
// বেসিক মডেল
class User extends Model
{
    protected $fillable = [
        'name',
        'email',
        'password',
        'role',
        'is_active',
    ];

    protected $hidden = [
        'password',
        'remember_token',
    ];

    protected $casts = [
        'email_verified_at' => 'datetime',
        'is_active' => 'boolean',
    ];

    // অ্যাক্সেসর
    public function getFullNameAttribute()
    {
        return "{$this->first_name} {$this->last_name}";
    }

    // মিউটেটর
    public function setNameAttribute($value)
    {
        $this->attributes['name'] = ucwords($value);
    }

    // স্কোপ
    public function scopeActive($query)
    {
        return $query->where('is_active', true);
    }

    public function scopeByRole($query, $role)
    {
        return $query->where('role', $role);
    }

    // রিলেশনশিপ
    public function posts()
    {
        return $this->hasMany(Post::class);
    }

    public function profile()
    {
        return $this->hasOne(Profile::class);
    }
}

// কন্ট্রোলারে Eloquent ব্যবহার
class UserController extends Controller
{
    public function index()
    {
        // সব ইউজার
        $users = User::all();

        // ফিল্টারিং
        $activeUsers = User::active()->get();
        $admins = User::byRole('admin')->get();

        // সর্টিং
        $sortedUsers = User::orderBy('name')->get();

        // পেজিনেশন
        $paginatedUsers = User::paginate(15);

        // সিলেক্টিভ লোডিং
        $users = User::select('id', 'name', 'email')->get();

        return view('users.index', compact('users', 'activeUsers', 'paginatedUsers'));
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8',
        ]);

        $user = User::create($validated);

        return redirect()->route('users.show', $user);
    }

    public function update(Request $request, User $user)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users,email,' . $user->id,
        ]);

        $user->update($validated);

        return redirect()->route('users.show', $user);
    }

    public function destroy(User $user)
    {
        $user->delete();

        return redirect()->route('users.index');
    }
}

// মডেল ইভেন্ট
class User extends Model
{
    protected static function booted()
    {
        static::creating(function ($user) {
            $user->email_verified_at = now();
        });

        static::created(function ($user) {
            // ইমেইল সেন্ড
            Mail::to($user->email)->send(new WelcomeMail($user));
        });

        static::updating(function ($user) {
            // লগিং
            Log::info("User {$user->name} updated");
        });
    }
}
```

### When? (কখন?)
- ডেটাবেস টেবিল হ্যান্ডল করতে
- ডেটা ম্যানিপুলেশন করতে
- রিলেশনশিপ ম্যানেজ করতে
- মডেল লজিক ইমপ্লিমেন্ট করতে

---

## 8. Collections (কলেকশন)

### What? (কী?)
Eloquent মডেলের রেজাল্ট সেট হ্যান্ডল করার জন্য Laravel এর কলেকশন ক্লাস।

### Why? (কেন?)
- ডেটা ম্যানিপুলেশন
- ফ্লুয়েন্ট API
- পারফরম্যান্স
- কোড সিম্প্লিসিটি

### How? (কিভাবে?)
```php
// কলেকশন ব্যবহার
class UserController extends Controller
{
    public function index()
    {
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

        // সর্টিং
        $sortedUsers = $users->sortBy('name');

        // প্লাকিং
        $userIds = $users->pluck('id');
        $userNames = $users->pluck('name', 'id');

        // কাউন্টিং
        $activeCount = $users->where('is_active', true)->count();

        // ফার্স্ট/লাস্ট
        $firstUser = $users->first();
        $lastUser = $users->last();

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

        return view('users.index', compact('users', 'activeUsers', 'result'));
    }

    public function search(Request $request)
    {
        $query = $request->get('q');
        
        $users = User::all()->filter(function ($user) use ($query) {
            return str_contains(strtolower($user->name), strtolower($query)) ||
                   str_contains(strtolower($user->email), strtolower($query));
        });

        return response()->json($users->values());
    }
}

// কাস্টম কলেকশন
class UserCollection extends Collection
{
    public function active()
    {
        return $this->filter(fn($user) => $user->is_active);
    }

    public function admins()
    {
        return $this->filter(fn($user) => $user->role === 'admin');
    }

    public function withPosts()
    {
        return $this->filter(fn($user) => $user->posts->count() > 0);
    }
}

// মডেলে কাস্টম কলেকশন
class User extends Model
{
    public function newCollection(array $models = [])
    {
        return new UserCollection($models);
    }
}
```

### When? (কখন?)
- ডেটা ফিল্টারিং করতে
- ডেটা ট্রান্সফরমেশন করতে
- ডেটা অ্যানালাইসিস করতে
- API রেসপন্স তৈরি করতে

---

## 9. Mutators/Casts (মিউটেটর/কাস্ট)

### What? (কী?)
মডেল অ্যাট্রিবিউটের ডেটা টাইপ এবং ফরম্যাট কন্ট্রোল করার সিস্টেম।

### Why? (কেন?)
- ডেটা টাইপ কন্ট্রোল
- অটোমেটিক কনভার্শন
- কোড সিম্প্লিসিটি
- ডেটা ইন্টিগ্রিটি

### How? (কিভাবে?)
```php
// কাস্ট ব্যবহার
class User extends Model
{
    protected $casts = [
        'email_verified_at' => 'datetime',
        'is_active' => 'boolean',
        'settings' => 'array',
        'metadata' => 'object',
        'birth_date' => 'date',
        'last_login' => 'datetime',
        'score' => 'decimal:2',
        'permissions' => 'collection',
    ];
}

// অ্যাক্সেসর এবং মিউটেটর
class User extends Model
{
    // অ্যাক্সেসর
    public function getFullNameAttribute()
    {
        return "{$this->first_name} {$this->last_name}";
    }

    public function getAgeAttribute()
    {
        return $this->birth_date ? $this->birth_date->age : null;
    }

    public function getIsAdminAttribute()
    {
        return $this->role === 'admin';
    }

    // মিউটেটর
    public function setNameAttribute($value)
    {
        $this->attributes['name'] = ucwords(strtolower($value));
    }

    public function setEmailAttribute($value)
    {
        $this->attributes['email'] = strtolower($value);
    }

    public function setPasswordAttribute($value)
    {
        $this->attributes['password'] = Hash::make($value);
    }

    // কাস্টম অ্যাক্সেসর/মিউটেটর
    protected function firstName(): Attribute
    {
        return Attribute::make(
            get: fn ($value) => ucfirst($value),
            set: fn ($value) => strtolower($value),
        );
    }

    protected function email(): Attribute
    {
        return Attribute::make(
            get: fn ($value) => $value,
            set: fn ($value) => strtolower($value),
        );
    }
}

// কন্ট্রোলারে ব্যবহার
class UserController extends Controller
{
    public function store(Request $request)
    {
        $user = User::create([
            'first_name' => 'john',
            'last_name' => 'doe',
            'email' => 'JOHN@EXAMPLE.COM',
            'password' => 'plaintext',
            'settings' => [
                'theme' => 'dark',
                'notifications' => true,
            ],
            'birth_date' => '1990-01-01',
        ]);

        // অ্যাক্সেসর ব্যবহার
        echo $user->full_name; // "John Doe"
        echo $user->age; // 33
        echo $user->is_admin; // false

        return redirect()->route('users.show', $user);
    }
}
```

### When? (কখন?)
- ডেটা টাইপ কনভার্শন করতে
- ডেটা ফরম্যাটিং করতে
- অটোমেটিক ভ্যালিডেশন করতে
- ডেটা ইন্টিগ্রিটি নিশ্চিত করতে

---

## 10. API Resources (API রিসোর্স)

### What? (কী?)
Eloquent মডেলকে API রেসপন্সে ট্রান্সফর্ম করার সিস্টেম।

### Why? (কেন?)
- API রেসপন্স স্ট্যান্ডার্ডাইজেশন
- ডেটা ট্রান্সফরমেশন
- সিকিউরিটি
- পারফরম্যান্স

### How? (কিভাবে?)
```php
// API রিসোর্স তৈরি
// php artisan make:resource UserResource

class UserResource extends JsonResource
{
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'role' => $this->role,
            'is_active' => $this->is_active,
            'created_at' => $this->created_at->toISOString(),
            'updated_at' => $this->updated_at->toISOString(),
            'posts_count' => $this->whenLoaded('posts', function () {
                return $this->posts->count();
            }),
            'profile' => new ProfileResource($this->whenLoaded('profile')),
            'posts' => PostResource::collection($this->whenLoaded('posts')),
        ];
    }
}

// কন্ট্রোলারে API রিসোর্স ব্যবহার
class ApiUserController extends Controller
{
    public function index()
    {
        $users = User::with(['profile', 'posts'])->paginate(15);
        
        return UserResource::collection($users);
    }

    public function show(User $user)
    {
        $user->load(['profile', 'posts']);
        
        return new UserResource($user);
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8',
        ]);

        $user = User::create($validated);
        
        return new UserResource($user);
    }
}

// কন্ডিশনাল রিসোর্স
class UserResource extends JsonResource
{
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->when($request->user()->isAdmin(), $this->email),
            'role' => $this->when($request->user()->isAdmin(), $this->role),
            'created_at' => $this->created_at->toISOString(),
        ];
    }
}
```

### When? (কখন?)
- API এন্ডপয়েন্ট তৈরি করতে
- ডেটা ট্রান্সফরমেশন করতে
- API রেসপন্স স্ট্যান্ডার্ডাইজ করতে
- সিকিউর API ডেভেলপমেন্ট করতে

---

## 11. Redis (রেডিস)

### What? (কী?)
Redis একটি ইন-মেমরি ডেটা স্ট্রাকচার স্টোর যা Laravel এ ক্যাশিং, সেশন স্টোরেজ, এবং কুয়ু সিস্টেম হিসেবে ব্যবহৃত হয়।

### Why? (কেন?)
- উচ্চ পারফরম্যান্স
- ক্যাশিং
- সেশন স্টোরেজ
- কুয়ু সিস্টেম
- রিয়েল-টাইম ডেটা

### How? (কিভাবে?)
```php
// Redis কনফিগারেশন
'redis' => [
    'client' => env('REDIS_CLIENT', 'phpredis'),
    'default' => [
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'password' => env('REDIS_PASSWORD', null),
        'port' => env('REDIS_PORT', 6379),
        'database' => env('REDIS_DB', 0),
    ],
    'cache' => [
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'password' => env('REDIS_PASSWORD', null),
        'port' => env('REDIS_PORT', 6379),
        'database' => env('REDIS_CACHE_DB', 1),
    ],
],

// Redis ক্যাশিং
Cache::store('redis')->put('user:1', $user, 3600);
$user = Cache::store('redis')->get('user:1');

// Redis সেশন
'session' => [
    'driver' => 'redis',
    'connection' => 'default',
],

// Redis কুয়ু
'queue' => [
    'default' => 'redis',
    'connections' => [
        'redis' => [
            'driver' => 'redis',
            'connection' => 'default',
            'queue' => env('REDIS_QUEUE', 'default'),
            'retry_after' => 90,
            'block_for' => null,
        ],
    ],
],

// Redis কমান্ড
Redis::set('key', 'value');
Redis::get('key');
Redis::del('key');
Redis::exists('key');

// Redis লিস্ট
Redis::lpush('list', 'item1');
Redis::rpush('list', 'item2');
Redis::lrange('list', 0, -1);

// Redis সেট
Redis::sadd('set', 'member1');
Redis::smembers('set');
Redis::sismember('set', 'member1');

// Redis হ্যাশ
Redis::hset('hash', 'field', 'value');
Redis::hget('hash', 'field');
Redis::hgetall('hash');
```

### When? (কখন?)
- উচ্চ পারফরম্যান্স ক্যাশিং করতে
- সেশন স্টোরেজ হিসেবে ব্যবহার করতে
- কুয়ু সিস্টেম হিসেবে ব্যবহার করতে
- রিয়েল-টাইম ডেটা স্টোর করতে

---

## 12. MongoDB (মঙ্গোডিবি)

### What? (কী?)
MongoDB একটি NoSQL ডেটাবেস যা Laravel এ ডকুমেন্ট-বেসড ডেটা স্টোর করার জন্য ব্যবহৃত হয়।

### Why? (কেন?)
- স্কিমালেস ডেটা স্ট্রাকচার
- স্কেলেবিলিটি
- ফ্লেক্সিবল ডেটা মডেল
- জেসন ডেটা সাপোর্ট

### How? (কিভাবে?)
```php
// MongoDB কনফিগারেশন
'mongodb' => [
    'driver' => 'mongodb',
    'host' => env('DB_HOST', '127.0.0.1'),
    'port' => env('DB_PORT', 27017),
    'database' => env('DB_DATABASE', 'homestead'),
    'username' => env('DB_USERNAME', ''),
    'password' => env('DB_PASSWORD', ''),
    'options' => [
        'database' => env('DB_AUTHENTICATION_DATABASE', 'admin'),
    ],
],

// MongoDB মডেল
use Jenssegers\Mongodb\Eloquent\Model;

class User extends Model
{
    protected $connection = 'mongodb';
    protected $collection = 'users';

    protected $fillable = [
        'name',
        'email',
        'profile',
        'settings',
    ];

    protected $casts = [
        'profile' => 'array',
        'settings' => 'array',
    ];
}

// MongoDB কুয়েরি
$users = User::where('profile.age', '>', 18)->get();
$users = User::where('settings.notifications.email', true)->get();

// MongoDB অ্যাগ্রিগেশন
$result = User::raw(function ($collection) {
    return $collection->aggregate([
        [
            '$match' => [
                'profile.age' => ['$gte' => 18]
            ]
        ],
        [
            '$group' => [
                '_id' => '$profile.city',
                'count' => ['$sum' => 1]
            ]
        ]
    ]);
});

// MongoDB ইনডেক্স
Schema::connection('mongodb')->table('users', function ($collection) {
    $collection->index(['email' => 1]);
    $collection->index(['profile.age' => 1]);
    $collection->index(['created_at' => 1]);
});
```

### When? (কখন?)
- স্কিমালেস ডেটা স্টোর করতে
- জেসন ডেটা হ্যান্ডল করতে
- স্কেলেবল অ্যাপ্লিকেশন তৈরি করতে
- ফ্লেক্সিবল ডেটা মডেল ব্যবহার করতে

---

## 13. Serialization (সিরিয়ালাইজেশন)

### What? (কী?)
Eloquent মডেল এবং ডেটা অবজেক্টকে JSON, XML, বা অন্যান্য ফরম্যাটে কনভার্ট করার সিস্টেম।

### Why? (কেন?)
- API রেসপন্স
- ডেটা এক্সচেঞ্জ
- ক্যাশিং
- লগিং

### How? (কিভাবে?)
```php
// JSON সিরিয়ালাইজেশন
$user = User::find(1);
$json = $user->toJson();
$array = $user->toArray();

// কাস্টম সিরিয়ালাইজেশন
class User extends Model
{
    protected $hidden = ['password', 'remember_token'];
    
    protected $visible = ['id', 'name', 'email'];
    
    protected $appends = ['full_name'];
    
    public function getFullNameAttribute()
    {
        return $this->first_name . ' ' . $this->last_name;
    }
    
    public function toArray()
    {
        $array = parent::toArray();
        $array['profile_url'] = route('users.show', $this);
        return $array;
    }
}

// API রিসোর্স সিরিয়ালাইজেশন
class UserResource extends JsonResource
{
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'created_at' => $this->created_at->toISOString(),
            'updated_at' => $this->updated_at->toISOString(),
        ];
    }
}

// কাস্টম সিরিয়ালাইজার
class UserSerializer
{
    public function serialize($user)
    {
        return [
            'id' => $user->id,
            'name' => $user->name,
            'email' => $user->email,
            'profile' => [
                'avatar' => $user->avatar_url,
                'bio' => $user->bio,
            ],
        ];
    }
    
    public function deserialize($data)
    {
        return User::create([
            'name' => $data['name'],
            'email' => $data['email'],
            'bio' => $data['profile']['bio'] ?? null,
        ]);
    }
}
```

### When? (কখন?)
- API রেসপন্স তৈরি করতে
- ডেটা এক্সচেঞ্জ করতে
- ক্যাশিং করতে
- লগিং করতে

---

## 14. Factories (ফ্যাক্টরি)

### What? (কী?)
Laravel এর ফ্যাক্টরি সিস্টেম যা টেস্ট ডেটা এবং সিড ডেটা জেনারেট করার জন্য ব্যবহৃত হয়।

### Why? (কেন?)
- টেস্ট ডেটা জেনারেশন
- সিড ডেটা তৈরি
- ডেভেলপমেন্ট ডেটা
- টেস্টিং

### How? (কিভাবে?)
```php
// ফ্যাক্টরি তৈরি
// php artisan make:factory UserFactory

class UserFactory extends Factory
{
    public function definition()
    {
        return [
            'name' => $this->faker->name(),
            'email' => $this->faker->unique()->safeEmail(),
            'email_verified_at' => now(),
            'password' => Hash::make('password'),
            'remember_token' => Str::random(10),
            'profile' => [
                'bio' => $this->faker->paragraph(),
                'location' => $this->faker->city(),
                'website' => $this->faker->url(),
            ],
        ];
    }

    public function admin()
    {
        return $this->state(function (array $attributes) {
            return [
                'role' => 'admin',
                'is_admin' => true,
            ];
        });
    }

    public function verified()
    {
        return $this->state(function (array $attributes) {
            return [
                'email_verified_at' => now(),
            ];
        });
    }
}

// ফ্যাক্টরি ব্যবহার
$user = User::factory()->create();
$admin = User::factory()->admin()->create();
$verifiedUser = User::factory()->verified()->create();

// মাল্টিপল রেকর্ড
$users = User::factory()->count(10)->create();
$admins = User::factory()->admin()->count(5)->create();

// রিলেশনশিপ সহ ফ্যাক্টরি
class PostFactory extends Factory
{
    public function definition()
    {
        return [
            'title' => $this->faker->sentence(),
            'content' => $this->faker->paragraphs(3, true),
            'user_id' => User::factory(),
            'published_at' => $this->faker->dateTimeBetween('-1 year', 'now'),
        ];
    }

    public function published()
    {
        return $this->state(function (array $attributes) {
            return [
                'published_at' => now(),
                'status' => 'published',
            ];
        });
    }
}

// সিডারে ফ্যাক্টরি ব্যবহার
class DatabaseSeeder extends Seeder
{
    public function run()
    {
        User::factory()
            ->count(50)
            ->has(Post::factory()->count(3))
            ->create();

        User::factory()
            ->admin()
            ->count(5)
            ->create();
    }
}
```

### When? (কখন?)
- টেস্ট ডেটা জেনারেট করতে
- সিড ডেটা তৈরি করতে
- ডেভেলপমেন্ট ডেটা তৈরি করতে
- টেস্টিং করতে
