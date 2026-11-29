## Deref trait

In the previous exercise you didn’t have to do much, did you?

Changing

```rust
impl Ticket {
    pub fn title(&self) -> &String {
        &self.title
    }
}
```
to
```rust
impl Ticket {
    pub fn title(&self) -> &str {
        &self.title
    }
}
```
was all you needed to do to get the code to compile and the tests to pass. Some alarm bells should be ringing in your head though.
It shouldn’t work, but it does

Let’s review the facts:
`self.title` is a `String`
`&self.title` is, therefore, a `&String`
The output of the (modified) title method is `&str`

You would expect a compiler error, wouldn’t you? Expected `&String`, found `&str` or something similar. Instead, it just works. Why?

> چرا اینجا باید انتظار خطا میداشتیم؟ چون ساختمان داده‌ی `&str` با `&String` فرق داره.
> وقتی میگیم `&String` یعنی فقط یک پوینتر که داره اشاره میکنه به آدرس یک پوینتر دیگه که کنارش length و capacity هم داره که با هم همه دارن یک جای مشخص در heap را مشخص می‌کنند.
> وقتی میگیم `&str` یعنی یک پوینتر + length. پوینتر **مستقیم** به اولِ بایت‌های متن اشاره می‌کند (روی heap، در باینری یا هر جای دیگر) و هیچ پوینتر واسطه‌ای در کار نیست. بخشِ length هم میگه چند بایت باید بخونه و بره جلو.
> پس این دوتا ساختمان داده با هم فرق دارند و interchangeable نیستند. پس چرا ارور نداریم!؟

`&String`:
```bash
     --------------------------------------
     |                                    |         
+----v----+--------+----------+      +----|----+
| pointer | length | capacity |      | pointer |
|    |    |   5    |    5     |      |         |
+----|----+--------+----------+      +---------+
     |        s                          &s 
     |       
     v       
   +---+---+---+---+---+
   | H | e | l | l | o |
   +---+---+---+---+---+
```
`&str`:
```bash
                    s                              slice
      +---------+--------+----------+      +---------+--------+
Stack | pointer | length | capacity |      | pointer | length |
      |    |    |   5    |    5     |      |    |    |   4    |
      +----|----+--------+----------+      +----|----+--------+
           |        s                           |  
           |                                    |
           v                                    | 
         +---+---+---+---+---+                  |
Heap:    | H | e | l | l | o |                  |
         +---+---+---+---+---+                  |
               ^                                |
               |                                |
               +--------------------------------+
```


## Deref
The `Deref` trait is the mechanism behind the language feature known as deref coercion.
The trait is defined in the standard library, in the `std::ops` module:

```rust
// I've slightly simplified the definition for now.
// We'll see the full definition later on.
pub trait Deref {
    type Target;
    
    fn deref(&self) -> &Self::Target;
}
```

`type Target` is an **associated type**.
**It’s a placeholder for a concrete type that must be specified when the trait is implemented**.

## Deref coercion

**By implementing `Deref<Target = U>` for a type `T` you’re telling the compiler that `&T` and `&U` are somewhat interchangeable**.

> دقت کن که داره میگه رفرنس‌هایی که به تایپ‌ها داده میشه تقریبا interchangeable هستند 
>
> **یک نگاهِ ساده:** وقتی `&String` داری، به جای اینکه هر بار بگه «برو فلان پوینتر را بخوان، length و capacity را نگاه کن و داده را روی heap پیدا کن»، می‌تونی این‌طوری نگاه کنی که «آدرسِ داده روی heap را همراه با length مستقیم بهت میدم، خودت مستقیم برو سراغ داده».
>
> کاری که `deref` روی `String` انجام می‌دهد دقیقاً همین است:
>
> 1. **خواندنِ `String`:** پوینتر و length را از خودِ `String` برمی‌دارد.
> 2. **ساختنِ `&str` جدید:** یک fat pointer تازه می‌سازد، یعنی `[ ptr | len ]`. در این مرحله capacity کنار گذاشته می‌شود، چون `&str` به آن نیازی ندارد.
>
> ```text
> قبل:   &String: [ ptr ] ──► String [ ptr | len: 5 | cap: 8 ] ──► H e l l o
>                                      │       │
>                                      ▼       ▼
> بعد:   &str:              [ ptr | len: 5 ] ─────────────────────► H e l l o
> ```
>
> دو نکته‌ی کوچک:
>
> - **یک مقدارِ جدید ساخته می‌شود.** کامپایلر همان `&String` را «جورِ دیگری نگاه» نمی‌کند، بلکه یک مقدارِ تازه‌ی ۱۶ بایتی می‌سازد. این کار خیلی ارزان است، چون فقط دو عدد کپی می‌شوند و خودِ متن کپی نمی‌شود.
> - **عبور از `String` فقط یک بار است.** همان لحظه‌ی تبدیل، یک بار از `String` رد می‌شود. بعد از آن هر بار که داده را بخوانی، مستقیم به heap می‌روی.
>
> برای همین در جمله‌ی کتاب کلمه‌ی «تقریباً» (somewhat) آمده: `&String` و `&str` یکی نیستند، ولی کامپایلر می‌تواند با `deref` اولی را به دومی تبدیل کند.

In particular, you get the following behavior:

- References to `T` are implicitly converted into references to U (i.e. `&T` becomes `&U`)
> این یعنی `&T` و `&U` را میشه به جای هم استفاده کرد.
>
> **اصلاح:** این تبدیل **یک‌طرفه** است. هر جا که `&U` لازم باشه میشه `&T` داد، ولی برعکسش نه. تازه این فقط وقتی کار می‌کنه که `T` تریت `Deref<Target = U>` را پیاده کرده باشه.
>
> مثلاً `String` تریت `Deref<Target = str>` را پیاده کرده:
>
> ```rust
> fn print_str(s: &str) { println!("{s}"); }
> fn print_string(s: &String) { println!("{s}"); }
>
> let owned = String::from("Hi");
> let slice: &str = "Hello";
>
> print_str(&owned);     // ✅ &String → &str  (deref coercion)
> print_string(slice);   // ❌ خطا: &str به &String تبدیل نمیشه
> ```

- You can call on `&T` all the methods defined on `U` that take &self as input.
> این یعنی اگر یک رفرنس به یک instance از تایپِ T داشته باشی، اون وقت میتونی تمام متدهایی که روی تایپِ U تعریف شده‌اند را رویش صدا بزنی
>
> **نکته:** این فقط برای متدهایی است که `&self` می‌گیرند. برای متدهای `&mut self` نوع `T` باید `DerefMut` را هم پیاده کرده باشه.
>
> ```rust
> use std::ops::Deref;
>
> struct Name {
>     inner: String,
> }
>
> impl Deref for Name {
>     type Target = String;
>
>     fn deref(&self) -> &String {
>         &self.inner
>     }
> }
>
> fn main() {
>     let n = Name { inner: String::from("Ali") };
>
>     println!("{}", n.len());          // متدِ String روی Name ✅
>     println!("{}", n.to_uppercase()); // متدِ str روی Name ✅  (Name → String → str)
> }
> ```
>
> در خط آخر کامپایلر دو بار پشت سر هم deref می‌کند: اول از `Name` به `String` و بعد از `String` به `str`. برای همین متدهای `str` هم روی `Name` کار می‌کنند.

There is one more thing around the **dereference operator**, *, but we don’t need it yet (see std’s docs if you’re curious).
String implements Deref

String implements Deref with Target = str:

```rust
impl Deref for String {
    type Target = str;
    
    fn deref(&self) -> &str {
        // [...]
    }
}
```

Thanks to this implementation and deref coercion, a `&String` is automatically converted into a `&str` when needed.

> **سؤال:** آیا میشه نوشت `impl Deref<Target = str> for String`؟
>
> نه. در خودِ `impl` نوعِ `Target` را **داخل بدنه** تعیین می‌کنی (`type Target = str;`)، مثل کدِ بالا. اگر آن شکل را بنویسی، کامپایلر خطا می‌دهد:
>
> ```text
> error[E0229]: associated item constraints are not allowed here
> ```
>
> عبارتِ `Deref<Target = str>` برای **اشاره کردن** به «تایپی که `Deref` را با `Target = str` پیاده کرده» است. از آن در محدودیت‌ها (trait bound) استفاده می‌کنند، نه در خودِ `impl`:
>
> ```rust
> use std::ops::Deref;
>
> // هر T که deref شدنش str بدهد
> fn print_len<T: Deref<Target = str>>(s: T) {
>     println!("{}", s.len());
> }
>
> print_len(String::from("Hello"));     // ✅ String → str
> print_len(Box::<str>::from("Hi"));    // ✅ Box<str> → str
> ```
>
> | جایگاه | نوشتار |
> |---|---|
> | پیاده‌سازی (تعریف کردن) | `impl Deref for String { type Target = str; ... }` |
> | محدودیت (توصیف کردن) | `T: Deref<Target = str>` |
>
> پس جمله‌ی «`String` تریت `Deref<Target = str>` را پیاده کرده» یعنی `String` تریت `Deref` را پیاده کرده و در آن `Target` را `str` گذاشته. این فقط یک شکلِ کوتاه برای حرف زدن درباره‌ی آن است، نه نوشتارِ خودِ `impl`.
Don’t abuse deref coercion

Deref coercion is a powerful feature, but it can lead to confusion.
Automatically converting types can make the code harder to read and understand. If a method with the same name is defined on both T and U, which one will be called?


## Deep Dive


### `deref` is what runs when you write `*`

`*` is the **dereference operator**. The `Deref` trait lets your own type decide what `*` does.

```rust
use std::ops::Deref;

struct MyBox<T>(T);

impl<T> Deref for MyBox<T> {
    type Target = T;

    fn deref(&self) -> &T {
        &self.0
    }
}

let x = MyBox(5);
assert_eq!(*x, 5);
```

`MyBox` is not a reference, so `*x` only compiles because `MyBox` implements `Deref`.
The compiler rewrites it for you:

```rust
*x                    // what you write
*(x.deref())          // what the compiler runs
```

So `*x` is two steps:

1. Call `x.deref()`, which gives a `&T`.
2. Apply the plain, built-in `*` on that `&T` to get to the `T`.

### Why does `deref` return a reference and not the value?

If `deref` returned `T` directly, it would have to **move** the value out of `self`.
After one `*x`, the inner value would be gone.

Returning `&T` only borrows it. That is why the compiler still needs the extra `*` in step 2.

### `*` on a plain reference

For `&T` and `&mut T`, `*` is built into the language. No method is called.

```rust
let r = &5;
assert_eq!(*r, 5);   // built-in dereference
```

| You write `*x` and `x` is...          | What happens                    |
|---------------------------------------|---------------------------------|
| a reference (`&T`, `&mut T`)          | Built-in dereference            |
| a type that implements `Deref`        | `*(x.deref())`                  |
| anything else                         | Compile error                   |

### Writing through `*` needs `DerefMut`

`Deref` only gives a shared reference, so it is read-only.
To assign through `*`, the type must also implement `DerefMut`:

```rust
use std::ops::DerefMut;

impl<T> DerefMut for MyBox<T> {
    fn deref_mut(&mut self) -> &mut T {
        &mut self.0
    }
}

let mut y = MyBox(5);
*y = 10;              // runs *(y.deref_mut()) = 10
```

`DerefMut` has no `type Target` of its own. It reuses the one from `Deref`.

### How this connects to deref coercion

Deref coercion is the compiler calling `deref` for you, **without you writing `*`**.
It does this when a reference has the wrong type but `deref` can fix it, and it repeats as many times as needed.

```rust
fn greet(name: &str) {
    println!("Hello, {name}");
}

let name = MyBox(String::from("Rust"));

greet(&name);                    // with deref coercion
greet(name.deref().deref());     // what the compiler does
```

`&MyBox<String>` becomes `&String` (first `deref`), which becomes `&str` (second `deref`).

### You cannot move out through `*`

`*x` goes through a shared reference, so you can read or copy the value, but not take ownership of it:

```rust
let name = MyBox(String::from("Rust"));
let s: String = *name;   // error[E0507]: cannot move out of dereference of `MyBox<String>`
let s: &String = &*name; // fine: borrow it instead
```

It worked with `MyBox(5)` above because `i32` is `Copy`.
`Box<T>` is the one exception: it is special in the compiler, and `*my_box` can move the value out.
