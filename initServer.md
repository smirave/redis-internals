# initServer() — Server Bootstrap Phase

---

## مقدمه

تابع `initServer()` مهم‌ترین مرحله راه‌اندازی Redis است.

این تابع مسئول ساخت تمام زیرساخت‌های مورد نیاز Redis قبل از شروع پردازش درخواست‌هاست.

در این نقطه:

- هیچ پورتی هنوز Listen نشده است.
    
- هیچ کلاینتی متصل نشده است.
    
- هیچ داده‌ای از RDB یا AOF بارگذاری نشده است.
    
- حلقه اصلی Event Loop هنوز اجرا نشده است.
    

هدف این تابع تنها آماده‌سازی محیط اجرای Redis است.

می‌توان `initServer()` را به عنوان مرحله Bootstrap سیستم در نظر گرفت.

---

# 1. Signal Initialization

```c
signal(SIGHUP, SIG_IGN);
signal(SIGPIPE, SIG_IGN);
setupSignalHandlers();
```

## هدف

پیکربندی رفتار Redis در برابر Signal های سیستم عامل.

---

## SIGHUP

```c
signal(SIGHUP, SIG_IGN);
```

به صورت پیش‌فرض، بسته شدن Terminal می‌تواند باعث ارسال SIGHUP به Process شود.

ردیس این سیگنال را نادیده می‌گیرد تا اجرای آن وابسته به Session ترمینال نباشد.

---

## SIGPIPE

```c
signal(SIGPIPE, SIG_IGN);
```

زمانی رخ می‌دهد که Redis بخواهد روی Socket بسته شده داده ارسال کند.

بدون این تنظیم، سیستم عامل می‌تواند کل Process را Terminate کند.

ردیس ترجیح می‌دهد خطا را مدیریت کند تا اینکه Process از بین برود.

---

## setupSignalHandlers()

ثبت Handler های اختصاصی Redis برای:

- SIGTERM
    
- SIGINT
    
- SIGSEGV
    
- SIGBUS
    
- سایر سیگنال‌های حیاتی
    

این Handler ها مسئول:

- Shutdown ایمن
    
- تولید Crash Report
    
- ثبت Stack Trace
    

هستند.

---

# 2. Thread Infrastructure

```c
ThreadsManager_init();
makeThreadKillable();
```

## هدف

راه‌اندازی زیرساخت Thread های Redis.

---

ردیس از Thread های کمکی برای بخش‌هایی مانند:

- I/O Threads
    
- BIO Threads
    
- Module Threads
    

استفاده می‌کند.

این قسمت ساختارهای مدیریتی مربوط به Thread ها را ایجاد می‌کند.

---

# 3. Logging Subsystem

```c
if (server.syslog_enabled) {
    openlog(...);
}
```

## هدف

اتصال Redis به Syslog سیستم عامل.

در صورت فعال بودن:

```conf
syslog-enabled yes
```

پیام‌های Redis در Syslog ثبت می‌شوند.

این قابلیت معمولاً در محیط‌های Production مورد استفاده قرار می‌گیرد.

---

# 4. Core Server State Initialization

نمونه:

```c
server.pid = getpid();
server.main_thread_id = pthread_self();
server.current_client = NULL;
```

## هدف

ثبت وضعیت پایه سرور.

---

### PID

```c
server.pid
```

شناسه Process فعلی.

---

### Main Thread

```c
server.main_thread_id
```

شناسه Thread اصلی Redis.

---

### Current Client

```c
server.current_client
```

کلاینتی که در حال حاضر توسط Command Executor پردازش می‌شود.

در ابتدای اجرا مقدار آن NULL است.

---

# 5. Global Collections

بخش بزرگی از initServer صرف ساخت Collection های اصلی Redis می‌شود.

---

## Clients List

```c
server.clients = listCreate();
```

نگهداری تمام Client های متصل.

هر اتصال TCP در نهایت یک Client Object ایجاد می‌کند که در این لیست قرار می‌گیرد.

---

## Clients Index

```c
server.clients_index = raxNew();
```

نسخه ایندکس شده کلاینت‌ها.

برای جستجوی سریع‌تر نسبت به پیمایش لیست استفاده می‌شود.

---

## Clients Pending Write

```c
server.clients_pending_write
```

کلاینت‌هایی که پاسخ آماده ارسال دارند.

---

## Clients Pending Read

```c
server.clients_pending_read
```

کلاینت‌هایی که داده جدید از Socket آن‌ها دریافت شده است.

---

## Monitors

```c
server.monitors
```

نگهداری Client هایی که دستور:

```redis
MONITOR
```

را اجرا کرده‌اند.

---

## Slaves

```c
server.slaves
```

لیست Replica ها.

---

# 6. Memory Tracking Infrastructure

```c
server.system_memory_size =
    zmalloc_get_memory_size();
```

## هدف

تشخیص حافظه فیزیکی سیستم.

این مقدار بعداً در:

- Eviction
    
- Memory Statistics
    
- Maxmemory Enforcement
    

استفاده می‌شود.

---

# 7. Shared Objects

```c
createSharedObjects();
```

## هدف

کاهش تعداد Allocation ها.

---

ردیس مجموعه‌ای از Object های بسیار پرمصرف را تنها یک بار ایجاد می‌کند.

نمونه:

```text
+OK
:0
:1
$-1
*-1
```

سپس در تمام طول عمر Process از همان Object ها استفاده می‌کند.

این تکنیک باعث:

- کاهش مصرف حافظه
    
- کاهش malloc/free
    
- بهبود Cache Locality
    

می‌شود.

---

# 8. Open Files Limit

```c
adjustOpenFilesLimit();
```

## هدف

افزایش محدودیت File Descriptor ها.

---

هر Client حداقل یک Socket باز دارد.

بنابراین تعداد زیاد Client ها مستقیماً نیازمند تعداد زیاد File Descriptor است.

Redis تلاش می‌کند مقدار:

```bash
ulimit -n
```

را با نیازهای خود هماهنگ کند.

---

# 9. Monotonic Clock

```c
monotonicInit();
```

## هدف

استفاده از ساعت یکنواخت سیستم عامل.

---

ردیس برای اندازه‌گیری زمان سپری شده از Monotonic Clock استفاده می‌کند.

مزایا:

- عدم تأثیر تغییر ساعت سیستم
    
- دقت بیشتر در Timeout ها
    
- دقت بیشتر در Latency Measurement
    

---

# 10. Event Loop Creation

```c
server.el =
    aeCreateEventLoop(...);
```

## مهم‌ترین مرحله Bootstrap

در این بخش Event Loop Redis ساخته می‌شود.

تمام عملیات Redis بر پایه این Event Loop انجام می‌شوند:

- Accept Connection
    
- Read Request
    
- Write Response
    
- Timers
    
- Cron Jobs
    

---

معماری Redis اساساً Event Driven است و این ساختار قلب سیستم محسوب می‌شود.
منظور قلب ردیس یعنی server آن است!

---

# 11. Database Allocation

```c
server.db =
    zmalloc(sizeof(redisDb) * server.dbnum);
```

## هدف

ایجاد تمام Database های منطقی Redis.

---

اگر:

```conf
databases 16
```

باشد:

```text
db0
db1
...
db15
```

ایجاد می‌شوند.

---

# 12. Database Internal Structures

برای هر Database:

```c
server.db[j].keys
```

جدول اصلی Key ها.

---

```c
server.db[j].expires
```

جدول زمان انقضای Key ها.

---

```c
server.db[j].blocking_keys
```

کلیدهایی که عملیات Blocking روی آن‌ها انجام شده است.

---

```c
server.db[j].watched_keys
```

ساختار مورد استفاده توسط:

```redis
WATCH
MULTI
EXEC
```

---

# 13. Eviction Infrastructure

```c
evictionPoolAlloc();
```

## هدف

پشتیبانی از سیاست‌های Eviction.

---

این ساختار برای نگهداری بهترین کاندیدهای حذف استفاده می‌شود.

در سیاست‌هایی مانند:

- allkeys-lru
    
- volatile-lru
    

نقش مهمی دارد.

---

# 14. Pub/Sub Infrastructure

```c
server.pubsub_channels
server.pubsub_patterns
server.pubsubshard_channels
```

## هدف

مدیریت Subscription ها.

---

این ساختارها نگاشت:

Channel → Subscribers

را نگهداری می‌کنند.

---

# 15. Persistence State

```c
server.aof_buf
server.child_pid
server.lastsave
```

## هدف

آماده‌سازی وضعیت اولیه Persistence.

---

در این مرحله هنوز:

- RDB Save
    
- AOF Rewrite
    
- Fork Child
    

وجود ندارد.

فقط وضعیت اولیه مقداردهی می‌شود.

---

# 16. Statistics System

```c
resetServerStats();
```

## هدف

راه‌اندازی شمارنده‌های داخلی Redis.

نمونه:

- Commands Processed
    
- Connections Received
    
- Expired Keys
    
- Evicted Keys
    

---

# 17. Server Cron Registration

```c
aeCreateTimeEvent(
    server.el,
    1,
    serverCron,
    NULL,
    NULL
);
```

## اهمیت

serverCron مهم‌ترین Job دوره‌ای Redis است.

مسئول:

- Expire Processing
    
- Client Timeout
    
- Replication Maintenance
    
- Persistence Checks
    
- Statistics Update
    

---

# 18. Module Wakeup Pipe

```c
aeCreateFileEvent(...)
```

## هدف

بیدار کردن Event Loop از Thread های خارجی.

این Pipe پل ارتباطی Module Thread ها با Thread اصلی Redis است.

---

# 19. BeforeSleep / AfterSleep Hooks

```c
aeSetBeforeSleepProc(...)
aeSetAfterSleepProc(...)
```

## هدف

اجرای عملیات خاص قبل و بعد از Sleep شدن Event Loop.

این Hook ها بخش مهمی از چرخه اجرای Redis هستند.

---

# 20. Lua & Functions Engine

```c
luaEnvInit();
scriptingInit(1);
functionsInit();
```

## هدف

راه‌اندازی Runtime مربوط به:

```redis
EVAL
FCALL
FUNCTION LOAD
```

---

# 21. ACL System

```c
ACLUpdateDefaultUserPassword(...)
```

## هدف

پیکربندی کاربر پیش‌فرض Redis.

این مرحله سیستم احراز هویت Redis را فعال می‌کند.

---

# 22. Watchdog

```c
applyWatchdogPeriod();
```

## هدف

تشخیص وضعیت‌های Hang یا Freeze شدن Process.

در صورت وقوع مشکل، اطلاعات Debugging جمع‌آوری می‌شود.

---

# جمع‌بندی

پس از پایان initServer():

- ساختارهای حافظه ساخته شده‌اند.
    
- Event Loop ایجاد شده است.
    
- Database ها آماده هستند.
    
- Pub/Sub آماده است.
    
- ACL آماده است.
    
- Lua آماده است.
    
- Replication State آماده است.
    
- Timer های اصلی ثبت شده‌اند.
    

اما Redis هنوز وارد فاز سرویس‌دهی نشده است.

مرحله بعدی معمولاً شامل:

1. بارگذاری داده‌ها از Persistence
    
2. راه‌اندازی Listener ها
    
3. ورود به aeMain()
    

است؛ جایی که Redis وارد حلقه بی‌نهایت پردازش درخواست‌ها می‌شود.