# Laravel Documentation Road Map 2025 - Packages

## 1. Package Development (প্যাকেজ ডেভেলপমেন্ট)

### What? (কী?)
Laravel প্যাকেজ তৈরি এবং ডিস্ট্রিবিউট করার প্রক্রিয়া।

### Why? (কেন?)
- কোড রিইউজ
- কমিউনিটি অবদান
- প্রজেক্ট মডুলারাইজেশন
- ডেভেলপমেন্ট স্পিড

### How? (কিভাবে?)
```php
// প্যাকেজ স্ট্রাকচার
my-package/
├── src/
│   ├── MyPackageServiceProvider.php
│   ├── MyPackage.php
│   └── Facades/
│       └── MyPackage.php
├── config/
│   └── my-package.php
├── database/
│   └── migrations/
├── resources/
│   ├── views/
│   └── lang/
├── routes/
│   └── web.php
├── tests/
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
            return new MyPackage();
        });
    }

    public function boot()
    {
        $this->loadMigrationsFrom(__DIR__.'/../database/migrations');
        $this->loadViewsFrom(__DIR__.'/../resources/views', 'my-package');
        $this->loadRoutesFrom(__DIR__.'/../routes/web.php');

        $this->publishes([
            __DIR__.'/../config/my-package.php' => config_path('my-package.php'),
        ], 'config');

        $this->publishes([
            __DIR__.'/../resources/views' => resource_path('views/vendor/my-package'),
        ], 'views');
    }
}

// মেইন প্যাকেজ ক্লাস
class MyPackage
{
    public function hello($name = 'World')
    {
        return "Hello, {$name}!";
    }

    public function process($data)
    {
        // প্যাকেজ লজিক
        return $data;
    }
}

// ফ্যাসেড
class MyPackage extends Facade
{
    protected static function getFacadeAccessor()
    {
        return 'my-package';
    }
}

// কনফিগারেশন
return [
    'default_option' => 'value',
    'api_key' => env('MY_PACKAGE_API_KEY'),
    'debug' => env('MY_PACKAGE_DEBUG', false),
];

// composer.json
{
    "name": "vendor/my-package",
    "description": "A Laravel package for...",
    "type": "library",
    "license": "MIT",
    "authors": [
        {
            "name": "Your Name",
            "email": "your@email.com"
        }
    ],
    "require": {
        "php": "^8.1",
        "laravel/framework": "^10.0"
    },
    "autoload": {
        "psr-4": {
            "Vendor\\MyPackage\\": "src/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "Vendor\\MyPackage\\Tests\\": "tests/"
        }
    },
    "extra": {
        "laravel": {
            "providers": [
                "Vendor\\MyPackage\\MyPackageServiceProvider"
            ],
            "aliases": {
                "MyPackage": "Vendor\\MyPackage\\Facades\\MyPackage"
            }
        }
    }
}
```

### When? (কখন?)
- কোড রিইউজ করতে
- কমিউনিটি অবদান করতে
- প্রজেক্ট মডুলারাইজ করতে
- প্যাকেজ ডিস্ট্রিবিউট করতে

---

## 2. Cashier (Stripe) (ক্যাশিয়ার - স্ট্রাইপ)

### What? (কী?)
Laravel এর সাবস্ক্রিপশন বিলিং সিস্টেম যা Stripe এর সাথে ইন্টিগ্রেট করে।

### Why? (কেন?)
- সাবস্ক্রিপশন ম্যানেজমেন্ট
- পেমেন্ট প্রসেসিং
- বিলিং অটোমেশন
- স্ট্রাইপ ইন্টিগ্রেশন

### How? (কিভাবে?)
```php
// ইনস্টলেশন
composer require laravel/cashier

// User মডেলে Cashier যোগ
use Laravel\Cashier\Billable;

class User extends Authenticatable
{
    use Billable;

    protected $casts = [
        'trial_ends_at' => 'datetime',
    ];
}

// সাবস্ক্রিপশন তৈরি
class SubscriptionController extends Controller
{
    public function create(Request $request)
    {
        $user = auth()->user();

        $subscription = $user->newSubscription('default', 'price_monthly')
            ->create($request->paymentMethod);

        return redirect()->route('subscription.success');
    }

    public function cancel()
    {
        $user = auth()->user();
        $user->subscription('default')->cancel();

        return back()->with('success', 'Subscription cancelled');
    }

    public function resume()
    {
        $user = auth()->user();
        $user->subscription('default')->resume();

        return back()->with('success', 'Subscription resumed');
    }

    public function swap($plan)
    {
        $user = auth()->user();
        $user->subscription('default')->swap($plan);

        return back()->with('success', 'Plan changed successfully');
    }
}

// সাবস্ক্রিপশন চেক
class SubscriptionMiddleware
{
    public function handle($request, Closure $next)
    {
        if (!auth()->user()->subscribed('default')) {
            return redirect()->route('subscription.required');
        }

        return $next($request);
    }
}

// ওয়েবহুক হ্যান্ডলিং
class WebhookController extends Controller
{
    public function handleStripeWebhook(Request $request)
    {
        $payload = $request->getContent();
        $sigHeader = $request->header('Stripe-Signature');
        $endpointSecret = config('cashier.webhook.secret');

        try {
            $event = \Stripe\Webhook::constructEvent(
                $payload, $sigHeader, $endpointSecret
            );
        } catch (\Exception $e) {
            return response('Invalid signature', 400);
        }

        switch ($event->type) {
            case 'customer.subscription.created':
                $this->handleSubscriptionCreated($event->data->object);
                break;
            case 'customer.subscription.updated':
                $this->handleSubscriptionUpdated($event->data->object);
                break;
            case 'customer.subscription.deleted':
                $this->handleSubscriptionDeleted($event->data->object);
                break;
        }

        return response('Webhook handled', 200);
    }

    private function handleSubscriptionCreated($subscription)
    {
        $user = User::where('stripe_id', $subscription->customer)->first();
        
        if ($user) {
            // সাবস্ক্রিপশন লজিক
            $user->update(['subscription_status' => 'active']);
        }
    }
}
```

### When? (কখন?)
- সাবস্ক্রিপশন বিলিং সিস্টেম তৈরি করতে
- Stripe পেমেন্ট ইন্টিগ্রেট করতে
- রিকারিং পেমেন্ট হ্যান্ডল করতে

---

## 3. Sanctum (স্যানকটাম)

### What? (কী?)
Laravel এর API অথেনটিকেশন সিস্টেম যা টোকেন-বেসড অথেনটিকেশন প্রদান করে।

### Why? (কেন?)
- API অথেনটিকেশন
- টোকেন ম্যানেজমেন্ট
- সিকিউর API অ্যাক্সেস
- SPA অথেনটিকেশন

### How? (কিভাবে?)
```php
// ইনস্টলেশন
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate

// User মডেলে Sanctum যোগ
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
}

// API রাউট
Route::middleware('auth:sanctum')->group(function () {
    Route::get('/user', function (Request $request) {
        return $request->user();
    });
    
    Route::get('/users', [UserController::class, 'index']);
    Route::post('/users', [UserController::class, 'store']);
});

// টোকেন তৈরি
class AuthController extends Controller
{
    public function login(Request $request)
    {
        $request->validate([
            'email' => 'required|email',
            'password' => 'required',
        ]);

        $user = User::where('email', $request->email)->first();

        if (!$user || !Hash::check($request->password, $user->password)) {
            return response()->json([
                'message' => 'Invalid credentials'
            ], 401);
        }

        $token = $user->createToken('auth-token')->plainTextToken;

        return response()->json([
            'user' => $user,
            'token' => $token,
        ]);
    }

    public function logout(Request $request)
    {
        $request->user()->currentAccessToken()->delete();

        return response()->json([
            'message' => 'Logged out successfully'
        ]);
    }

    public function logoutAll(Request $request)
    {
        $request->user()->tokens()->delete();

        return response()->json([
            'message' => 'All tokens revoked'
        ]);
    }
}

// টোকেন অ্যাবিলিটি
class User extends Authenticatable
{
    public function createToken(string $name, array $abilities = ['*'])
    {
        return $this->tokens()->create([
            'name' => $name,
            'token' => hash('sha256', $plainTextToken = Str::random(40)),
            'abilities' => $abilities,
        ]);
    }
}

// কাস্টম অ্যাবিলিটি
Route::middleware(['auth:sanctum', 'ability:read-posts'])->group(function () {
    Route::get('/posts', [PostController::class, 'index']);
});

Route::middleware(['auth:sanctum', 'ability:write-posts'])->group(function () {
    Route::post('/posts', [PostController::class, 'store']);
});

// মিডলওয়্যার
class CheckTokenAbilities
{
    public function handle($request, Closure $next, ...$abilities)
    {
        if (!$request->user()->currentAccessToken()->can($abilities)) {
            return response()->json(['message' => 'Unauthorized'], 403);
        }

        return $next($request);
    }
}
```

### When? (কখন?)
- API অথেনটিকেশন তৈরি করতে
- SPA অথেনটিকেশন করতে
- টোকেন-বেসড অ্যাক্সেস কন্ট্রোল করতে

---

## 4. Scout (স্কাউট)

### What? (কী?)
Laravel এর ফুল-টেক্সট সার্চ সিস্টেম যা Elasticsearch, Algolia ইত্যাদি ব্যবহার করে।

### Why? (কেন?)
- ফুল-টেক্সট সার্চ
- সার্চ পারফরম্যান্স
- সার্চ অপটিমাইজেশন
- সার্চ ইন্ডেক্সিং

### How? (কিভাবে?)
```php
// ইনস্টলেশন
composer require laravel/scout
php artisan vendor:publish --provider="Laravel\Scout\ScoutServiceProvider"

// মডেলে Scout যোগ
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;

    public function toSearchableArray()
    {
        return [
            'title' => $this->title,
            'content' => $this->content,
            'author' => $this->user->name,
            'tags' => $this->tags->pluck('name')->toArray(),
        ];
    }

    public function shouldBeSearchable()
    {
        return $this->is_published;
    }
}

// সার্চ কন্ট্রোলার
class SearchController extends Controller
{
    public function search(Request $request)
    {
        $query = $request->get('q');
        
        $posts = Post::search($query)
            ->where('is_published', true)
            ->paginate(15);

        return view('search.results', compact('posts', 'query'));
    }

    public function advancedSearch(Request $request)
    {
        $query = $request->get('q');
        $category = $request->get('category');
        $author = $request->get('author');

        $posts = Post::search($query)
            ->where('category_id', $category)
            ->where('user_id', $author)
            ->paginate(15);

        return response()->json($posts);
    }
}

// সার্চ ইন্ডেক্সিং
class SearchService
{
    public function indexAll()
    {
        Post::makeAllSearchable();
    }

    public function removeFromIndex()
    {
        Post::removeAllFromSearch();
    }

    public function updateIndex($post)
    {
        $post->searchable();
    }
}

// কাস্টম সার্চ ইঞ্জিন
class CustomSearchEngine implements Engine
{
    public function update($models)
    {
        // কাস্টম ইন্ডেক্সিং লজিক
    }

    public function delete($models)
    {
        // কাস্টম ডিলিট লজিক
    }

    public function search(Builder $builder)
    {
        // কাস্টম সার্চ লজিক
    }

    public function map($results, $model)
    {
        // কাস্টম ম্যাপিং লজিক
    }

    public function mapIds($results)
    {
        // কাস্টম ID ম্যাপিং
    }

    public function getTotalCount($results)
    {
        // কাস্টম কাউন্ট লজিক
    }

    public function flush($model)
    {
        // কাস্টম ফ্লাশ লজিক
    }
}
```

### When? (কখন?)
- ফুল-টেক্সট সার্চ তৈরি করতে
- সার্চ পারফরম্যান্স অপটিমাইজ করতে
- সার্চ ইন্ডেক্সিং করতে

---

## 5. Socialite (সোশ্যালাইট)

### What? (কী?)
Laravel এর সোশ্যাল মিডিয়া অথেনটিকেশন সিস্টেম।

### Why? (কেন?)
- সোশ্যাল লগিন
- OAuth ইন্টিগ্রেশন
- ইউজার এক্সপেরিয়েন্স
- র্যাপিড অথেনটিকেশন

### How? (কিভাবে?)
```php
// ইনস্টলেশন
composer require laravel/socialite

// কনফিগারেশন
'github' => [
    'client_id' => env('GITHUB_CLIENT_ID'),
    'client_secret' => env('GITHUB_CLIENT_SECRET'),
    'redirect' => env('GITHUB_CALLBACK_URL'),
],

'google' => [
    'client_id' => env('GOOGLE_CLIENT_ID'),
    'client_secret' => env('GOOGLE_CLIENT_SECRET'),
    'redirect' => env('GOOGLE_CALLBACK_URL'),
],

// অথেনটিকেশন কন্ট্রোলার
class SocialiteController extends Controller
{
    public function redirectToProvider($provider)
    {
        return Socialite::driver($provider)->redirect();
    }

    public function handleProviderCallback($provider)
    {
        try {
            $socialUser = Socialite::driver($provider)->user();
        } catch (\Exception $e) {
            return redirect('/login')->with('error', 'Social login failed');
        }

        $user = User::updateOrCreate([
            'email' => $socialUser->getEmail(),
        ], [
            'name' => $socialUser->getName(),
            'provider' => $provider,
            'provider_id' => $socialUser->getId(),
            'avatar' => $socialUser->getAvatar(),
        ]);

        Auth::login($user);

        return redirect('/dashboard');
    }
}

// রাউট
Route::get('auth/{provider}', [SocialiteController::class, 'redirectToProvider']);
Route::get('auth/{provider}/callback', [SocialiteController::class, 'handleProviderCallback']);

// কাস্টম প্রোভাইডার
class CustomProvider extends AbstractProvider
{
    protected function getAuthUrl($state)
    {
        return $this->buildAuthUrlFromBase('https://api.custom.com/oauth/authorize', $state);
    }

    protected function getTokenUrl()
    {
        return 'https://api.custom.com/oauth/token';
    }

    protected function getUserByToken($token)
    {
        $response = $this->getHttpClient()->get('https://api.custom.com/user', [
            'headers' => [
                'Authorization' => 'Bearer '.$token,
            ],
        ]);

        return json_decode($response->getBody(), true);
    }

    protected function mapUserToObject(array $user)
    {
        return (new User)->setRaw($user)->map([
            'id' => $user['id'],
            'nickname' => $user['username'],
            'name' => $user['name'],
            'email' => $user['email'],
            'avatar' => $user['avatar_url'],
        ]);
    }
}
```

### When? (কখন?)
- সোশ্যাল মিডিয়া লগিন তৈরি করতে
- OAuth ইন্টিগ্রেশন করতে
- ইউজার এক্সপেরিয়েন্স উন্নত করতে

---

## 6. Telescope (টেলিস্কোপ)

### What? (কী?)
Laravel এর ডিবাগিং এবং মনিটরিং টুল।

### Why? (কেন?)
- অ্যাপ্লিকেশন ডিবাগিং
- পারফরম্যান্স মনিটরিং
- এরর ট্র্যাকিং
- রিকোয়েস্ট লগিং

### How? (কিভাবে?)
```php
// ইনস্টলেশন
composer require laravel/telescope --dev
php artisan telescope:install
php artisan migrate

// কনফিগারেশন
'gate' => Gate::class,

'watchers' => [
    Watchers\CacheWatcher::class => env('TELESCOPE_CACHE_WATCHER', true),
    Watchers\CommandWatcher::class => env('TELESCOPE_COMMAND_WATCHER', true),
    Watchers\ExceptionWatcher::class => env('TELESCOPE_EXCEPTION_WATCHER', true),
    Watchers\JobWatcher::class => env('TELESCOPE_JOB_WATCHER', true),
    Watchers\LogWatcher::class => env('TELESCOPE_LOG_WATCHER', true),
    Watchers\MailWatcher::class => env('TELESCOPE_MAIL_WATCHER', true),
    Watchers\NotificationWatcher::class => env('TELESCOPE_NOTIFICATION_WATCHER', true),
    Watchers\QueryWatcher::class => env('TELESCOPE_QUERY_WATCHER', true),
    Watchers\RedisWatcher::class => env('TELESCOPE_REDIS_WATCHER', true),
    Watchers\RequestWatcher::class => env('TELESCOPE_REQUEST_WATCHER', true),
    Watchers\ScheduleWatcher::class => env('TELESCOPE_SCHEDULE_WATCHER', true),
],

// কাস্টম ওয়াচার
class CustomWatcher extends Watcher
{
    public function register($app)
    {
        $app->events->listen('custom.event', [$this, 'recordCustomEvent']);
    }

    public function recordCustomEvent($event)
    {
        Telescope::record([
            'name' => 'Custom Event',
            'data' => $event,
            'timestamp' => now(),
        ]);
    }
}

// টেলিস্কোপ গেট
class TelescopeGate
{
    public function gate()
    {
        Gate::define('viewTelescope', function ($user) {
            return in_array($user->email, [
                'admin@example.com',
            ]);
        });
    }
}

// টেলিস্কোপ ট্যাগিং
Telescope::tag('user:'.$user->id, [
    'user_id' => $user->id,
    'user_email' => $user->email,
]);

// টেলিস্কোপ ফিল্টারিং
Telescope::filter(function (IncomingEntry $entry) {
    if ($entry->type === 'request') {
        return $entry->content['method'] === 'GET';
    }

    return true;
});
```

### When? (কখন?)
- অ্যাপ্লিকেশন ডিবাগ করতে
- পারফরম্যান্স মনিটর করতে
- এরর ট্র্যাক করতে

---

## 7. Horizon (হরাইজন)

### What? (কী?)
Laravel এর Redis কুয়েড মনিটরিং এবং ম্যানেজমেন্ট ড্যাশবোর্ড।

### Why? (কেন?)
- কুয়েড মনিটরিং
- পারফরম্যান্স অপটিমাইজেশন
- জব ম্যানেজমেন্ট
- রিয়েল-টাইম আপডেট

### How? (কিভাবে?)
```php
// ইনস্টলেশন
composer require laravel/horizon
php artisan horizon:install

// কনফিগারেশন
'environments' => [
    'production' => [
        'supervisor-1' => [
            'connection' => 'redis',
            'queue' => ['default'],
            'balance' => 'simple',
            'processes' => 10,
            'tries' => 3,
        ],
    ],

    'local' => [
        'supervisor-1' => [
            'connection' => 'redis',
            'queue' => ['default'],
            'balance' => 'simple',
            'processes' => 3,
            'tries' => 3,
        ],
    ],
],

// হরাইজন গেট
class HorizonGate
{
    public function gate()
    {
        Gate::define('viewHorizon', function ($user) {
            return in_array($user->email, [
                'admin@example.com',
            ]);
        });
    }
}

// কাস্টম মেট্রিক্স
class CustomMetrics
{
    public function register()
    {
        Horizon::metrics([
            'jobs_per_minute' => function () {
                return Redis::get('jobs_per_minute');
            },
            'failed_jobs_per_minute' => function () {
                return Redis::get('failed_jobs_per_minute');
            },
        ]);
    }
}

// হরাইজন কমান্ড
// php artisan horizon
// php artisan horizon:terminate
// php artisan horizon:purge
```

### When? (কখন?)
- Redis কুয়েড মনিটর করতে
- জব পারফরম্যান্স অপটিমাইজ করতে
- কুয়েড ম্যানেজমেন্ট করতে

---

## 8. Passport (পাসপোর্ট)

### What? (কী?)
Laravel এর OAuth2 সার্ভার ইমপ্লিমেন্টেশন।

### Why? (কেন?)
- OAuth2 সার্ভার
- API অথেনটিকেশন
- টোকেন ম্যানেজমেন্ট
- থার্ড-পার্টি অ্যাক্সেস

### How? (কিভাবে?)
```php
// ইনস্টলেশন
composer require laravel/passport
php artisan passport:install

// User মডেলে Passport যোগ
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
}

// ক্লায়েন্ট তৈরি
class OAuthController extends Controller
{
    public function createClient(Request $request)
    {
        $client = Passport::client()->create([
            'user_id' => auth()->id(),
            'name' => $request->name,
            'secret' => Str::random(40),
            'provider' => 'users',
            'redirect' => $request->redirect,
            'personal_access_client' => false,
            'password_client' => false,
            'revoked' => false,
        ]);

        return response()->json($client);
    }

    public function authorize(Request $request)
    {
        $request->validate([
            'client_id' => 'required',
            'redirect_uri' => 'required',
            'response_type' => 'required',
            'scope' => 'required',
        ]);

        return view('oauth.authorize', [
            'client' => Passport::client()->find($request->client_id),
            'scopes' => Passport::scopes(),
        ]);
    }

    public function approve(Request $request)
    {
        $request->validate([
            'client_id' => 'required',
            'redirect_uri' => 'required',
            'scope' => 'required',
        ]);

        $code = Passport::authCode()->create([
            'id' => Str::random(40),
            'user_id' => auth()->id(),
            'client_id' => $request->client_id,
            'scopes' => $request->scope,
            'revoked' => false,
            'expires_at' => now()->addMinutes(10),
        ]);

        return redirect($request->redirect_uri.'?code='.$code->id);
    }
}

// টোকেন রিভোক
class TokenController extends Controller
{
    public function revoke(Request $request)
    {
        $token = $request->user()->tokens()->find($request->token_id);
        
        if ($token) {
            $token->revoke();
        }

        return response()->json(['message' => 'Token revoked']);
    }

    public function revokeAll(Request $request)
    {
        $request->user()->tokens()->update(['revoked' => true]);

        return response()->json(['message' => 'All tokens revoked']);
    }
}
```

### When? (কখন?)
- OAuth2 সার্ভার তৈরি করতে
- API অথেনটিকেশন করতে
- থার্ড-পার্টি অ্যাক্সেস প্রদান করতে

---

## 9. Dusk (ডাস্ক)

### What? (কী?)
Laravel এর ব্রাউজার অটোমেশন টেস্টিং টুল।

### Why? (কেন?)
- ব্রাউজার টেস্টিং
- JavaScript টেস্টিং
- ইউজার ইন্টারফেস টেস্টিং
- E2E টেস্টিং

### How? (কিভাবে?)
```php
// ইনস্টলেশন
composer require --dev laravel/dusk
php artisan dusk:install

// Dusk টেস্ট ক্লাস
class UserRegistrationTest extends DuskTestCase
{
    public function test_user_can_register()
    {
        $this->browse(function (Browser $browser) {
            $browser->visit('/register')
                    ->type('name', 'John Doe')
                    ->type('email', 'john@example.com')
                    ->type('password', 'password123')
                    ->type('password_confirmation', 'password123')
                    ->press('Register')
                    ->assertPathIs('/dashboard')
                    ->assertSee('Welcome, John Doe!');
        });
    }

    public function test_form_validation()
    {
        $this->browse(function (Browser $browser) {
            $browser->visit('/register')
                    ->press('Register')
                    ->assertSee('The name field is required.')
                    ->assertSee('The email field is required.')
                    ->assertSee('The password field is required.');
        });
    }

    public function test_javascript_functionality()
    {
        $this->browse(function (Browser $browser) {
            $browser->visit('/users')
                    ->click('#add-user-btn')
                    ->waitFor('#user-modal')
                    ->type('#user-name', 'Jane Doe')
                    ->type('#user-email', 'jane@example.com')
                    ->click('#save-user-btn')
                    ->waitForText('User created successfully!')
                    ->assertSee('Jane Doe');
        });
    }
}

// কাস্টম Dusk ক্লাস
class CustomDuskTestCase extends DuskTestCase
{
    protected function setUp(): void
    {
        parent::setUp();
        $this->artisan('migrate:fresh');
    }

    protected function driver(): RemoteWebDriver
    {
        $options = (new ChromeOptions)->addArguments([
            '--disable-gpu',
            '--headless',
            '--window-size=1920,1080',
        ]);

        return RemoteWebDriver::create(
            'http://localhost:9515',
            DesiredCapabilities::chrome()->setCapability(
                ChromeOptions::CAPABILITY,
                $options
            )
        );
    }
}
```

### When? (কখন?)
- ব্রাউজার টেস্টিং করতে
- JavaScript ফাংশনালিটি টেস্ট করতে
- E2E টেস্টিং করতে

---

## 10. Valet (ভ্যালেট)

### What? (কী?)
Laravel এর লোকাল ডেভেলপমেন্ট এনভায়রনমেন্ট।

### Why? (কেন?)
- লোকাল ডেভেলপমেন্ট
- ভার্চুয়াল হোস্টিং
- SSL সার্টিফিকেট
- পারফরম্যান্স

### How? (কিভাবে?)
```bash
# ইনস্টলেশন
composer global require laravel/valet
valet install

# সাইট তৈরি
valet link my-project
valet secure my-project

# ডিরেক্টরি লিংক
cd ~/Sites
valet link

# SSL সার্টিফিকেট
valet secure my-project

# কাস্টম ডোমেইন
valet link my-project myapp.test

# পার্কিং
valet park

# শেয়ার
valet share

# লগস
valet logs

# রিস্টার্ট
valet restart
```

### When? (কখন?)
- লোকাল ডেভেলপমেন্ট সেটআপ করতে
- ভার্চুয়াল হোস্টিং করতে
- SSL সার্টিফিকেট ব্যবহার করতে

---

## 11. Cashier (Paddle) (ক্যাশিয়ার - প্যাডল)

### What? (কী?)
Laravel Cashier এর Paddle ইন্টিগ্রেশন যা সাবস্ক্রিপশন বিলিং এবং পেমেন্ট প্রসেসিং হ্যান্ডল করে।

### Why? (কেন?)
- সাবস্ক্রিপশন বিলিং
- পেমেন্ট প্রসেসিং
- ট্যাক্স হ্যান্ডলিং
- কমিশন ম্যানেজমেন্ট

### How? (কিভাবে?)
```php
// Paddle কনফিগারেশন
'paddle' => [
    'vendor' => env('PADDLE_VENDOR_ID'),
    'auth_code' => env('PADDLE_AUTH_CODE'),
    'public_key' => env('PADDLE_PUBLIC_KEY'),
    'sandbox' => env('PADDLE_SANDBOX', true),
],

// ইউজার মডেলে Paddle সেটআপ
use Laravel\Cashier\Billable;

class User extends Authenticatable
{
    use Billable;

    protected $paddleType = 'paddle';
}

// সাবস্ক্রিপশন তৈরি
$user = User::find(1);
$subscription = $user->newSubscription('default', 'pro-plan')
    ->create($paymentMethod);

// সাবস্ক্রিপশন চেক
if ($user->subscribed('default')) {
    // User is subscribed
}

// সাবস্ক্রিপশন ক্যানসেল
$user->subscription('default')->cancel();

// ওয়েবহুক হ্যান্ডলিং
Route::post('paddle/webhook', function (Request $request) {
    $payload = $request->all();
    
    if ($payload['alert_name'] === 'subscription_created') {
        $user = User::where('paddle_id', $payload['user_id'])->first();
        $user->subscriptions()->create([
            'name' => 'default',
            'paddle_id' => $payload['subscription_id'],
            'paddle_status' => $payload['status'],
            'paddle_plan' => $payload['subscription_plan_id'],
        ]);
    }
});
```

### When? (কখন?)
- সাবস্ক্রিপশন বিলিং সিস্টেম তৈরি করতে
- Paddle পেমেন্ট প্রসেসিং ব্যবহার করতে
- ট্যাক্স এবং কমিশন হ্যান্ডল করতে

---

## 12. Envoy (এনভয়)

### What? (কী?)
Laravel Envoy যা সার্ভারে ডেপ্লয়মেন্ট টাস্ক অটোমেট করার জন্য ব্যবহৃত হয়।

### Why? (কেন?)
- অটোমেটেড ডেপ্লয়মেন্ট
- সার্ভার টাস্ক অটোমেশন
- ডেপ্লয়মেন্ট স্ক্রিপ্ট
- সার্ভার ম্যানেজমেন্ট

### How? (কিভাবে?)
```php
// Envoy.blade.php
@servers(['web' => 'user@192.168.1.1', 'workers' => 'user@192.168.1.2'])

@task('deploy', ['on' => 'web'])
    cd /var/www/myapp
    git pull origin main
    composer install --no-dev --optimize-autoloader
    php artisan migrate --force
    php artisan config:cache
    php artisan route:cache
    php artisan view:cache
    sudo supervisorctl restart all
@endtask

@task('restart-queues', ['on' => 'workers'])
    sudo supervisorctl restart laravel-worker:*
@endtask

@task('backup', ['on' => 'web'])
    php artisan backup:run
    mysqldump -u root -p myapp > backup.sql
@endtask

@macro('deploy-production')
    deploy
    restart-queues
@endmacro

// কমান্ড লাইনে ব্যবহার
envoy run deploy
envoy run deploy-production
envoy run backup
```

### When? (কখন?)
- অটোমেটেড ডেপ্লয়মেন্ট করতে
- সার্ভার টাস্ক অটোমেট করতে
- ডেপ্লয়মেন্ট স্ক্রিপ্ট তৈরি করতে

---

## 13. Fortify (ফরটিফাই)

### What? (কী?)
Laravel Fortify যা অথেনটিকেশন এবং অথরাইজেশন সিস্টেম প্রদান করে।

### Why? (কেন?)
- অথেনটিকেশন সিস্টেম
- অথরাইজেশন
- সিকিউরিটি
- ইউজার ম্যানেজমেন্ট

### How? (কিভাবে?)
```php
// Fortify ইনস্টলেশন
composer require laravel/fortify
php artisan vendor:publish --provider="Laravel\Fortify\FortifyServiceProvider"
php artisan migrate

// Fortify কনফিগারেশন
'features' => [
    Features::registration(),
    Features::resetPasswords(),
    Features::emailVerification(),
    Features::updateProfileInformation(),
    Features::updatePasswords(),
    Features::twoFactorAuthentication([
        'confirm' => true,
        'confirmPassword' => true,
    ]),
],

// কাস্টম অথেনটিকেশন লজিক
Fortify::authenticateUsing(function (Request $request) {
    $user = User::where('email', $request->email)->first();

    if ($user && Hash::check($request->password, $user->password)) {
        return $user;
    }
});

// কাস্টম ভ্যালিডেশন
Fortify::validateLoginUsing(function (Request $request) {
    $request->validate([
        'email' => 'required|email',
        'password' => 'required|string',
    ]);
});

// কাস্টম রেজিস্ট্রেশন
Fortify::createUsersUsing(CreateNewUser::class);
```

### When? (কখন?)
- অথেনটিকেশন সিস্টেম তৈরি করতে
- ইউজার ম্যানেজমেন্ট করতে
- সিকিউরিটি ফিচার যোগ করতে

---

## 14. Folio (ফোলিও)

### What? (কী?)
Laravel Folio যা ফাইল-বেসড রাউটিং সিস্টেম প্রদান করে।

### Why? (কেন?)
- ফাইল-বেসড রাউটিং
- সিম্পল পেজ স্ট্রাকচার
- ফাস্ট ডেভেলপমেন্ট
- ক্লিন আর্কিটেকচার

### How? (কিভাবে?)
```php
// Folio ইনস্টলেশন
composer require laravel/folio

// ফাইল স্ট্রাকচার
resources/views/pages/
├── index.blade.php
├── about.blade.php
├── contact.blade.php
├── blog/
│   ├── index.blade.php
│   └── [slug].blade.php
└── users/
    ├── index.blade.php
    └── [id].blade.php

// ডাইনামিক রাউট
// resources/views/pages/blog/[slug].blade.php
@php
$post = Post::where('slug', $slug)->firstOrFail();
@endphp

<h1>{{ $post->title }}</h1>
<p>{{ $post->content }}</p>

// কাস্টম মিডলওয়্যার
// resources/views/pages/admin/index.blade.php
@middleware(['auth', 'admin'])

<h1>Admin Dashboard</h1>

// লেআউট ব্যবহার
@extends('layouts.app')

@section('content')
    <h1>Welcome to our site</h1>
@endsection
```

### When? (কখন?)
- সিম্পল পেজ স্ট্রাকচার তৈরি করতে
- ফাইল-বেসড রাউটিং ব্যবহার করতে
- ফাস্ট ডেভেলপমেন্ট করতে

---

## 15. Homestead (হোমস্টেড)

### What? (কী?)
Laravel Homestead যা ভার্চুয়াল মেশিন-বেসড ডেভেলপমেন্ট এনভায়রনমেন্ট।

### Why? (কেন?)
- স্ট্যান্ডার্ড ডেভেলপমেন্ট এনভায়রনমেন্ট
- ভার্চুয়াল মেশিন
- প্রোডাকশন-লাইক এনভায়রনমেন্ট
- টিম কলাবরেশন

### How? (কিভাবে?)
```bash
# Homestead ইনস্টলেশন
composer require laravel/homestead --dev
php vendor/bin/homestead make

# Vagrantfile কনফিগারেশন
Vagrant.configure("2") do |config|
    config.vm.box = "laravel/homestead"
    config.vm.hostname = "homestead"
    config.vm.network "private_network", ip: "192.168.10.10"
    
    config.vm.synced_folder ".", "/home/vagrant/code"
    
    config.vm.provider "virtualbox" do |vb|
        vb.memory = "2048"
        vb.cpus = 2
    end
end

# Homestead.yaml কনফিগারেশন
ip: "192.168.10.10"
memory: 2048
cpus: 2
provider: virtualbox

authorize: ~/.ssh/id_rsa.pub

keys:
    - ~/.ssh/id_rsa

folders:
    - map: ~/code
      to: /home/vagrant/code

sites:
    - map: myapp.test
      to: /home/vagrant/code/myapp/public

databases:
    - homestead

# কমান্ড
vagrant up
vagrant ssh
vagrant halt
vagrant destroy
```

### When? (কখন?)
- স্ট্যান্ডার্ড ডেভেলপমেন্ট এনভায়রনমেন্ট তৈরি করতে
- ভার্চুয়াল মেশিন ব্যবহার করতে
- টিম কলাবরেশন করতে

---

## 16. Mix (মিক্স)

### What? (কী?)
Laravel Mix যা Webpack এর উপর ভিত্তি করে অ্যাসেট কম্পাইলেশন সিস্টেম।

### Why? (কেন?)
- অ্যাসেট কম্পাইলেশন
- CSS/JS প্রসেসিং
- অ্যাসেট অপটিমাইজেশন
- ডেভেলপমেন্ট টুলস

### How? (কিভাবে?)
```javascript
// webpack.mix.js
const mix = require('laravel-mix');

mix.js('resources/js/app.js', 'public/js')
   .sass('resources/sass/app.scss', 'public/css')
   .version()
   .sourceMaps();

// কাস্টম কনফিগারেশন
mix.js('resources/js/app.js', 'public/js')
   .sass('resources/sass/app.scss', 'public/css')
   .options({
       processCssUrls: false,
       postCss: [
           require('autoprefixer'),
       ],
   })
   .webpackConfig({
       resolve: {
           alias: {
               '@': path.resolve('resources/js'),
           },
       },
   });

// কন্ডিশনাল কম্পাইলেশন
if (mix.inProduction()) {
    mix.version();
} else {
    mix.sourceMaps();
}

// কাস্টম টাস্ক
mix.task('custom-task', function () {
    // Custom compilation logic
});
```

### When? (কখন?)
- অ্যাসেট কম্পাইলেশন করতে
- CSS/JS প্রসেসিং করতে
- অ্যাসেট অপটিমাইজেশন করতে

---

## 17. Octane (অক্টেন)

### What? (কী?)
Laravel Octane যা Swoole এবং RoadRunner ব্যবহার করে উচ্চ পারফরম্যান্স অ্যাপ্লিকেশন তৈরি করে।

### Why? (কেন?)
- উচ্চ পারফরম্যান্স
- কনকারেন্ট রিকোয়েস্ট হ্যান্ডলিং
- মেমরি অপটিমাইজেশন
- স্কেলেবিলিটি

### How? (কিভাবে?)
```php
// Octane ইনস্টলেশন
composer require laravel/octane

// Octane কনফিগারেশন
'octane' => [
    'server' => env('OCTANE_SERVER', 'swoole'),
    'max_execution_time' => 0,
    'max_input_time' => -1,
    'memory_limit' => '512M',
],

// Octane কমান্ড
php artisan octane:start
php artisan octane:start --server=swoole
php artisan octane:start --server=roadrunner

// কাস্টম Octane কনফিগারেশন
// bootstrap/octane.php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;

return [
    'request' => [
        'capture' => function (Request $request) {
            Log::info('Request captured', [
                'url' => $request->url(),
                'method' => $request->method(),
            ]);
        },
    ],
    'response' => [
        'send' => function ($response) {
            Log::info('Response sent');
        },
    ],
];

// Octane মিডলওয়্যার
class OctaneMiddleware
{
    public function handle($request, Closure $next)
    {
        // Octane-specific logic
        return $next($request);
    }
}
```

### When? (কখন?)
- উচ্চ পারফরম্যান্স অ্যাপ্লিকেশন তৈরি করতে
- কনকারেন্ট রিকোয়েস্ট হ্যান্ডল করতে
- স্কেলেবল অ্যাপ্লিকেশন তৈরি করতে

---

## 18. Pennant (পেন্যান্ট)

### What? (কী?)
Laravel Pennant যা ফিচার ফ্ল্যাগ এবং A/B টেস্টিং সিস্টেম প্রদান করে।

### Why? (কেন?)
- ফিচার ফ্ল্যাগ
- A/B টেস্টিং
- গ্র্যাজুয়াল রোলআউট
- ফিচার টগল

### How? (কিভাবে?)
```php
// Pennant ইনস্টলেশন
composer require laravel/pennant
php artisan vendor:publish --provider="Laravel\Pennant\PennantServiceProvider"
php artisan migrate

// ফিচার ডিফাইন
use Laravel\Pennant\Feature;

Feature::definition('new-dashboard', function () {
    return true;
});

Feature::definition('beta-feature', function ($user) {
    return $user->isBetaTester();
});

// ফিচার চেক
if (Feature::active('new-dashboard')) {
    // Show new dashboard
}

if (Feature::for($user)->active('beta-feature')) {
    // Show beta feature
}

// Blade ডাইরেক্টিভ
@feature('new-dashboard')
    <div>New Dashboard Content</div>
@endfeature

@feature('beta-feature', $user)
    <div>Beta Feature Content</div>
@endfeature

// কন্ট্রোলারে ফিচার চেক
public function index()
{
    $users = User::all();
    
    if (Feature::active('new-user-list')) {
        return view('users.new-index', compact('users'));
    }
    
    return view('users.index', compact('users'));
}
```

### When? (কখন?)
- ফিচার ফ্ল্যাগ ব্যবহার করতে
- A/B টেস্টিং করতে
- গ্র্যাজুয়াল রোলআউট করতে

---

## 19. Pint (পিন্ট)

### What? (কী?)
Laravel Pint যা PHP কোড স্টাইলিং এবং ফরম্যাটিং টুল।

### Why? (কেন?)
- কোড স্টাইলিং
- ফরম্যাটিং
- কোড কনসিস্টেন্সি
- কোড কোয়ালিটি

### How? (কিভাবে?)
```bash
# Pint ইনস্টলেশন
composer require laravel/pint --dev

# Pint কনফিগারেশন
# pint.json
{
    "preset": "laravel",
    "rules": {
        "array_syntax": {
            "syntax": "short"
        }
    }
}

# Pint কমান্ড
./vendor/bin/pint
./vendor/bin/pint --test
./vendor/bin/pint --dirty

# কাস্টম কনফিগারেশন
{
    "preset": "laravel",
    "rules": {
        "array_syntax": {
            "syntax": "short"
        },
        "ordered_imports": {
            "sort_algorithm": "alpha"
        },
        "no_unused_imports": true,
        "not_operator_with_successor_space": true,
        "trailing_comma_in_multiline": true,
        "phpdoc_scalar": true,
        "unary_operator_spaces": true,
        "binary_operator_spaces": true,
        "blank_line_before_statement": {
            "statements": ["break", "continue", "declare", "return", "throw", "try"]
        },
        "phpdoc_single_line_var_spacing": true,
        "phpdoc_var_without_name": true,
        "method_argument_space": {
            "on_multiline": "ensure_fully_multiline",
            "keep_multiple_spaces_after_comma": true
        },
        "single_trait_insert_per_statement": true
    }
}
```

### When? (কখন?)
- কোড স্টাইলিং করতে
- কোড ফরম্যাটিং করতে
- কোড কনসিস্টেন্সি বজায় রাখতে

---

## 20. Precognition (প্রিকগনিশন)

### What? (কী?)
Laravel Precognition যা রিয়েল-টাইম ভ্যালিডেশন এবং ফর্ম হ্যান্ডলিং প্রদান করে।

### Why? (কেন?)
- রিয়েল-টাইম ভ্যালিডেশন
- ফর্ম হ্যান্ডলিং
- ইউজার এক্সপেরিয়েন্স
- ইন্টারেক্টিভ ফর্ম

### How? (কিভাবে?)
```php
// Precognition ইনস্টলেশন
composer require laravel/precognition

// Precognition কনফিগারেশন
'precognition' => [
    'enabled' => env('PRECOGNITION_ENABLED', true),
    'cache' => [
        'driver' => env('PRECOGNITION_CACHE_DRIVER', 'file'),
        'ttl' => env('PRECOGNITION_CACHE_TTL', 300),
    ],
],

// Precognition রাউট
Route::post('/users', [UserController::class, 'store'])
    ->middleware('precognition');

// কন্ট্রোলারে Precognition
class UserController extends Controller
{
    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8|confirmed',
        ]);

        $user = User::create($validated);

        return response()->json([
            'message' => 'User created successfully',
            'user' => $user,
        ]);
    }
}

// JavaScript এ Precognition ব্যবহার
import { precognition } from '@laravel/precognition';

const form = document.getElementById('user-form');

precognition(form, {
    url: '/users',
    method: 'POST',
    onValidationError: (errors) => {
        // Handle validation errors
    },
    onSuccess: (response) => {
        // Handle success
    },
});
```

### When? (কখন?)
- রিয়েল-টাইম ভ্যালিডেশন করতে
- ইন্টারেক্টিভ ফর্ম তৈরি করতে
- ইউজার এক্সপেরিয়েন্স উন্নত করতে

---

## 21. Prompts (প্রম্পটস)

### What? (কী?)
Laravel Prompts যা কনসোল ইন্টারেক্টিভ ইনপুট হ্যান্ডলিং প্রদান করে।

### Why? (কেন?)
- ইন্টারেক্টিভ কনসোল
- ইউজার ইনপুট
- কনসোল অ্যাপ্লিকেশন
- কমান্ড লাইন টুলস

### How? (কিভাবে?)
```php
// Prompts ইনস্টলেশন
composer require laravel/prompts

// Prompts ব্যবহার
use Laravel\Prompts\Prompt;

class CreateUserCommand extends Command
{
    public function handle()
    {
        $name = text('What is your name?');
        $email = text('What is your email?', required: true);
        $password = password('Enter your password');
        $role = select('Select your role', ['user', 'admin', 'moderator']);
        $confirmed = confirm('Are you sure?');

        if ($confirmed) {
            User::create([
                'name' => $name,
                'email' => $email,
                'password' => Hash::make($password),
                'role' => $role,
            ]);

            info('User created successfully!');
        }
    }
}

// কাস্টম প্রম্পট
class CustomPrompt extends Prompt
{
    public function prompt()
    {
        return $this->ask('Custom question');
    }
}

// প্রম্পট টাইপস
$text = text('Enter text');
$password = password('Enter password');
$select = select('Choose option', ['option1', 'option2']);
$multiselect = multiselect('Choose options', ['option1', 'option2']);
$confirm = confirm('Are you sure?');
$search = search('Search for user', function ($value) {
    return User::where('name', 'like', "%{$value}%")->pluck('name', 'id');
});
```

### When? (কখন?)
- ইন্টারেক্টিভ কনসোল অ্যাপ্লিকেশন তৈরি করতে
- কমান্ড লাইন টুলস তৈরি করতে
- ইউজার ইনপুট হ্যান্ডল করতে

---

## 22. Pulse (পালস)

### What? (কী?)
Laravel Pulse যা অ্যাপ্লিকেশন পারফরম্যান্স এবং হেলথ মনিটরিং প্রদান করে।

### Why? (কেন?)
- পারফরম্যান্স মনিটরিং
- হেলথ চেক
- মেট্রিক্স
- অ্যালার্টস

### How? (কিভাবে?)
```php
// Pulse ইনস্টলেশন
composer require laravel/pulse
php artisan vendor:publish --provider="Laravel\Pulse\PulseServiceProvider"
php artisan migrate

// Pulse কনফিগারেশন
'pulse' => [
    'enabled' => env('PULSE_ENABLED', true),
    'storage' => [
        'driver' => env('PULSE_STORAGE_DRIVER', 'database'),
        'connection' => env('PULSE_STORAGE_CONNECTION'),
    ],
    'retention' => [
        'hours' => env('PULSE_RETENTION_HOURS', 24),
    ],
],

// Pulse মেট্রিক্স
use Laravel\Pulse\Pulse;

Pulse::record('slow-query', [
    'sql' => $query->sql,
    'time' => $query->time,
]);

Pulse::record('memory-usage', [
    'usage' => memory_get_usage(),
    'peak' => memory_get_peak_usage(),
]);

// কাস্টম Pulse ক্লাস
class CustomPulse
{
    public function record($name, $data = [])
    {
        Pulse::record($name, $data);
    }

    public function measure($name, callable $callback)
    {
        $start = microtime(true);
        $result = $callback();
        $time = microtime(true) - $start;

        Pulse::record($name, ['time' => $time]);

        return $result;
    }
}

// Pulse ড্যাশবোর্ড
Route::get('/pulse', function () {
    return view('pulse.dashboard');
})->middleware(['auth', 'admin']);
```

### When? (কখন?)
- অ্যাপ্লিকেশন পারফরম্যান্স মনিটর করতে
- হেলথ চেক করতে
- মেট্রিক্স সংগ্রহ করতে

---

## 23. Reverb (রিভার্ব)

### What? (কী?)
Laravel Reverb যা WebSocket সার্ভার এবং রিয়েল-টাইম কমিউনিকেশন প্রদান করে।

### Why? (কেন?)
- রিয়েল-টাইম কমিউনিকেশন
- WebSocket সার্ভার
- ব্রডকাস্টিং
- চ্যাট অ্যাপ্লিকেশন

### How? (কিভাবে?)
```php
// Reverb ইনস্টলেশন
composer require laravel/reverb

// Reverb কনফিগারেশন
'reverb' => [
    'host' => env('REVERB_HOST', '0.0.0.0'),
    'port' => env('REVERB_PORT', 8080),
    'app_id' => env('REVERB_APP_ID'),
    'app_key' => env('REVERB_APP_KEY'),
    'app_secret' => env('REVERB_APP_SECRET'),
],

// Reverb সার্ভার স্টার্ট
php artisan reverb:start

// Reverb ইভেন্ট
use Laravel\Reverb\Reverb;

Reverb::broadcast('chat-message', [
    'user' => $user->name,
    'message' => $message,
]);

// Reverb চ্যানেল
Reverb::channel('chat-room', function ($user) {
    return $user->canJoinChatRoom();
});

// JavaScript ক্লায়েন্ট
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

window.Echo = new Echo({
    broadcaster: 'reverb',
    host: 'localhost:8080',
    key: 'your-app-key',
});

Echo.channel('chat-room')
    .listen('ChatMessage', (e) => {
        console.log(e.user, e.message);
    });
```

### When? (কখন?)
- রিয়েল-টাইম অ্যাপ্লিকেশন তৈরি করতে
- WebSocket সার্ভার ব্যবহার করতে
- চ্যাট অ্যাপ্লিকেশন তৈরি করতে

---

## 24. Sail (সেইল)

### What? (কী?)
Laravel Sail যা Docker-বেসড ডেভেলপমেন্ট এনভায়রনমেন্ট।

### Why? (কেন?)
- Docker এনভায়রনমেন্ট
- কনসিস্টেন্ট ডেভেলপমেন্ট
- ইজি সেটআপ
- টিম কলাবরেশন

### How? (কিভাবে?)
```bash
# Sail ইনস্টলেশন
curl -s "https://laravel.build/example-app" | bash
cd example-app
./vendor/bin/sail up

# Sail কমান্ড
./vendor/bin/sail up
./vendor/bin/sail down
./vendor/bin/sail artisan migrate
./vendor/bin/sail composer install
./vendor/bin/sail npm install
./vendor/bin/sail npm run dev

# কাস্টম Sail কনফিগারেশন
# docker-compose.yml
version: '3'
services:
    laravel.test:
        build:
            context: ./vendor/laravel/sail/runtimes/8.2
            dockerfile: Dockerfile
            args:
                WWWGROUP: '${WWWGROUP}'
        image: sail-8.2/app
        extra_hosts:
            - 'host.docker.internal:host-gateway'
        ports:
            - '${APP_PORT:-80}:80'
            - '${VITE_PORT:-5173}:${VITE_PORT:-5173}'
        environment:
            WWWDATAUID: '${WWWDATAUID:-1000}'
            LARAVEL_SAIL: 1
            XDEBUG_MODE: '${SAIL_XDEBUG_MODE:-off}'
            XDEBUG_CONFIG: '${SAIL_XDEBUG_CONFIG:-client_host=host.docker.internal}'
            IGNITION_LOCAL_SITES_PATH: '${PWD}'
        volumes:
            - '.:/var/www/html'
        networks:
            - sail
        depends_on:
            - mysql
            - redis
            - meilisearch
            - mailpit
            - selenium
    mysql:
        image: 'mysql/mysql-server:8.0'
        ports:
            - '${FORWARD_DB_PORT:-3306}:3306'
        environment:
            MYSQL_ROOT_PASSWORD: '${DB_PASSWORD}'
            MYSQL_ROOT_HOST: '%'
            MYSQL_DATABASE: '${DB_DATABASE}'
            MYSQL_USER: '${DB_USERNAME}'
            MYSQL_PASSWORD: '${DB_PASSWORD}'
            MYSQL_ALLOW_EMPTY_PASSWORD: 1
        volumes:
            - 'sail-mysql:/var/lib/mysql'
            - './vendor/laravel/sail/database/mysql/create-testing-database.sql:/docker-entrypoint-initdb.d/10-create-testing-database.sql'
        networks:
            - sail
        healthcheck:
            test: ['CMD', 'mysqladmin', 'ping', '-p${DB_PASSWORD}']
            retries: 3
            timeout: 5s
```

### When? (কখন?)
- Docker-বেসড ডেভেলপমেন্ট করতে
- কনসিস্টেন্ট এনভায়রনমেন্ট তৈরি করতে
- টিম কলাবরেশন করতে
