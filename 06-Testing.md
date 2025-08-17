# Laravel Documentation Road Map 2025 - Testing

## 1. Getting Started (শুরু করা)

### What? (কী?)
Laravel এ টেস্টিং সিস্টেম সেটআপ এবং বেসিক টেস্টিং কনসেপ্ট।

### Why? (কেন?)
- কোড কোয়ালিটি নিশ্চিত করা
- বাগ প্রতিরোধ
- রিফ্যাক্টরিং সুরক্ষা
- কোড কনফিডেন্স

### How? (কিভাবে?)
```php
// টেস্ট কনফিগারেশন (phpunit.xml)
<?xml version="1.0" encoding="UTF-8"?>
<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="vendor/phpunit/phpunit/phpunit.xsd"
         bootstrap="vendor/autoload.php"
         colors="true"
>
    <testsuites>
        <testsuite name="Unit">
            <directory suffix="Test.php">./tests/Unit</directory>
        </testsuite>
        <testsuite name="Feature">
            <directory suffix="Test.php">./tests/Feature</directory>
        </testsuite>
    </testsuites>
    <source>
        <include>
            <directory suffix=".php">./app</directory>
        </include>
    </source>
    <php>
        <env name="APP_ENV" value="testing"/>
        <env name="BCRYPT_ROUNDS" value="4"/>
        <env name="CACHE_DRIVER" value="array"/>
        <env name="DB_CONNECTION" value="sqlite"/>
        <env name="DB_DATABASE" value=":memory:"/>
        <env name="MAIL_MAILER" value="array"/>
        <env name="QUEUE_CONNECTION" value="sync"/>
        <env name="SESSION_DRIVER" value="array"/>
        <env name="TELESCOPE_ENABLED" value="false"/>
    </php>
</phpunit>

// বেসিক টেস্ট ক্লাস
class ExampleTest extends TestCase
{
    use RefreshDatabase;

    public function test_basic_example()
    {
        $response = $this->get('/');
        $response->assertStatus(200);
    }

    public function test_user_can_login()
    {
        $user = User::factory()->create();

        $response = $this->post('/login', [
            'email' => $user->email,
            'password' => 'password',
        ]);

        $response->assertRedirect('/dashboard');
        $this->assertAuthenticated();
    }
}

// টেস্ট কমান্ড
// php artisan test
// php artisan test --filter=UserTest
// php artisan test --coverage
```

### When? (কখন?)
- নতুন ফিচার ডেভেলপ করার সময়
- বাগ ফিক্স করার সময়
- কোড রিফ্যাক্টরিং করার সময়
- CI/CD পাইপলাইন সেটআপ করার সময়

---

## 2. HTTP Tests (HTTP টেস্ট)

### What? (কী?)
HTTP রিকোয়েস্ট এবং রেসপন্স টেস্ট করার জন্য Laravel এর টেস্টিং ফিচার।

### Why? (কেন?)
- API এন্ডপয়েন্ট টেস্ট
- রাউট টেস্ট
- কন্ট্রোলার টেস্ট
- মিডলওয়্যার টেস্ট

### How? (কিভাবে?)
```php
// HTTP টেস্ট ক্লাস
class UserControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_can_view_users_list()
    {
        $users = User::factory(3)->create();

        $response = $this->get('/users');

        $response->assertStatus(200);
        $response->assertViewIs('users.index');
        $response->assertViewHas('users');
        $response->assertSee($users->first()->name);
    }

    public function test_can_create_user()
    {
        $userData = [
            'name' => 'John Doe',
            'email' => 'john@example.com',
            'password' => 'password123',
            'password_confirmation' => 'password123',
        ];

        $response = $this->post('/users', $userData);

        $response->assertRedirect('/users');
        $response->assertSessionHas('success');
        
        $this->assertDatabaseHas('users', [
            'name' => 'John Doe',
            'email' => 'john@example.com',
        ]);
    }

    public function test_can_update_user()
    {
        $user = User::factory()->create();
        
        $updateData = [
            'name' => 'Jane Doe',
            'email' => 'jane@example.com',
        ];

        $response = $this->put("/users/{$user->id}", $updateData);

        $response->assertRedirect("/users/{$user->id}");
        
        $this->assertDatabaseHas('users', [
            'id' => $user->id,
            'name' => 'Jane Doe',
            'email' => 'jane@example.com',
        ]);
    }

    public function test_can_delete_user()
    {
        $user = User::factory()->create();

        $response = $this->delete("/users/{$user->id}");

        $response->assertRedirect('/users');
        
        $this->assertDatabaseMissing('users', [
            'id' => $user->id,
        ]);
    }

    public function test_validation_errors()
    {
        $response = $this->post('/users', [
            'name' => '',
            'email' => 'invalid-email',
        ]);

        $response->assertSessionHasErrors(['name', 'email']);
        $response->assertStatus(302);
    }

    public function test_authentication_required()
    {
        $response = $this->get('/admin/users');

        $response->assertRedirect('/login');
    }

    public function test_authorization_required()
    {
        $user = User::factory()->create(['role' => 'user']);
        $adminUser = User::factory()->create(['role' => 'admin']);

        // সাধারণ ইউজার অ্যাক্সেস চেষ্টা
        $response = $this->actingAs($user)->get('/admin/users');
        $response->assertStatus(403);

        // অ্যাডমিন ইউজার অ্যাক্সেস
        $response = $this->actingAs($adminUser)->get('/admin/users');
        $response->assertStatus(200);
    }
}

// API টেস্ট
class ApiUserControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_can_get_users_api()
    {
        $users = User::factory(3)->create();

        $response = $this->getJson('/api/users');

        $response->assertStatus(200)
                ->assertJsonCount(3)
                ->assertJsonStructure([
                    '*' => ['id', 'name', 'email', 'created_at']
                ]);
    }

    public function test_can_create_user_api()
    {
        $userData = [
            'name' => 'John Doe',
            'email' => 'john@example.com',
            'password' => 'password123',
        ];

        $response = $this->postJson('/api/users', $userData);

        $response->assertStatus(201)
                ->assertJsonStructure(['id', 'name', 'email', 'created_at']);
    }

    public function test_api_validation_errors()
    {
        $response = $this->postJson('/api/users', [
            'name' => '',
            'email' => 'invalid-email',
        ]);

        $response->assertStatus(422)
                ->assertJsonValidationErrors(['name', 'email']);
    }
}
```

### When? (কখন?)
- API এন্ডপয়েন্ট টেস্ট করতে
- কন্ট্রোলার লজিক টেস্ট করতে
- রাউট টেস্ট করতে
- মিডলওয়্যার টেস্ট করতে

---

## 3. Console Tests (কনসোল টেস্ট)

### What? (কী?)
Artisan কমান্ড এবং কনসোল অ্যাপ্লিকেশন টেস্ট করার সিস্টেম।

### Why? (কেন?)
- কাস্টম কমান্ড টেস্ট
- ইনপুট/আউটপুট টেস্ট
- কমান্ড লজিক টেস্ট

### How? (কিভাবে?)
```php
// কনসোল টেস্ট ক্লাস
class CreateUserCommandTest extends TestCase
{
    use RefreshDatabase;

    public function test_can_create_user_via_command()
    {
        $this->artisan('user:create', [
            'name' => 'John Doe',
            'email' => 'john@example.com',
            '--admin' => true,
        ])->assertExitCode(0);

        $this->assertDatabaseHas('users', [
            'name' => 'John Doe',
            'email' => 'john@example.com',
            'role' => 'admin',
        ]);
    }

    public function test_command_validates_input()
    {
        $this->artisan('user:create', [
            'name' => '',
            'email' => 'invalid-email',
        ])->assertExitCode(1);

        $this->assertDatabaseMissing('users', [
            'email' => 'invalid-email',
        ]);
    }

    public function test_command_shows_success_message()
    {
        $this->artisan('user:create', [
            'name' => 'John Doe',
            'email' => 'john@example.com',
        ])->expectsOutput('User John Doe created successfully!')
          ->assertExitCode(0);
    }

    public function test_command_asks_for_missing_input()
    {
        $this->artisan('user:create')
            ->expectsQuestion('What is the user name?', 'John Doe')
            ->expectsQuestion('What is the user email?', 'john@example.com')
            ->expectsConfirmation('Should this user be an admin?', 'no')
            ->assertExitCode(0);
    }
}

// কাস্টম কমান্ড টেস্ট
class CustomCommandTest extends TestCase
{
    public function test_backup_command()
    {
        $this->artisan('backup:run')
            ->expectsOutput('Backup completed successfully!')
            ->assertExitCode(0);
    }

    public function test_maintenance_mode_command()
    {
        $this->artisan('down')
            ->expectsOutput('Application is now in maintenance mode.')
            ->assertExitCode(0);

        $this->artisan('up')
            ->expectsOutput('Application is now live.')
            ->assertExitCode(0);
    }
}
```

### When? (কখন?)
- কাস্টম Artisan কমান্ড টেস্ট করতে
- কনসোল অ্যাপ্লিকেশন টেস্ট করতে
- কমান্ড ইনপুট/আউটপুট টেস্ট করতে

---

## 4. Browser Tests (ব্রাউজার টেস্ট)

### What? (কী?)
Laravel Dusk ব্যবহার করে ব্রাউজার অটোমেশন টেস্ট।

### Why? (কেন?)
- JavaScript টেস্ট
- ইউজার ইন্টারফেস টেস্ট
- রিয়েল ব্রাউজার টেস্ট

### How? (কিভাবে?)
```php
// Dusk টেস্ট ক্লাস
class UserManagementTest extends DuskTestCase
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

    public function test_user_can_login()
    {
        $user = User::factory()->create();

        $this->browse(function (Browser $browser) use ($user) {
            $browser->visit('/login')
                    ->type('email', $user->email)
                    ->type('password', 'password')
                    ->press('Login')
                    ->assertPathIs('/dashboard')
                    ->assertSee($user->name);
        });
    }

    public function test_user_can_create_post()
    {
        $user = User::factory()->create();

        $this->browse(function (Browser $browser) use ($user) {
            $browser->loginAs($user)
                    ->visit('/posts/create')
                    ->type('title', 'My First Post')
                    ->type('content', 'This is the content of my first post.')
                    ->press('Create Post')
                    ->assertPathIs('/posts')
                    ->assertSee('My First Post')
                    ->assertSee('Post created successfully!');
        });
    }

    public function test_form_validation_errors()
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

// Dusk কনফিগারেশন
class DuskTestCase extends BaseTestCase
{
    use CreatesApplication;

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
- JavaScript ফাংশনালিটি টেস্ট করতে
- ইউজার ইন্টারফেস টেস্ট করতে
- রিয়েল ইউজার এক্সপেরিয়েন্স টেস্ট করতে

---

## 5. Database Tests (ডেটাবেস টেস্ট)

### What? (কী?)
ডেটাবেস অপারেশন এবং মডেল টেস্ট করার সিস্টেম।

### Why? (কেন?)
- মডেল টেস্ট
- ডেটাবেস অপারেশন টেস্ট
- রিলেশনশিপ টেস্ট

### How? (কিভাবে?)
```php
// ডেটাবেস টেস্ট ক্লাস
class UserModelTest extends TestCase
{
    use RefreshDatabase;

    public function test_can_create_user()
    {
        $user = User::factory()->create([
            'name' => 'John Doe',
            'email' => 'john@example.com',
        ]);

        $this->assertDatabaseHas('users', [
            'name' => 'John Doe',
            'email' => 'john@example.com',
        ]);

        $this->assertInstanceOf(User::class, $user);
    }

    public function test_user_has_posts_relationship()
    {
        $user = User::factory()->create();
        $posts = Post::factory(3)->create(['user_id' => $user->id]);

        $this->assertCount(3, $user->posts);
        $this->assertInstanceOf(Post::class, $user->posts->first());
    }

    public function test_user_scope_active()
    {
        $activeUser = User::factory()->create(['is_active' => true]);
        $inactiveUser = User::factory()->create(['is_active' => false]);

        $activeUsers = User::active()->get();

        $this->assertTrue($activeUsers->contains($activeUser));
        $this->assertFalse($activeUsers->contains($inactiveUser));
    }

    public function test_user_accessor_full_name()
    {
        $user = User::factory()->create([
            'first_name' => 'John',
            'last_name' => 'Doe',
        ]);

        $this->assertEquals('John Doe', $user->full_name);
    }

    public function test_user_mutator_name()
    {
        $user = User::factory()->create(['name' => 'john doe']);

        $this->assertEquals('John Doe', $user->name);
    }

    public function test_user_validation()
    {
        $this->expectException(QueryException::class);

        User::create([
            'email' => 'invalid-email',
        ]);
    }
}

// ফ্যাক্টরি টেস্ট
class UserFactoryTest extends TestCase
{
    use RefreshDatabase;

    public function test_factory_creates_valid_user()
    {
        $user = User::factory()->create();

        $this->assertNotEmpty($user->name);
        $this->assertNotEmpty($user->email);
        $this->assertNotEmpty($user->password);
    }

    public function test_factory_admin_state()
    {
        $admin = User::factory()->admin()->create();

        $this->assertEquals('admin', $admin->role);
        $this->assertTrue($admin->is_active);
    }

    public function test_factory_inactive_state()
    {
        $inactiveUser = User::factory()->inactive()->create();

        $this->assertFalse($inactiveUser->is_active);
    }
}

// সিডার টেস্ট
class UserSeederTest extends TestCase
{
    use RefreshDatabase;

    public function test_seeder_creates_users()
    {
        $this->artisan('db:seed', ['--class' => 'UserSeeder']);

        $this->assertDatabaseCount('users', 10);
    }

    public function test_seeder_creates_admin_user()
    {
        $this->artisan('db:seed', ['--class' => 'UserSeeder']);

        $this->assertDatabaseHas('users', [
            'email' => 'admin@example.com',
            'role' => 'admin',
        ]);
    }
}
```

### When? (কখন?)
- মডেল লজিক টেস্ট করতে
- ডেটাবেস অপারেশন টেস্ট করতে
- রিলেশনশিপ টেস্ট করতে
- ফ্যাক্টরি এবং সিডার টেস্ট করতে

---

## 6. Mocking (মকিং)

### What? (কী?)
এক্সটার্নাল সার্ভিস এবং ডিপেন্ডেন্সি মক করার সিস্টেম।

### Why? (কেন?)
- এক্সটার্নাল API টেস্ট
- সার্ভিস টেস্ট
- আইসোলেটেড টেস্ট

### How? (কিভাবে?)
```php
// মকিং টেস্ট ক্লাস
class EmailServiceTest extends TestCase
{
    public function test_sends_welcome_email()
    {
        $user = User::factory()->create();

        Mail::fake();

        event(new UserRegistered($user));

        Mail::assertSent(WelcomeMail::class, function ($mail) use ($user) {
            return $mail->hasTo($user->email);
        });
    }

    public function test_does_not_send_email_to_inactive_users()
    {
        $user = User::factory()->create(['is_active' => false]);

        Mail::fake();

        event(new UserRegistered($user));

        Mail::assertNotSent(WelcomeMail::class);
    }
}

// সার্ভিস মকিং
class PaymentServiceTest extends TestCase
{
    public function test_processes_payment_successfully()
    {
        $paymentService = Mockery::mock(PaymentService::class);
        $paymentService->shouldReceive('process')
            ->once()
            ->with(['amount' => 100, 'currency' => 'USD'])
            ->andReturn(['status' => 'success', 'transaction_id' => '12345']);

        app()->instance(PaymentService::class, $paymentService);

        $order = Order::factory()->create(['amount' => 100]);

        $result = $this->app->make(OrderService::class)->processPayment($order);

        $this->assertEquals('success', $result['status']);
    }

    public function test_handles_payment_failure()
    {
        $paymentService = Mockery::mock(PaymentService::class);
        $paymentService->shouldReceive('process')
            ->once()
            ->andThrow(new PaymentException('Insufficient funds'));

        app()->instance(PaymentService::class, $paymentService);

        $order = Order::factory()->create();

        $this->expectException(PaymentException::class);

        $this->app->make(OrderService::class)->processPayment($order);
    }
}

// HTTP ক্লায়েন্ট মকিং
class ApiClientTest extends TestCase
{
    public function test_fetches_user_data()
    {
        Http::fake([
            'api.example.com/users/*' => Http::response([
                'id' => 1,
                'name' => 'John Doe',
                'email' => 'john@example.com',
            ], 200),
        ]);

        $response = Http::get('api.example.com/users/1');

        $this->assertEquals(200, $response->status());
        $this->assertEquals('John Doe', $response->json('name'));
    }

    public function test_handles_api_error()
    {
        Http::fake([
            'api.example.com/users/*' => Http::response([], 404),
        ]);

        $response = Http::get('api.example.com/users/999');

        $this->assertEquals(404, $response->status());
    }
}

// ইভেন্ট মকিং
class EventTest extends TestCase
{
    public function test_dispatches_user_registered_event()
    {
        Event::fake();

        $user = User::factory()->create();

        event(new UserRegistered($user));

        Event::assertDispatched(UserRegistered::class, function ($event) use ($user) {
            return $event->user->id === $user->id;
        });
    }

    public function test_listens_to_user_registered_event()
    {
        Event::fake([UserRegistered::class]);

        $user = User::factory()->create();

        event(new UserRegistered($user));

        Event::assertListening(
            UserRegistered::class,
            SendWelcomeEmail::class
        );
    }
}
```

### When? (কখন?)
- এক্সটার্নাল API টেস্ট করতে
- সার্ভিস টেস্ট করতে
- ইভেন্ট টেস্ট করতে
- আইসোলেটেড ইউনিট টেস্ট করতে

---

## 7. Test Data (টেস্ট ডেটা)

### What? (কী?)
টেস্টিং এর জন্য ডেটা তৈরি এবং ম্যানেজ করার সিস্টেম।

### Why? (কেন?)
- টেস্ট ডেটা ম্যানেজমেন্ট
- রিয়েলিস্টিক টেস্ট
- ডেটা কনসিস্টেন্সি

### How? (কিভাবে?)
```php
// ফ্যাক্টরি ব্যবহার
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

// সিডার ব্যবহার
class TestDataSeeder extends Seeder
{
    public function run()
    {
        // অ্যাডমিন ইউজার
        User::factory()->admin()->create([
            'name' => 'Admin User',
            'email' => 'admin@example.com',
        ]);

        // সাধারণ ইউজার
        User::factory(5)->create();

        // পোস্ট ডেটা
        User::all()->each(function ($user) {
            Post::factory(rand(1, 5))->create(['user_id' => $user->id]);
        });
    }
}

// টেস্ট ডেটা হেল্পার
class TestDataHelper
{
    public static function createUserWithPosts($postCount = 3)
    {
        $user = User::factory()->create();
        $posts = Post::factory($postCount)->create(['user_id' => $user->id]);

        return compact('user', 'posts');
    }

    public static function createOrderWithItems($itemCount = 2)
    {
        $order = Order::factory()->create();
        $items = OrderItem::factory($itemCount)->create(['order_id' => $order->id]);

        return compact('order', 'items');
    }

    public static function createProductWithReviews($reviewCount = 3)
    {
        $product = Product::factory()->create();
        $reviews = Review::factory($reviewCount)->create(['product_id' => $product->id]);

        return compact('product', 'reviews');
    }
}

// টেস্টে ডেটা ব্যবহার
class UserControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_shows_user_with_posts()
    {
        $data = TestDataHelper::createUserWithPosts(5);
        
        $response = $this->get("/users/{$data['user']->id}");

        $response->assertStatus(200);
        $response->assertSee($data['user']->name);
        $response->assertSee($data['posts']->first()->title);
    }

    public function test_admin_can_see_all_users()
    {
        $admin = User::factory()->admin()->create();
        $users = User::factory(5)->create();

        $response = $this->actingAs($admin)->get('/admin/users');

        $response->assertStatus(200);
        $users->each(function ($user) use ($response) {
            $response->assertSee($user->name);
        });
    }
}
```

### When? (কখন?)
- টেস্ট ডেটা তৈরি করতে
- রিয়েলিস্টিক টেস্ট করতে
- ডেটা কনসিস্টেন্সি নিশ্চিত করতে

---

## 8. Test Organization (টেস্ট অরগানাইজেশন)

### What? (কী?)
টেস্ট ফাইল এবং ক্লাস অরগানাইজ করার সিস্টেম।

### Why? (কেন?)
- কোড অরগানাইজেশন
- টেস্ট মেইনটেনেন্স
- টিম কলাবরেশন

### How? (কিভাবে?)
```php
// টেস্ট ডিরেক্টরি স্ট্রাকচার
tests/
├── Feature/
│   ├── Auth/
│   │   ├── LoginTest.php
│   │   ├── RegisterTest.php
│   │   └── PasswordResetTest.php
│   ├── User/
│   │   ├── UserControllerTest.php
│   │   ├── UserProfileTest.php
│   │   └── UserSettingsTest.php
│   └── Admin/
│       ├── AdminDashboardTest.php
│       └── UserManagementTest.php
├── Unit/
│   ├── Models/
│   │   ├── UserTest.php
│   │   └── PostTest.php
│   ├── Services/
│   │   ├── EmailServiceTest.php
│   │   └── PaymentServiceTest.php
│   └── Helpers/
│       └── HelperTest.php
└── Browser/
    ├── Auth/
    │   └── LoginTest.php
    └── User/
        └── ProfileTest.php

// টেস্ট ট্রেইট ব্যবহার
trait CreatesUsers
{
    protected function createAdminUser()
    {
        return User::factory()->admin()->create();
    }

    protected function createRegularUser()
    {
        return User::factory()->create();
    }

    protected function createUserWithPosts($count = 3)
    {
        $user = User::factory()->create();
        $posts = Post::factory($count)->create(['user_id' => $user->id]);
        
        return compact('user', 'posts');
    }
}

// বেস টেস্ট ক্লাস
abstract class BaseTestCase extends TestCase
{
    use CreatesApplication, RefreshDatabase, CreatesUsers;

    protected function setUp(): void
    {
        parent::setUp();
        
        // কমন সেটআপ
        $this->withoutExceptionHandling();
    }

    protected function tearDown(): void
    {
        parent::tearDown();
        
        // ক্লিনআপ
        Mockery::close();
    }
}

// স্পেসিফিক টেস্ট ক্লাস
class UserControllerTest extends BaseTestCase
{
    public function test_index_shows_all_users()
    {
        $users = User::factory(3)->create();

        $response = $this->get('/users');

        $response->assertStatus(200);
        $users->each(function ($user) use ($response) {
            $response->assertSee($user->name);
        });
    }

    public function test_store_creates_new_user()
    {
        $userData = [
            'name' => 'John Doe',
            'email' => 'john@example.com',
            'password' => 'password123',
            'password_confirmation' => 'password123',
        ];

        $response = $this->post('/users', $userData);

        $response->assertRedirect('/users');
        $this->assertDatabaseHas('users', [
            'name' => 'John Doe',
            'email' => 'john@example.com',
        ]);
    }
}

// টেস্ট গ্রুপিং
class UserManagementTest extends BaseTestCase
{
    /** @group user-management */
    public function test_can_view_user_list()
    {
        // টেস্ট লজিক
    }

    /** @group user-management */
    public function test_can_create_user()
    {
        // টেস্ট লজিক
    }

    /** @group user-management */
    public function test_can_update_user()
    {
        // টেস্ট লজিক
    }
}

// টেস্ট কমান্ড
// php artisan test --group=user-management
// php artisan test --filter=UserManagementTest
// php artisan test --testsuite=Feature
```

### When? (কখন?)
- বড় প্রজেক্টে টেস্ট অরগানাইজ করতে
- টিম কলাবরেশন করতে
- টেস্ট মেইনটেনেন্স করতে

---

## 9. Test Coverage (টেস্ট কভারেজ)

### What? (কী?)
কোড কভারেজ মাপা এবং রিপোর্ট করার সিস্টেম।

### Why? (কেন?)
- কোড কোয়ালিটি নিশ্চিত করা
- আনটেস্টেড কোড খুঁজে বের করা
- টেস্টিং স্ট্র্যাটেজি উন্নত করা

### How? (কিভাবে?)
```php
// কভারেজ কনফিগারেশন (phpunit.xml)
<coverage processUncoveredFiles="true">
    <include>
        <directory suffix=".php">./app</directory>
    </include>
    <exclude>
        <directory suffix=".php">./app/Console</directory>
        <directory suffix=".php">./app/Exceptions</directory>
        <file>./app/Providers/AppServiceProvider.php</file>
    </exclude>
    <report>
        <html outputDirectory="./coverage"/>
        <clover outputFile="./coverage.xml"/>
    </report>
</coverage>

// কভারেজ কমান্ড
// php artisan test --coverage
// php artisan test --coverage-html=coverage
// php artisan test --coverage-clover=coverage.xml

// কভারেজ অ্যানালাইসিস
class CoverageAnalysis
{
    public function test_critical_paths()
    {
        // ক্রিটিকাল পাথ টেস্ট
        $this->testUserAuthentication();
        $this->testPaymentProcessing();
        $this->testOrderCreation();
    }

    public function test_edge_cases()
    {
        // এজ কেস টেস্ট
        $this->testInvalidInput();
        $this->testNetworkFailure();
        $this->testDatabaseFailure();
    }

    public function test_error_handling()
    {
        // এরর হ্যান্ডলিং টেস্ট
        $this->testValidationErrors();
        $this->testAuthenticationErrors();
        $this->testAuthorizationErrors();
    }
}

// কভারেজ রিপোর্ট
class CoverageReport
{
    public function generateReport()
    {
        $coverage = new \PHPUnit\Framework\TestResult();
        
        // কভারেজ ডেটা সংগ্রহ
        $coverageData = $coverage->getCodeCoverage();
        
        // রিপোর্ট জেনারেট
        $writer = new \PHPUnit\Framework\CodeCoverage\Report\Html\Facade;
        $writer->process($coverageData, './coverage');
        
        return 'Coverage report generated successfully!';
    }
}
```

### When? (কখন?)
- কোড কোয়ালিটি নিশ্চিত করতে
- আনটেস্টেড কোড খুঁজে বের করতে
- টেস্টিং স্ট্র্যাটেজি উন্নত করতে

---

## 10. Continuous Integration (সিঙ্গল ইন্টিগ্রেশন)

### What? (কী?)
অটোমেটেড টেস্টিং এবং ডেপ্লয়মেন্ট সিস্টেম।

### Why? (কেন?)
- অটোমেটেড টেস্টিং
- কোড কোয়ালিটি নিশ্চিত করা
- দ্রুত ফিডব্যাক

### How? (কিভাবে?)
```yaml
# GitHub Actions (.github/workflows/tests.yml)
name: Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  tests:
    runs-on: ubuntu-latest

    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_DATABASE: laravel_test
          MYSQL_ROOT_PASSWORD: password
        ports:
          - 3306:3306
        options: --health-cmd="mysqladmin ping" --health-interval=10s --health-timeout=5s --health-retries=3

    steps:
    - uses: actions/checkout@v3

    - name: Setup PHP
      uses: shivammathur/setup-php@v2
      with:
        php-version: '8.2'
        extensions: mbstring, xml, ctype, iconv, intl, pdo_mysql, dom, filter, gd, iconv, json, mbstring, pdo, phar, tokenizer, xml, xmlwriter, zip
        coverage: xdebug

    - name: Copy .env
      run: php -r "file_exists('.env') || copy('.env.example', '.env');"

    - name: Install Dependencies
      run: composer install -q --no-ansi --no-interaction --no-scripts --no-progress --prefer-dist

    - name: Generate key
      run: php artisan key:generate

    - name: Directory Permissions
      run: chmod -R 777 storage bootstrap/cache

    - name: Create Database
      run: |
        mysql -u root -ppassword -e "CREATE DATABASE IF NOT EXISTS laravel_test;"

    - name: Execute tests (Unit and Feature tests) via PHPUnit
      env:
        DB_CONNECTION: mysql
        DB_HOST: 127.0.0.1
        DB_PORT: 3306
        DB_DATABASE: laravel_test
        DB_USERNAME: root
        DB_PASSWORD: password
      run: vendor/bin/phpunit

    - name: Upload coverage reports to Codecov
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml
        flags: unittests
        name: codecov-umbrella
        fail_ci_if_error: true
```

### When? (কখন?)
- অটোমেটেড টেস্টিং সেটআপ করতে
- CI/CD পাইপলাইন তৈরি করতে
- কোড কোয়ালিটি নিশ্চিত করতে
