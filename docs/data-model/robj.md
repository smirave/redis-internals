# Redis Startup Sequence - بخش اول `main()`

# 🎯 ایده اصلی

یکی از مهم‌ترین مفاهیم در معماری Redis، مفهوم **Redis Object** یا `robj` است.

ردیس هیچ‌وقت داده‌ها را مستقیماً به شکل String، List، Set یا Hash ذخیره نمی‌کند.

تمام داده‌ها ابتدا داخل یک ساختار عمومی به نام `robj` قرار می‌گیرند.

مثال:

```redis
SET name amir
```

در ذهن ما:

```text
name -> "amir"
```

اما در Redis:

```text
name
 │
 ▼
+------------------+
| redisObject      |
+------------------+
| type             |
| encoding         |
| lru              |
| refcount         |
| ptr ------------+|
+-----------------||
                  ||
                  ▼▼
            +----------+
            | "amir"   |
            +----------+
```

---

# 🧠 robj چیست؟

اول اینکه `robj` یک Container عمومی برای نگهداری داده‌ها در Redis است.

تقریباً همه انواع داده Redis از آن استفاده می‌کنند:

```text
String
List
Set
Hash
Sorted Set
Stream
```

---

# 📦 فیلدهای اصلی robj

---

## 1. type

نوع منطقی داده را مشخص می‌کند.

نمونه‌ها:

```c
OBJ_STRING
OBJ_LIST
OBJ_SET
OBJ_HASH
OBJ_ZSET
OBJ_STREAM
```

مثال:

```redis
SET name amir
```

```text
type = OBJ_STRING
```

---

مثال:

```redis
LPUSH users ali
```

```text
type = OBJ_LIST
```

---

## 2. encoding

مهم‌ترین فیلد بعد از type.

---

### تفاوت type و encoding

`type` می‌گوید:

```text
این داده چیست؟
```

`encoding` می‌گوید:

```text
این داده چطور در حافظه ذخیره شده است؟
```

---

### مثال اول

```redis
SET age 25
```

```text
type     = OBJ_STRING
encoding = OBJ_ENCODING_INT
```

---

### مثال دوم

```redis
SET name amir
```

```text
type     = OBJ_STRING
encoding = OBJ_ENCODING_EMBSTR
```

---

### مثال سوم

```redis
SET article "very very large text ..."
```

```text
type     = OBJ_STRING
encoding = OBJ_ENCODING_RAW
```

---

## دیاگرام تفاوت type و encoding

### age = 25

```text
OBJ_STRING
     │
     ▼
OBJ_ENCODING_INT
     │
     ▼
25
```

---

### name = amir

```text
OBJ_STRING
     │
     ▼
OBJ_ENCODING_EMBSTR
     │
     ▼
"amir"
```

---

### article = huge_text

```text
OBJ_STRING
     │
     ▼
OBJ_ENCODING_RAW
     │
     ▼
Large SDS Buffer
```

---

## نکته مهم

ممکن است سه آبجکت همگی String باشند:

```text
OBJ_STRING
OBJ_STRING
OBJ_STRING
```

اما Encoding آن‌ها متفاوت باشد:

```text
INT
EMBSTR
RAW
```

---

## 3. ptr

فیلدی که به داده واقعی اشاره می‌کند.

```c
void *ptr;
```

---

مثال:

```redis
SET name amir
```

```text
+----------------+
| redisObject    |
+----------------+
| ptr -----------+----+
+----------------+    |
                      |
                      ▼
                 +--------+
                 | "amir" |
                 +--------+
```

---

### ptr برای انواع مختلف

|Type|ptr اشاره می‌کند به|
|---|---|
|String|SDS|
|List|QuickList|
|Hash|Dict|
|Set|IntSet یا Dict|
|ZSet|SkipList|

---

## 4. refcount

تعداد ارجاع‌های فعال به آبجکت.

---

مثال:

```text
refcount = 1
```

یعنی فقط یک اشاره‌گر از این آبجکت استفاده می‌کند.

---

افزایش:

```c
incrRefCount(obj);
```

---

کاهش:

```c
decrRefCount(obj);
```

---

وقتی به صفر برسد:

```c
free(obj);
```

Redis حافظه را آزاد می‌کند.

---

## 5. lru

برای مدیریت Cache و Eviction استفاده می‌شود.

---

ردیس باید بداند:

```text
آخرین بار چه زمانی از این آبجکت استفاده شده؟
```

---

مثال:

```redis
GET user:1
```

پس از دسترسی، مقدار LRU بروزرسانی می‌شود.

---

اگر حافظه کم شود Redis می‌تواند:

```text
Least Recently Used
```

را حذف کند.

---

# 🧩 ساختار کامل یک robj

مثال:

```redis
SET age 25
```

در حافظه:

```text
                 redisObject
┌────────────────────────────────┐
│ type      = OBJ_STRING         │
│ encoding  = OBJ_ENCODING_INT   │
│ refcount  = 1                  │
│ lru       = 12345              │
│ ptr ------+                    │
└───────────|────────────────────┘
            |
            ▼
         +------+
         | 25   |
         +------+
```

---

# 🌳 معماری کلی Redis Object

```text
                    redisObject
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
        ▼                 ▼                 ▼

     String            List             Hash
        │                 │                 │
        ▼                 ▼                 ▼

      SDS           QuickList           Dict
```

---

# 🔥 مدل ذهنی بسیار مهم Redis

تقریباً همه چیز در Redis از سه لایه تشکیل شده است:

```text
┌──────────────────┐
│ Logical Type     │
└────────┬─────────┘
         ▼

┌──────────────────┐
│ Encoding         │
└────────┬─────────┘
         ▼

┌──────────────────┐
│ Real Structure   │
└──────────────────┘
```

---

## مثال 1

```redis
SET age 25
```

```text
Type
  │
  ▼
OBJ_STRING

Encoding
  │
  ▼
OBJ_ENCODING_INT

Real Data
  │
  ▼
long long = 25
```

---

## مثال 2

```redis
SADD users 1 2 3
```

```text
Type
  │
  ▼
OBJ_SET

Encoding
  │
  ▼
OBJ_ENCODING_INTSET

Real Data
  │
  ▼
intset structure
```
