# Laravel Head

- [Giới thiệu](#introduction)
- [Cài đặt](#installation)
- [Quickstart](#quickstart)
- [Resolution Precedence](#resolution-precedence)
- [Định nghĩa Metadata](#defining-metadata)
    - [Defaults](#defaults)
    - [Route Metadata](#route-metadata)
    - [Runtime Metadata](#runtime-metadata)
    - [Error Pages](#error-pages)
- [Open Graph](#open-graph)
    - [X / Twitter Cards](#twitter-cards)
- [Theme Colors](#theme-colors)
- [Application Metadata và Icons](#app-metadata-and-icons)
- [Progressive Web Apps](#progressive-web-apps)
- [Performance và Discovery](#performance-and-discovery)
- [Custom Tags](#custom-tags)
- [Schemas](#schemas)
    - [Breadcrumbs](#breadcrumbs)
    - [FAQs](#faqs)
    - [Custom Schemas](#custom-schemas)
- [Rendering](#rendering)
    - [Blade](#blade)
    - [Livewire](#livewire)
    - [Inertia](#inertia)

<a name="introduction"></a>
## Giới thiệu

[Laravel Head](https://github.com/laravel/head) cung cấp một API dễ hiểu để quản lý element `<head>` của ứng dụng, bao gồm thẻ title và meta, metadata Open Graph, canonical URL, directive robots, performance hint, và dữ liệu có cấu trúc. Nó hoạt động với Blade, Livewire, và Inertia.

<a name="installation"></a>
## Cài đặt

Bạn có thể cài đặt Laravel Head bằng trình quản lý package Composer:

```shell
composer require laravel/head
```

<a name="quickstart"></a>
## Quickstart

Đăng ký giá trị mặc định cho toàn bộ trang web trong một service provider:

```php
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head
    ->title('Laravel', suffix: ' - Laravel')
    ->description('Build something great.'));
```

Thiết lập metadata dành riêng cho từng trang khi runtime:

```php
Head::title($post->title)
    ->description($post->description);
```

Render các thẻ đã được resolve trong layout của bạn:

```blade
<head>
    @head
</head>
```

<a name="resolution-precedence"></a>
## Resolution Precedence

Metadata của trang sẽ được resolve qua năm layer, và được liệt kê theo thứ tự ưu tiên từ thấp đến cao:

1. Page defaults
2. Route group metadata
3. Route metadata
4. Runtime metadata
5. Error metadata

Các tầng cao hơn sẽ được thay thế bởi các tầng thấp hơn theo từng field. Ví dụ, title ở mức runtime sẽ thay thế được cho title ở mức route và không thay thế description của route. Các phần tiếp theo sẽ mô tả cách thiết lập metadata ở từng layer. Để biết thêm thông tin về cách render metadata đã được resolve trong Blade, Livewire, và Inertia, hãy xem [Rendering](#rendering).

<a name="defining-metadata"></a>
## Định nghĩa Metadata

Laravel Head cho phép bạn định nghĩa metadata bằng cách sử dụng giá trị mặc định cho toàn bộ trang web, metadata của route, các lệnh gọi khi runtime, và các định nghĩa trang lỗi.

<a name="defaults"></a>
### Defaults

Đăng ký giá trị mặc định của trang trong một service provider:

```php
use Laravel\Head\Enums\OgType;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(function (HeadBuilder $head) {
    $head
        ->title('Laravel', suffix: ' - Laravel')
        ->description('Build something great.')
        ->canonical()
        ->og(siteName: 'Laravel', type: OgType::Website)
        ->searchableByRobots()
        ->preconnect('https://fonts.example.com');
});
```

Tầng default là tầng metadata có mức ưu độ tiên thấp nhất. Nếu không có route, runtime, hoặc error metadata nào thiết lập title, thì `Laravel` sẽ được render theo tầng default. Khi một tầng cao hơn thiết lập title cho trang, hậu tố sẽ được áp dụng, do đó `Head::title('About')` sẽ render thành `About - Laravel`. Truyền `exact: true` cho những title mà bạn muốn bỏ qua prefix hoặc hậu tố.

Gọi `Head::canonical()` sẽ render ra một thẻ html URL bằng cách sử dụng URL của request hiện tại. Để thiết lập một thẻ html URL, hãy truyền một chuỗi như `Head::canonical('/about')`. Mặc định thẻ html URL sẽ được chuyển thành `https`; truyền `forceHttps: false` để giữ nguyên dạng của request.

Lệnh robot có thể được truyền dưới dạng chuỗi raw string, theo dạng case của enum `RobotsRule`, hoặc theo dạng danh sách kết hợp của cả hai. Danh sách được render thành các lệnh cách nhau bằng một dấu phẩy, do đó `Head::robots([RobotsRule::NoIndex, RobotsRule::NoFollow])` sẽ render thành `noindex, nofollow`.

Để thuận tiện, phương thức `searchableByRobots` sẽ render `all`, trong khi phương thức `hiddenFromRobots` sẽ render `none`.

<a name="route-metadata"></a>
### Route Metadata

Bạn có thể định nghĩa metadata trực tiếp trên route, điều này đặc biệt hữu ích cho các trang nửa động nửa tĩnh có metadata đã biết trước.

<a name="routes-and-groups"></a>
#### Routes and Groups

```php
Route::view('/contact', 'contact')
    ->name('contact')
    ->withHead(
        title: 'Contact Us',
        description: 'Get in touch.',
    );
```

Metadata route có thể được dùng chung và áp dụng cho một group ở bất kỳ vị trí nào trong chuỗi:

```php
Route::withHead(robots: 'noindex, nofollow')
    ->prefix('admin')
    ->name('admin.')
    ->group(function () {
        Route::get('/dashboard', DashboardController::class)
            ->name('dashboard')
            ->withHead(title: 'Dashboard');
    });
```

Bạn cũng có thể định nghĩa metadata cho resource và singleton route:

```php
Route::resource('posts', PostController::class)->withHead(
    robots: 'index, follow',
);

Route::singleton('profile', ProfileController::class)->withHead(
    title: 'Your Profile',
);
```

Phương thức `withHead` sẽ lưu mảng thuần túy thông qua route metadata API gốc của Laravel. Điều này tương đương với việc gọi phương thức `metadata` với các thuộc tính được lồng dưới key `head`, nhờ đó metadata vẫn tương thích với các route đã được cache.

Các tên argument được giới hạn ở trong các thuộc tính route có sẵn của Laravel Head để các editor và công cụ phân tích trang có thể phát hiện ra các tên bị gõ sai. Các thuộc tính route được đăng ký bởi custom tag builder có thể được truyền qua `extensions`:

```php
Route::get('/article', ArticleController::class)->withHead(
    title: 'Article',
    extensions: ['readingTime' => 4],
);
```

<a name="supported-properties"></a>
#### Supported Properties

Các thuộc tính route được hỗ trợ sẽ cùng tên như các phương thức fluent builder:

| Category | Properties |
| --- | --- |
| Document | `title`, `description`, `canonical`, `robots` |
| Application metadata | `themeColor`, `applicationName`, `colorScheme`, `referrer`, `viewport`, `appleWebAppTitle`, `webAppCapable`, `appleWebAppStatusBarStyle` |
| Social | `og`, `ogImage`, `ogVideo`, `ogAudio`, `twitter`, `twitterImage` |
| Performance | `preload`, `prefetch`, `preconnect`, `dnsPrefetch` |
| Discovery | `alternates`, `feed`, `icon`, `favicon`, `appleTouchIcon`, `appleTouchStartupImage`, `maskIcon`, `manifest` |
| Structured data | `schema` |
| Custom tags | `meta`, `link` |

Các tên lồng nhau sẽ sử dụng cùng kiểu đặt tên là `camelCase` như fluent API, chẳng hạn như `forceHttps`, `siteName`, và `secureUrl`.

Các thuộc tính lặp lại, chẳng hạn như `ogImage`, `preload`, `feed`, `schema`, `icon`, và `appleTouchStartupImage`, sẽ chấp nhận một giá trị riêng hoặc một danh sách.

<a name="runtime-metadata"></a>
### Runtime Metadata

Khi một giá trị chưa được biết đến cho đến khi request tới, chẳng hạn như tiêu đề của một bài viết đang được xem, bạn có thể thiết lập nó khi runtime:

```php
use Laravel\Head\Facades\Head;

public function __invoke(Post $post): Response
{
    Head::title($post->title);

    // ...
}
```

Các lệnh call runtime sẽ được thực hiện thông qua facade `Head` và sẽ ghi đè lên route metadata đối với dữ liệu phụ thuộc vào request. Controller và action là những nơi phổ biến nhất để thực hiện các lệnh call này.

```php
use App\Models\Post;
use Laravel\Head\Facades\Head;

public function show(Post $post)
{
    Head::title($post->title)
        ->description($post->description);

    return view('posts.show', ['post' => $post]);
}
```

Nhiều lệnh call runtime sẽ được gộp lại theo thứ tự chúng chạy. Đối với các trường giá trị riêng lẻ như title, description, canonical URL, và directive robots, các lệnh call sau sẽ được ưu tiên hơn. Các trường lặp lại sẽ giữ lại nhiều mục, nhưng việc gọi lại cùng một key sẽ cập nhật mục trước đó. Đối với phương thức `ogImage`, URL chính là key:

```php
Head::ogImage('/images/cover.jpg', alt: 'Draft cover')
    ->ogImage('/images/gallery.jpg', alt: 'Gallery image')
    ->ogImage('/images/cover.jpg', alt: 'Final cover', width: 1200, height: 630);
```

```html
<meta property="og:image" content="/images/cover.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="Final cover">
<meta property="og:image" content="/images/gallery.jpg">
<meta property="og:image:alt" content="Gallery image">
```

Media Open Graph được kế thừa từ defaults của bạn và sẽ đóng vai trò như là fallback. Khi route, runtime, hoặc error metadata định nghĩa media riêng cùng loại, media mặc định sẽ bị thay thế thay vì được merge, do đó `og:image` của một trang sẽ được ưu tiên hơn hình ảnh mặc định của toàn trang web.

Bạn có thể định nghĩa metadata theo điều kiện một cách trực quan hơn bằng các phương thức `when` và `unless`:

```php
Head::title($post->title)
    ->when($post->isDraft(), fn ($head) => $head->hiddenFromRobots());
```

<a name="error-pages"></a>
### Error Pages

Thông thường, bạn nên đăng ký error metadata trong phương thức `boot` của class `AppServiceProvider` trong ứng dụng của bạn:

```php
use Laravel\Head\ErrorPages;
use Laravel\Head\Facades\Head;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Head::errors(function (ErrorPages $errors) {
        $errors->defaults(robots: 'noindex, follow');

        $errors->status(
            404,
            title: 'Page Not Found',
            description: 'The page you are looking for could not be found.',
        );
    });
}
```

Phương thức `defaults` và `status` cũng sẽ chấp nhận cùng một fluent builder callback được sử dụng bởi `Head::defaults()`:

```php
use Laravel\Head\ErrorPages;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::errors(function (ErrorPages $errors) {
    $errors->status(404, fn (HeadBuilder $head) => $head
        ->title('Page Not Found')
        ->description('The page you are looking for could not be found.'));
});
```

Khi một response được render cho một lỗi HTTP status, thì metadata đó sẽ được ưu tiên hơn tất cả các layer khác.

Laravel tự động tìm response status khi render một error view hoặc chạy một hook trong giai đoạn respone chẳng hạn như phương thức `handleExceptionsUsing()` của Inertia. Nếu bạn render một response lỗi trong một callback `$exceptions->render()`, hãy gọi `Head::status(404)` trước khi render để error metadata được áp dụng.

<a name="open-graph"></a>
## Open Graph

Bạn có thể thiết lập các thuộc tính Open Graph bằng phương thức `og`. Những Media lặp lại có thể được thêm bằng các phương thức cấp cao nhất, các phương thức này chấp nhận trực tiếp các tham số:

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\OgType;

Head::og(type: OgType::Article, title: $post->title)
    ->ogImage($post->hero_image_url)
    ->ogImage(
        $post->gallery_image_url,
        alt: $post->gallery_image_alt,
        width: 1200,
        height: 630,
        type: ImageType::Jpeg,
    );
```

Các phương thức `ogImage`, `ogVideo`, và `ogAudio` nhận vào một URL làm tham số đầu tiên, cùng với các tham số tùy chọn như `alt`, `width`, `height`, `type`, và `secureUrl` khi được Open Graph hỗ trợ.

Bạn có thể truyền các MIME type hình ảnh dưới dạng case của enum `ImageType` ở bất kỳ đâu API chấp nhận `type` hình ảnh, chẳng hạn như `ImageType::Svg`, `ImageType::Png`, `ImageType::Jpeg`, và `ImageType::Webp`.

> [!NOTE]
> `title` và `description` của document sẽ tự động điền vào các giá trị `og:title` và `og:description` bị thiếu.

Đối với một hình ảnh Open Graph không có thuộc tính nào khác, bạn có thể truyền tham số `image` vào phương thức `og`:

```php
Head::og(
    type: OgType::Website,
    title: $page->title,
    description: $page->description,
    image: $page->og_image_url,
);
```

Các lệnh gọi `og(image: ...)` và `ogImage(...)` đều ghi vào cùng một danh sách hình ảnh bên dưới, vì vậy bạn có thể sử dụng cách nào rõ nghĩa hơn tại vị trí gọi. Bạn có thể sử dụng phương thức [`meta`](#custom-tags) cho các extension mở rộng Open Graph như các thuộc tính product hoặc article.

<a name="twitter-cards"></a>
### X / Twitter Cards

Để render X / Twitter card từ cùng title, description, và image được sử dụng bởi Open Graph, hãy đăng ký `twitter()` trong defaults của bạn:

```php
use Laravel\Head\Enums\TwitterCard;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head->twitter(
    card: TwitterCard::SummaryWithLargeImage,
));
```

Sau đó thiết lập metadata ở cấp độ trang:

```php
Head::title('Introducing Laravel Head')
    ->description('A fluent API for Laravel document head metadata.')
    ->ogImage('https://example.com/social.jpg', alt: 'Introducing Laravel Head');
```

Thao tác này sẽ render các thẻ Twitter tương ứng:

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Introducing Laravel Head">
<meta name="twitter:description" content="A fluent API for Laravel document head metadata.">
<meta name="twitter:image" content="https://example.com/social.jpg">
<meta name="twitter:image:alt" content="Introducing Laravel Head">
```

Bạn có thể tùy chỉnh từng trang riêng với các giá trị Twitter khác nhau:

```php
Head::twitter(title: $post->social_title)
    ->twitterImage($post->social_image_url, alt: $post->title);
```

Route metadata chấp nhận `twitter` và `twitterImage`.

<a name="theme-colors"></a>
## Theme Colors

Bạn có thể thiết lập theme color trên toàn bộ ứng dụng, cho từng route, hoặc khi runtime:

```php
Head::themeColor('#0f172a');
```

Thao tác này sẽ render một thẻ `<meta name="theme-color">`. Đối với các theme color dành riêng cho media, bạn có thể sử dụng enum `Media`:

```php
use Laravel\Head\Enums\Media;

Head::themeColor('#ffffff', media: Media::Light)
    ->themeColor('#111827', media: Media::Dark);
```

Enum `Media` cũng chứa `Portrait` và `Landscape`. Tham số `media` cũng chấp nhận một chuỗi media query tùy chỉnh.

Route metadata hỗ trợ một theme color thông qua cùng key `camelCase`:

```php
Route::view('/dashboard', 'dashboard')->withHead(
    themeColor: '#0f172a',
);
```

<a name="app-metadata-and-icons"></a>
## Application Metadata và Icons

Laravel Head chứa các phương thức cho trình duyệt và application metadata phổ biến:

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\Media;

Head::applicationName('Laravel')
    ->colorScheme('light dark')
    ->referrer('strict-origin-when-cross-origin')
    ->viewport('width=device-width, initial-scale=1')
    ->appleWebAppTitle('Laravel')
    ->webAppCapable()
    ->appleWebAppStatusBarStyle('black')
    ->favicon('/favicon.svg', type: ImageType::Svg)
    ->icon('/favicon-32x32.png', type: ImageType::Png, sizes: '32x32')
    ->appleTouchIcon('/apple-touch-icon.png', sizes: '180x180')
    ->appleTouchStartupImage('/launch.png', media: Media::Portrait)
    ->maskIcon('/safari-pinned-tab.svg', color: '#111827')
    ->manifest('/site.webmanifest');
```

Phương thức `favicon` là một alias của phương thức `icon` và chấp nhận cùng các tham số `type`, `sizes`, và `media`.

Route metadata sử dụng cùng các tên này:

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\Media;

Route::view('/dashboard', 'dashboard')->withHead(
    applicationName: 'Laravel',
    colorScheme: 'light dark',
    appleWebAppTitle: 'Laravel',
    webAppCapable: true,
    appleWebAppStatusBarStyle: 'black',
    favicon: [
        ['href' => '/favicon.svg', 'type' => ImageType::Svg],
        ['href' => '/favicon-32x32.png', 'type' => ImageType::Png, 'sizes' => '32x32'],
    ],
    appleTouchIcon: ['href' => '/apple-touch-icon.png', 'sizes' => '180x180'],
    appleTouchStartupImage: ['href' => '/launch.png', 'media' => Media::Portrait],
    manifest: '/site.webmanifest',
);
```

<a name="progressive-web-apps"></a>
## Progressive Web Apps

Phương thức `pwa` cấu hình các thẻ `<head>` phổ biến cần thiết cho một ứng dụng web có thể cài đặt (installable web app):

```php
Head::pwa(
    name: 'Laravel',
    manifest: '/site.webmanifest',
    themeColor: '#0f172a',
    appleTouchIcon: '/apple-touch-icon.png',
    appleWebAppStatusBarStyle: 'black',
);
```

Thao tác này sẽ render tên ứng dụng, link web application manifest, và standalone metadata cho iOS. Nếu được cung cấp, theme color, style cho status bar của Apple, và Apple touch icon cũng sẽ được render. Việc tạo web application manifest và đăng ký service worker vẫn là trách nhiệm của ứng dụng của bạn.

Bạn có thể sử dụng phương thức `pwa` trong defaults hoặc runtime metadata. Route metadata hỗ trợ các thuộc tính riêng như đã hiển thị ở trên.

<a name="performance-and-discovery"></a>
## Performance và Discovery

Laravel Head sẽ render các performance hint, pagination link, ngôn ngữ, và feed discovery:

```php
Head::preload(asset('fonts/inter.woff2'), as: 'font', crossorigin: true)
    ->prefetch(asset('images/next.webp'))
    ->preconnect('https://cdn.example.com')
    ->dnsPrefetch('https://analytics.example.com')
    ->paginate($posts)
    ->alternates([
        'en' => 'https://example.com/en/about',
        'fr' => 'https://example.com/fr/about',
        'x-default' => 'https://example.com/about',
    ])
    ->feed('/feed', title: 'Laravel RSS')
    ->feed('/feed.atom', type: 'atom', title: 'Laravel Atom');
```

Đối với các asset local, `preloadAsset()` và `prefetchAsset()` sẽ resolve URL thông qua helper `asset()` và tự động phát hiện thuộc tính `as` từ phần extension của file. Preload font sẽ tự động bao gồm `crossorigin`, điều mà đặc tả preload yêu cầu ngay cả đối với các font cùng domain:

```php
Head::preloadAsset('fonts/inter.woff2')
    ->prefetchAsset('images/next.webp');
```

```html
<link rel="preload" href="https://example.com/fonts/inter.woff2" as="font" crossorigin>
<link rel="prefetch" href="https://example.com/images/next.webp" as="image">
```

Bạn có thể truyền `as` một cách rõ ràng để ghi đè việc tự động phát hiện. Phương thức `preloadAsset` sẽ đưa ra một exception khi thuộc tính `as` không thể được phát hiện từ phần mở rộng vì trình duyệt bỏ qua các preload không có thuộc tính này; phương thức `prefetchAsset` sẽ chỉ đơn giản là bỏ qua nó.

<a name="custom-tags"></a>
## Custom Tags

Đối với các thẻ không có phương thức chuyên dụng, hãy sử dụng `meta()` và `link()`:

```php
Head::meta('format-detection', 'telephone=no')
    ->meta('article:author', $post->author->name)
    ->link('search', '/opensearch.xml', [
        'type' => 'application/opensearchdescription+xml',
        'title' => 'Laravel Search',
    ])
    ->link('me', 'https://social.example.com/@laravel');
```

Bạn có thể thêm một media query trên thẻ meta khi trình duyệt chỉ nên áp dụng thẻ đó trong các điều kiện khớp:

```php
use Laravel\Head\Enums\Media;

Head::meta('theme-color', '#ffffff', media: Media::Light)
    ->meta('theme-color', '#111827', media: Media::Dark);
```

Phương thức `meta` sử dụng thuộc tính `name` cho các thẻ meta thông thường. Đối với các key thường sử dụng thuộc tính `property`, chẳng hạn như Open Graph (`og:`) hoặc article metadata (`article:`), phương thức sẽ tự động chuyển đổi:

```php
Head::meta('description', 'About Laravel')
    ->meta('og:title', 'About Laravel');
```

```html
<meta name="description" content="About Laravel">
<meta property="og:title" content="About Laravel">
```

Bạn có thể truyền `property: true` hoặc `property: false` để chọn một trong hai thuộc tính.

<a name="schemas"></a>
## Schemas

Các schema builder có tích hợp sẵn các loại JSON-LD phổ biến:

```php
use Laravel\Head\Enums\OfferAvailability;
use Laravel\Head\Facades\Schema;

Head::schema(
    Schema::product()
        ->name($product->name)
        ->offers(
            Schema::offer()
                ->price($product->price)
                ->currency('USD')
                ->availability(OfferAvailability::InStock)
        )
);
```

Các factory method được tích hợp sẵn là `article`, `blogPosting`, `product`, `offer`, `brand`, `breadcrumbs`, `faq`, `organization`, `person`, `webPage`, và `webSite`. Các factory method không xác định sẽ tạo một schema object chung chung, vì vậy bạn vẫn có thể biểu diễn các kiểu schema.org tùy chỉnh.

Khi dữ liệu JSON-LD schema không hợp lệ, Laravel Head sẽ đưa ra exception trong môi trường non-production và ghi cảnh báo log trong môi trường production.

<a name="breadcrumbs"></a>
### Breadcrumbs

Các mục Breadcrumb có thể được thêm từng mục một hoặc hàng loạt. Các vị trí được gán tự động theo thứ tự các mục được thêm vào:

```php
Head::schema(
    Schema::breadcrumbs()->items([
        'Home' => route('home'),
        'Shop' => route('shop.index'),
        'Shoes' => route('shop.category', 'shoes'),
    ])
);
```

Bạn có thể sử dụng phương thức `item` để nối thêm một mục breadcrumb đơn lẻ:

```php
Schema::breadcrumbs()
    ->item('Home', route('home'))
    ->item('Shop', route('shop.index'));
```

<a name="faqs"></a>
### FAQs

Các mục FAQ tuân theo cùng một mô hình. Bạn có thể thêm chúng từng mục một bằng phương thức `question` hoặc hàng loạt bằng phương thức `questions`:

```php
Head::schema(
    Schema::faq()->questions([
        'What is Laravel Head?' => 'A fluent API for managing the document head.',
        'Is it free?' => 'Yes, it is open source.',
    ])
);
```

<a name="custom-schemas"></a>
### Custom Schemas

Bạn có thể đăng ký các schema type tùy chỉnh:

```php
use DateTimeInterface;
use Laravel\Head\Facades\Schema;
use Laravel\Head\Schema\SchemaObject;
use Laravel\Head\SchemaType;

#[SchemaType('JobPosting')]
class JobPosting extends SchemaObject
{
    public function title(string $title): static
    {
        return $this->set('title', $title);
    }

    public function datePosted(DateTimeInterface|string $date): static
    {
        return $this->date('datePosted', $date);
    }
}

Schema::register(JobPosting::class);

Head::schema(
    Schema::jobPosting()
        ->title('Senior Laravel Developer')
        ->datePosted(now())
);
```

<a name="rendering"></a>
## Rendering

Laravel Head sẽ resolve các page metadata thành các thẻ cho response hiện tại. Cách các thẻ này được render tùy thuộc vào application stack của bạn.

HTML renderer cung cấp năng lượng cho lệnh `@head` và các phần tử đã được render mà Laravel Head chia sẻ với Inertia thông qua prop `head`. Array renderer cung cấp năng lượng cho `Head::toArray()` cho các ứng dụng cần metadata đã được resolve dưới dạng dữ liệu có cấu trúc.

<a name="blade"></a>
### Blade

Render các thẻ đã tích lũy trong `<head>` của layout của bạn bằng directive `@head`:

```blade
<head>
    <meta charset="utf-8">
    @head
</head>
```

Lệnh `@head` render một cách đồng bộ, vì vậy bạn nên định nghĩa page metadata trước khi layout được render.

<a name="livewire"></a>
### Livewire

Ứng dụng Livewire sử dụng cùng một lệnh `@head` trong document layout của chúng:

```blade
<head>
    @head
</head>

<body>
    {{ $slot }}

    @livewireScripts
</body>
```

Không cần cấu hình riêng cho Livewire. Metadata của Laravel Head được resolve theo từng request, và resolver có phạm vi theo request. Do đó, mỗi lượt truy cập `wire:navigate` sẽ lấy một document mới có output `@head` phản ánh metadata của route đích. Các trang được truy cập bằng `wire:navigate` sẽ nhận được route, runtime, và error metadata thích hợp mà không cần code head ở cấp component.

<a name="inertia"></a>
### Inertia

Sử dụng cùng một directive `@head` trong root template Inertia của bạn, cùng với các component riêng của Inertia:

```blade
<html>
<head>
    <meta charset="utf-8">
    @head

    @viteReactRefresh
    @vite(['resources/css/app.css', 'resources/js/app.tsx'])
    <x-inertia::head />
</head>
<body>
    <x-inertia::app />
</body>
</html>
```

Khi Inertia được cài đặt, Laravel Head sẽ tự động chia sẻ head do trang quản lý dưới dạng một mảng các chuỗi phần tử đã được render dưới prop `head` trên mọi page object:

```json
{
    "props": {
        "head": [
            "<title data-inertia=\"title\">Dashboard - Laravel</title>",
            "<meta data-inertia=\"description\" name=\"description\" content=\"Your application overview.\">"
        ]
    }
}
```

Bật tùy chọn `serverHead` của Inertia ở bất kỳ nơi nào ứng dụng của bạn gọi `createInertiaApp()`. Tùy chọn này có sẵn trong Inertia 3.5 trở lên:

```js
createInertiaApp({
    // ...
    serverHead: true,
});
```

Mỗi phần tử do trang quản lý có một key `data-inertia`. Lệnh `@head` render document ban đầu, sau đó Inertia sẽ tiếp nhận các phần tử đó và giữ chúng đồng bộ trong các lượt truy cập thông thường, [instant visits](https://inertiajs.com/docs/v3/the-basics/instant-visits), và điều hướng tới hoặc lui. Các phần tử này tồn tại trong HTML response ban đầu, vì vậy các crawler và bot preview link có thể đọc chúng mà không cần phải chạy JavaScript. Không cần component `<Head>` ở phía client.

Điều này hoạt động dù có hoặc không có [server-side rendering (SSR)](https://inertiajs.com/docs/v3/advanced/server-side-rendering). Nếu ứng dụng của bạn có một entry point SSR riêng biệt, hãy bật `serverHead` ở đó nữa. Laravel Head tự động bỏ trùng lặp các phần tử do trang quản lý giữa `@head` và `<x-inertia::head />`, bất kể thứ tự của chúng, trong khi vẫn giữ nguyên các phần tử head khác do JavaScript SSR tạo ra.

> [!NOTE]
> Khi thêm Laravel Head vào một ứng dụng Inertia hiện có, hãy xóa bất kỳ title callback nào ra khỏi `resources/js/app.tsx` và `resources/js/ssr.tsx` để Laravel Head có thể quản lý document title cuối cùng, và chuyển các thẻ được quản lý bởi [component `<Head>`](https://inertiajs.com/docs/v3/the-basics/title-and-meta) của Inertia vào Laravel Head để cả hai không bao giờ định nghĩa cùng một phần tử.

Prop `head` được bỏ qua khỏi các response partial reload, do đó Inertia giữ lại head của trang đầy đủ gần nhất. Tương tự, các lượt truy cập tức thì (instant visits) sẽ giữ lại head hiện tại cho đến khi response ở chế độ nền được trả về. Nếu ứng dụng của bạn đã sử dụng prop `head`, hãy đổi tên của nó trong một service provider:

```php
use Laravel\Head\Facades\Head;

public function boot(): void
{
    Head::inertia(prop: '_head');
}
```

Sau đó trỏ Inertia tới cùng prop đó với `serverHead: '_head'`.

<a name="static-inertia-tags"></a>
#### Static Inertia Tags

Hầu hết các thẻ nên nằm trong defaults, route metadata, hoặc runtime metadata để Laravel Head có thể resolve giá trị chính xác cho từng trang. Chỉ sử dụng Inertia globals cho các thẻ document được render trong HTML response đầu tiên và không bị thay đổi bởi Inertia trong suốt phần còn lại của session.

Đăng ký chúng trong một service provider với `Head::inertiaGlobals()`:

```php
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::inertiaGlobals(function (HeadBuilder $head) {
    $head
        ->viewport('width=device-width, initial-scale=1')
        ->colorScheme('light dark')
        ->icon('/favicon.svg', type: 'image/svg+xml')
        ->appleTouchIcon('/apple-touch-icon.png', sizes: '180x180')
        ->manifest('/site.webmanifest');
});
```

Inertia globals được loại khỏi prop `head`, được render mà không có các thuộc tính sở hữu `data-inertia`, và không bao giờ được cập nhật sau response đầu tiên. Những global này phù hợp cho các browser hint ổn định như viewport, color scheme, favicon, touch icon, và manifest. Nếu một thẻ mang tính riêng biệt cho từng trang, liên quan đến SEO, hoặc có thể bị ghi đè sau này, thay vào đó hãy set nó vào `defaults`, route metadata, hoặc runtime metadata.

Các ứng dụng cần metadata đã được resolve dưới dạng dữ liệu có cấu trúc thay vì các thẻ đã được render có thể gọi `Head::toArray()`. Dữ liệu được trả về bao gồm title, giá trị Open Graph, JSON-LD schema, và các metadata đã được resolve khác.
