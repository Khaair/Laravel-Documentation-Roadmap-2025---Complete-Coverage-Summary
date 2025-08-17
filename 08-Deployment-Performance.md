# Laravel Documentation Road Map 2025 - Deployment & Performance

## 1. Deployment (ডেপ্লয়মেন্ট)

### What? (কী?)
Laravel অ্যাপ্লিকেশন প্রোডাকশন সার্ভারে ডেপ্লয় করার প্রক্রিয়া।

### Why? (কেন?)
- অ্যাপ্লিকেশন লাইভ করা
- ইউজার অ্যাক্সেস প্রদান
- স্কেলেবিলিটি
- পারফরম্যান্স

### How? (কিভাবে?)
```bash
# প্রোডাকশন সেটআপ
composer install --optimize-autoloader --no-dev
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan storage:link

# .env ফাইল কনফিগার
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com
DB_CONNECTION=mysql
CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis

# সার্ভার কনফিগারেশন (Nginx)
server {
    listen 80;
    server_name yourdomain.com;
    root /var/www/html/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}

# SSL সার্টিফিকেট (Let's Encrypt)
sudo certbot --nginx -d yourdomain.com

# ডেটাবেস মাইগ্রেশন
php artisan migrate --force

# কুয়েড ওয়ার্কার
php artisan queue:work --daemon

# সুপারভাইজর কনফিগারেশন
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/html/artisan queue:work redis --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=8
redirect_stderr=true
stdout_logfile=/var/www/html/storage/logs/worker.log
stopwaitsecs=3600
```

### When? (কখন?)
- অ্যাপ্লিকেশন লাইভ করতে
- প্রোডাকশন এনভায়রনমেন্ট সেটআপ করতে
- সার্ভার কনফিগারেশন করতে

---

## 2. Performance Optimization (পারফরম্যান্স অপটিমাইজেশন)

### What? (কী?)
Laravel অ্যাপ্লিকেশনের পারফরম্যান্স বাড়ানোর জন্য বিভিন্ন অপটিমাইজেশন টেকনিক।

### Why? (কেন?)
- দ্রুত রেসপন্স টাইম
- কম রিসোর্স ব্যবহার
- স্কেলেবিলিটি
- ইউজার এক্সপেরিয়েন্স

### How? (কিভাবে?)
```php
// ক্যাশিং অপটিমাইজেশন
class UserController extends Controller
{
    public function index()
    {
        $users = Cache::remember('users.all', 3600, function () {
            return User::with(['profile', 'posts'])->get();
        });

        return view('users.index', compact('users'));
    }

    public function show($id)
    {
        $user = Cache::remember("user.{$id}", 1800, function () use ($id) {
            return User::with(['profile', 'posts'])->findOrFail($id);
        });

        return view('users.show', compact('user'));
    }
}

// ডেটাবেস অপটিমাইজেশন
class PostController extends Controller
{
    public function index()
    {
        // Eager Loading
        $posts = Post::with(['user', 'comments', 'tags'])
            ->where('is_published', true)
            ->orderBy('created_at', 'desc')
            ->paginate(15);

        return view('posts.index', compact('posts'));
    }

    public function search(Request $request)
    {
        $query = $request->get('q');

        // ইনডেক্স ব্যবহার
        $posts = Post::where('title', 'LIKE', "%{$query}%")
            ->orWhere('content', 'LIKE', "%{$query}%")
            ->with(['user'])
            ->paginate(15);

        return view('posts.search', compact('posts', 'query'));
    }
}

// কুয়েড অপটিমাইজেশন
class ProcessLargeData implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public $timeout = 300;
    public $tries = 3;

    public function handle()
    {
        // বড় ডেটা প্রসেসিং
        User::chunk(1000, function ($users) {
            foreach ($users as $user) {
                ProcessUserData::dispatch($user);
            }
        });
    }
}

// রেডিস অপটিমাইজেশন
class CacheService
{
    public function cacheUserData($userId)
    {
        $key = "user_data:{$userId}";
        
        return Cache::tags(['users', "user:{$userId}"])
            ->remember($key, 3600, function () use ($userId) {
                return User::with(['profile', 'posts'])->find($userId);
            });
    }

    public function invalidateUserCache($userId)
    {
        Cache::tags(["user:{$userId}"])->flush();
    }
}

// অ্যাপ্লিকেশন ক্যাশিং
// config/cache.php
'default' => env('CACHE_DRIVER', 'redis'),

'stores' => [
    'redis' => [
        'driver' => 'redis',
        'connection' => 'cache',
        'lock_connection' => 'default',
    ],
],

// রাউট ক্যাশিং
php artisan route:cache

// কনফিগারেশন ক্যাশিং
php artisan config:cache

// ভিউ ক্যাশিং
php artisan view:cache
```

### When? (কখন?)
- অ্যাপ্লিকেশন পারফরম্যান্স বাড়াতে
- রেসপন্স টাইম কমাতে
- রিসোর্স ব্যবহার অপটিমাইজ করতে

---

## 3. Server Optimization (সার্ভার অপটিমাইজেশন)

### What? (কী?)
সার্ভার লেভেলে পারফরম্যান্স অপটিমাইজেশন।

### Why? (কেন?)
- সার্ভার পারফরম্যান্স
- রিসোর্স অপটিমাইজেশন
- স্কেলেবিলিটি
- সিকিউরিটি

### How? (কিভাবে?)
```nginx
# Nginx অপটিমাইজেশন
server {
    listen 80;
    server_name yourdomain.com;
    root /var/www/html/public;

    # Gzip কম্প্রেশন
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied expired no-cache no-store private must-revalidate auth;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/xml+rss
        application/json;

    # ক্যাশিং
    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # PHP-FPM অপটিমাইজেশন
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
        
        # FastCGI ক্যাশিং
        fastcgi_cache_path /tmp/nginx_cache levels=1:2 keys_zone=my_cache:10m max_size=10g inactive=60m use_temp_path=off;
        fastcgi_cache_key "$request_method$request_uri";
        fastcgi_cache_use_stale error timeout http_500 http_503;
        fastcgi_cache_valid 200 60m;
    }

    # সিকিউরিটি হেডার
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Content-Security-Policy "default-src 'self' http: https: data: blob: 'unsafe-inline'" always;
}

# PHP-FPM কনফিগারেশন
[www]
user = www-data
group = www-data
listen = /run/php/php8.2-fpm.sock
listen.owner = www-data
listen.group = www-data
pm = dynamic
pm.max_children = 50
pm.start_servers = 5
pm.min_spare_servers = 5
pm.max_spare_servers = 35
pm.max_requests = 500
```

### When? (কখন?)
- সার্ভার পারফরম্যান্স বাড়াতে
- রিসোর্স ব্যবহার অপটিমাইজ করতে
- সিকিউরিটি বাড়াতে

---

## 4. Database Optimization (ডেটাবেস অপটিমাইজেশন)

### What? (কী?)
ডেটাবেস পারফরম্যান্স এবং কুয়েরি অপটিমাইজেশন।

### Why? (কেন?)
- দ্রুত কুয়েরি এক্সিকিউশন
- কম রিসোর্স ব্যবহার
- স্কেলেবিলিটি
- ডেটা ইন্টিগ্রিটি

### How? (কিভাবে?)
```sql
-- ইনডেক্স তৈরি
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_comments_post_id ON comments(post_id);
CREATE INDEX idx_users_created_at ON users(created_at);

-- কম্পোজিট ইনডেক্স
CREATE INDEX idx_posts_user_status ON posts(user_id, status);
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);

-- কুয়েরি অপটিমাইজেশন
-- খারাপ কুয়েরি
SELECT * FROM users WHERE email LIKE '%@example.com';

-- ভালো কুয়েরি
SELECT id, name, email FROM users WHERE email LIKE 'user%@example.com';

-- জয়েন অপটিমাইজেশন
SELECT u.name, p.title, c.content
FROM users u
INNER JOIN posts p ON u.id = p.user_id
INNER JOIN comments c ON p.id = c.post_id
WHERE u.is_active = 1
AND p.is_published = 1;

-- সাবকুয়েরি অপটিমাইজেশন
SELECT u.name, 
       (SELECT COUNT(*) FROM posts WHERE user_id = u.id) as post_count
FROM users u
WHERE u.is_active = 1;

-- পার্টিশনিং
CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    amount DECIMAL(10,2),
    created_at TIMESTAMP
) PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026)
);
```

### When? (কখন?)
- ডেটাবেস পারফরম্যান্স বাড়াতে
- কুয়েরি অপটিমাইজ করতে
- ইনডেক্স তৈরি করতে

---

## 5. Caching Strategies (ক্যাশিং স্ট্র্যাটেজি)

### What? (কী?)
ডেটা ক্যাশিং এবং মেমরি অপটিমাইজেশন স্ট্র্যাটেজি।

### Why? (কেন?)
- দ্রুত ডেটা অ্যাক্সেস
- কম ডেটাবেস লোড
- স্কেলেবিলিটি
- পারফরম্যান্স

### How? (কিভাবে?)
```php
// মাল্টি-লেভেল ক্যাশিং
class MultiLevelCache
{
    public function getUser($id)
    {
        // লেভেল 1: অ্যাপ্লিকেশন ক্যাশ
        $user = Cache::get("user:{$id}");
        
        if (!$user) {
            // লেভেল 2: ডেটাবেস কুয়েরি
            $user = User::find($id);
            
            if ($user) {
                // ক্যাশে সেভ
                Cache::put("user:{$id}", $user, 3600);
            }
        }
        
        return $user;
    }

    public function getUsersList()
    {
        return Cache::tags(['users', 'list'])
            ->remember('users.all', 1800, function () {
                return User::with(['profile'])->get();
            });
    }

    public function invalidateUserCache($userId)
    {
        Cache::tags(["user:{$userId}"])->flush();
    }
}

// রেডিস ক্যাশিং
class RedisCache
{
    public function cacheUserData($userId)
    {
        $key = "user_data:{$userId}";
        
        return Redis::remember($key, 3600, function () use ($userId) {
            return User::with(['profile', 'posts'])->find($userId);
        });
    }

    public function cacheWithTags($key, $data, $tags, $ttl = 3600)
    {
        Redis::pipeline(function ($pipe) use ($key, $data, $tags, $ttl) {
            $pipe->setex($key, $ttl, serialize($data));
            
            foreach ($tags as $tag) {
                $pipe->sadd("tag:{$tag}", $key);
            }
        });
    }

    public function invalidateByTag($tag)
    {
        $keys = Redis::smembers("tag:{$tag}");
        
        if (!empty($keys)) {
            Redis::del($keys);
            Redis::del("tag:{$tag}");
        }
    }
}

// ক্যাশিং মিডলওয়্যার
class CacheMiddleware
{
    public function handle($request, Closure $next)
    {
        $key = 'page:' . md5($request->fullUrl());
        
        if (Cache::has($key)) {
            return response(Cache::get($key));
        }
        
        $response = $next($request);
        
        if ($response->status() === 200) {
            Cache::put($key, $response->getContent(), 300);
        }
        
        return $response;
    }
}
```

### When? (কখন?)
- ডেটা অ্যাক্সেস স্পিড বাড়াতে
- ডেটাবেস লোড কমাতে
- স্কেলেবিলিটি বাড়াতে

---

## 6. Queue Optimization (কুয়েড অপটিমাইজেশন)

### What? (কী?)
ব্যাকগ্রাউন্ড জব প্রসেসিং এবং কুয়েড অপটিমাইজেশন।

### Why? (কেন?)
- অ্যাসিঙ্ক্রোনাস প্রসেসিং
- পারফরম্যান্স
- স্কেলেবিলিটি
- ইউজার এক্সপেরিয়েন্স

### How? (কিভাবে?)
```php
// কুয়েড কনফিগারেশন
'default' => env('QUEUE_CONNECTION', 'redis'),

'connections' => [
    'redis' => [
        'driver' => 'redis',
        'connection' => 'default',
        'queue' => env('REDIS_QUEUE', 'default'),
        'retry_after' => 90,
        'block_for' => null,
    ],
],

// জব অপটিমাইজেশন
class ProcessLargeData implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public $timeout = 300;
    public $tries = 3;
    public $maxExceptions = 3;

    public function handle()
    {
        // চাঙ্কিং ব্যবহার
        User::chunk(1000, function ($users) {
            foreach ($users as $user) {
                ProcessUserData::dispatch($user)->onQueue('user-processing');
            }
        });
    }

    public function failed(Throwable $exception)
    {
        Log::error('Job failed: ' . $exception->getMessage());
    }
}

// ব্যাচ প্রসেসিং
class BatchProcessor
{
    public function processBatch()
    {
        $batch = Bus::batch([
            new ProcessUserData(1),
            new ProcessUserData(2),
            new ProcessUserData(3),
        ])->then(function (Batch $batch) {
            // ব্যাচ সম্পন্ন
        })->catch(function (Batch $batch, Throwable $e) {
            // ব্যাচ ব্যর্থ
        })->finally(function (Batch $batch) {
            // ব্যাচ শেষ
        })->dispatch();
    }
}

// কুয়েড মনিটরিং
class QueueMonitor
{
    public function getQueueStats()
    {
        return [
            'pending' => Redis::llen('queues:default'),
            'processing' => Redis::zcard('processing'),
            'failed' => Redis::zcard('failed'),
        ];
    }

    public function retryFailedJobs()
    {
        $failedJobs = Redis::zrange('failed', 0, -1);
        
        foreach ($failedJobs as $job) {
            // জব রিট্রাই
        }
    }
}
```

### When? (কখন?)
- ব্যাকগ্রাউন্ড প্রসেসিং করতে
- পারফরম্যান্স বাড়াতে
- স্কেলেবিলিটি বাড়াতে

---

## 7. Monitoring & Logging (মনিটরিং এবং লগিং)

### What? (কী?)
অ্যাপ্লিকেশন মনিটরিং এবং লগিং সিস্টেম।

### Why? (কেন?)
- পারফরম্যান্স ট্র্যাকিং
- এরর মনিটরিং
- সিকিউরিটি
- ডিবাগিং

### How? (কিভাবে?)
```php
// কাস্টম লগিং
class CustomLogger
{
    public function logUserAction($user, $action, $details = [])
    {
        Log::channel('user_actions')->info('User action', [
            'user_id' => $user->id,
            'action' => $action,
            'details' => $details,
            'ip' => request()->ip(),
            'user_agent' => request()->userAgent(),
        ]);
    }

    public function logPerformance($operation, $duration)
    {
        Log::channel('performance')->info('Performance metric', [
            'operation' => $operation,
            'duration' => $duration,
            'memory_usage' => memory_get_usage(true),
        ]);
    }
}

// পারফরম্যান্স মনিটরিং
class PerformanceMonitor
{
    public function monitorQuery($query, $duration)
    {
        if ($duration > 1000) { // 1 second
            Log::warning('Slow query detected', [
                'query' => $query,
                'duration' => $duration,
            ]);
        }
    }

    public function monitorMemory()
    {
        $memoryUsage = memory_get_usage(true);
        $memoryLimit = ini_get('memory_limit');
        
        if ($memoryUsage > $this->parseMemoryLimit($memoryLimit) * 0.8) {
            Log::warning('High memory usage', [
                'usage' => $memoryUsage,
                'limit' => $memoryLimit,
            ]);
        }
    }
}

// হেলথ চেক
class HealthCheck
{
    public function checkDatabase()
    {
        try {
            DB::connection()->getPdo();
            return ['status' => 'healthy', 'message' => 'Database connection OK'];
        } catch (\Exception $e) {
            return ['status' => 'unhealthy', 'message' => $e->getMessage()];
        }
    }

    public function checkRedis()
    {
        try {
            Redis::ping();
            return ['status' => 'healthy', 'message' => 'Redis connection OK'];
        } catch (\Exception $e) {
            return ['status' => 'unhealthy', 'message' => $e->getMessage()];
        }
    }

    public function checkQueue()
    {
        $pendingJobs = Redis::llen('queues:default');
        
        if ($pendingJobs > 1000) {
            return ['status' => 'warning', 'message' => "High queue load: {$pendingJobs} jobs"];
        }
        
        return ['status' => 'healthy', 'message' => 'Queue load normal'];
    }
}
```

### When? (কখন?)
- অ্যাপ্লিকেশন মনিটর করতে
- পারফরম্যান্স ট্র্যাক করতে
- এরর ডিটেক্ট করতে

---

## 8. Security Optimization (সিকিউরিটি অপটিমাইজেশন)

### What? (কী?)
অ্যাপ্লিকেশন সিকিউরিটি এবং থ্রেট প্রিভেনশন।

### Why? (কেন?)
- ডেটা প্রটেকশন
- ইউজার সিকিউরিটি
- অ্যাটাক প্রিভেনশন
- কমপ্লায়েন্স

### How? (কিভাবে?)
```php
// সিকিউরিটি মিডলওয়্যার
class SecurityMiddleware
{
    public function handle($request, Closure $next)
    {
        $response = $next($request);

        // সিকিউরিটি হেডার
        $response->headers->set('X-Frame-Options', 'SAMEORIGIN');
        $response->headers->set('X-Content-Type-Options', 'nosniff');
        $response->headers->set('X-XSS-Protection', '1; mode=block');
        $response->headers->set('Referrer-Policy', 'strict-origin-when-cross-origin');
        $response->headers->set('Content-Security-Policy', "default-src 'self'");

        return $response;
    }
}

// রেট লিমিটিং
class RateLimiter
{
    public function handle($request, Closure $next)
    {
        $key = 'rate_limit:' . $request->ip();
        $maxAttempts = 100;
        $decayMinutes = 1;

        if (RateLimiter::tooManyAttempts($key, $maxAttempts)) {
            return response()->json([
                'message' => 'Too many requests'
            ], 429);
        }

        RateLimiter::hit($key, $decayMinutes * 60);

        return $next($request);
    }
}

// ইনপুট স্যানিটাইজেশন
class InputSanitizer
{
    public function sanitize($input)
    {
        if (is_array($input)) {
            return array_map([$this, 'sanitize'], $input);
        }

        if (is_string($input)) {
            return htmlspecialchars($input, ENT_QUOTES, 'UTF-8');
        }

        return $input;
    }

    public function validateEmail($email)
    {
        return filter_var($email, FILTER_VALIDATE_EMAIL) !== false;
    }

    public function validateUrl($url)
    {
        return filter_var($url, FILTER_VALIDATE_URL) !== false;
    }
}

// অডিট লগিং
class AuditLogger
{
    public function logUserAction($user, $action, $resource = null)
    {
        DB::table('audit_logs')->insert([
            'user_id' => $user->id,
            'action' => $action,
            'resource_type' => $resource ? get_class($resource) : null,
            'resource_id' => $resource ? $resource->id : null,
            'ip_address' => request()->ip(),
            'user_agent' => request()->userAgent(),
            'created_at' => now(),
        ]);
    }
}
```

### When? (কখন?)
- অ্যাপ্লিকেশন সিকিউর করতে
- ডেটা প্রটেক্ট করতে
- অ্যাটাক প্রতিরোধ করতে

---

## 9. CDN & Asset Optimization (CDN এবং অ্যাসেট অপটিমাইজেশন)

### What? (কী?)
স্ট্যাটিক অ্যাসেট অপটিমাইজেশন এবং CDN ব্যবহার।

### Why? (কেন?)
- দ্রুত লোডিং
- ব্যান্ডউইথ সেভিং
- স্কেলেবিলিটি
- ইউজার এক্সপেরিয়েন্স

### How? (কিভাবে?)
```php
// অ্যাসেট অপটিমাইজেশন
class AssetOptimizer
{
    public function optimizeImages()
    {
        $images = Storage::disk('public')->files('images');
        
        foreach ($images as $image) {
            $this->compressImage($image);
            $this->generateThumbnails($image);
        }
    }

    public function compressImage($path)
    {
        $image = Image::make(storage_path("app/public/{$path}"));
        
        $image->resize(800, null, function ($constraint) {
            $constraint->aspectRatio();
            $constraint->upsize();
        });
        
        $image->save(storage_path("app/public/{$path}"), 80);
    }

    public function generateThumbnails($path)
    {
        $sizes = [150, 300, 600];
        
        foreach ($sizes as $size) {
            $thumbnail = Image::make(storage_path("app/public/{$path}"));
            
            $thumbnail->resize($size, null, function ($constraint) {
                $constraint->aspectRatio();
                $constraint->upsize();
            });
            
            $thumbnailPath = str_replace('.jpg', "_{$size}.jpg", $path);
            $thumbnail->save(storage_path("app/public/{$thumbnailPath}"));
        }
    }
}

// CDN কনফিগারেশন
class CDNService
{
    public function getAssetUrl($path)
    {
        $cdnUrl = config('app.cdn_url');
        
        if ($cdnUrl) {
            return $cdnUrl . '/' . $path;
        }
        
        return asset($path);
    }

    public function uploadToCDN($localPath, $remotePath)
    {
        $cdn = Storage::disk('s3');
        
        $cdn->put($remotePath, Storage::disk('public')->get($localPath), 'public');
        
        return $this->getAssetUrl($remotePath);
    }
}

// অ্যাসেট ভার্সনিং
class AssetVersioning
{
    public function getVersionedAsset($path)
    {
        $version = Cache::remember("asset_version:{$path}", 3600, function () use ($path) {
            return md5_file(public_path($path));
        });
        
        return asset($path) . '?v=' . $version;
    }
}
```

### When? (কখন?)
- অ্যাসেট লোডিং স্পিড বাড়াতে
- ব্যান্ডউইথ সেভ করতে
- স্কেলেবিলিটি বাড়াতে

---

## 10. Load Balancing (লোড ব্যালেন্সিং)

### What? (কী?)
মাল্টিপল সার্ভার লোড ব্যালেন্সিং এবং স্কেলিং।

### Why? (কেন?)
- স্কেলেবিলিটি
- হাই অ্যাভেইলেবিলিটি
- পারফরম্যান্স
- ফল্ট টলারেন্স

### How? (কিভাবে?)
```nginx
# Nginx লোড ব্যালেন্সার
upstream backend {
    least_conn;
    server 192.168.1.10:80 weight=3 max_fails=3 fail_timeout=30s;
    server 192.168.1.11:80 weight=3 max_fails=3 fail_timeout=30s;
    server 192.168.1.12:80 weight=3 max_fails=3 fail_timeout=30s;
    keepalive 32;
}

server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # কানেকশন অপটিমাইজেশন
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_request_buffering off;
    }
}

# Redis ক্লাস্টারিং
'redis' => [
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
    'session' => [
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'password' => env('REDIS_PASSWORD', null),
        'port' => env('REDIS_PORT', 6379),
        'database' => env('REDIS_SESSION_DB', 2),
    ],
],

# ডেটাবেস রেপ্লিকেশন
'mysql' => [
    'read' => [
        'host' => env('DB_READ_HOST', '127.0.0.1'),
    ],
    'write' => [
        'host' => env('DB_WRITE_HOST', '127.0.0.1'),
    ],
    'sticky' => true,
    'options' => [
        PDO::MYSQL_ATTR_INIT_COMMAND => "SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci",
    ],
],
```

### When? (কখন?)
- অ্যাপ্লিকেশন স্কেল করতে
- হাই অ্যাভেইলেবিলিটি নিশ্চিত করতে
- লোড ডিস্ট্রিবিউট করতে
