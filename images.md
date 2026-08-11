# Image Manipulation

- [Introduction](#introduction)
- [Installation](#installation)
    - [Configuration](#configuration)
- [Reading Images](#reading-images)
    - [Uploaded Files](#uploaded-files)
    - [Storage Files](#storage-files)
    - [Other Sources](#other-sources)
- [Manipulating Images](#manipulating-images)
    - [Resizing Images](#resizing-images)
    - [Other Transformations](#other-transformations)
- [Encoding Images](#encoding-images)
- [Storing Images](#storing-images)
- [Inspecting Images](#inspecting-images)
- [Image Drivers](#image-drivers)
    - [Custom Image Drivers](#custom-image-drivers)
    - [Custom Transformations](#custom-transformations)

<a name="introduction"></a>
## Introduction

Laravel cung cấp một API xử lý hình ảnh linh hoạt cho phép bạn thay đổi kích thước, cắt, mã hóa và lưu trữ hình ảnh bằng các quy ước rõ ràng tương tự như trên toàn bộ framework. Các tính năng hình ảnh của Laravel được hỗ trợ bởi [Intervention Image](https://image.intervention.io/) và hỗ trợ cả hai PHP extension GD và Imagick.

Image API rất hữu ích khi làm việc với các file được upload, các file được lưu trên [filesystem disk](/docs/{{version}}/filesystem) của Laravel, các file local, các remote URL, hoặc dữ liệu byte raw hình ảnh:

```php
use Illuminate\Support\Facades\Image;

$path = Image::fromStorage('avatars/photo.jpg', 'public')
    ->cover(400, 400)
    ->toWebp()
    ->quality(80)
    ->storePublicly('avatars', 'public');
```

> [!WARNING]
> Việc xử lý hình ảnh có thể tiêu tốn nhiều CPU và bộ nhớ. Hãy cân nhắc thực hiện các tác vụ xử lý hình ảnh lớn trong một [queued job](/docs/{{version}}/queues) thay vì thực hiện trực tiếp trong HTTP request nhận file upload.

<a name="installation"></a>
## Installation

Trước khi sử dụng các tính năng xử lý hình ảnh của Laravel, hãy cài đặt package Intervention Image thông qua Composer:

```shell
composer require intervention/image:^4.0
```

Bạn cũng nên đảm bảo môi trường PHP của bạn đã cài đặt extension GD hoặc Imagick, tùy thuộc vào driver mà ứng dụng của bạn sẽ sử dụng.

<a name="configuration"></a>
### Configuration

File cấu hình hình ảnh của Laravel nằm tại `config/images.php`. Nếu ứng dụng của bạn chưa có file cấu hình `images`, bạn có thể publish nó bằng câu lệnh Artisan `config:publish`:

```shell
php artisan config:publish images
```

File cấu hình hình ảnh cho phép bạn chỉ định image driver mặc định của ứng dụng. Bạn cũng có thể chỉ định driver mặc định bằng biến môi trường `IMAGE_DRIVER`. Các driver được hỗ trợ là `gd` và `imagick`:

```ini
IMAGE_DRIVER=imagick
```

<a name="reading-images"></a>
## Reading Images

Facade `Image` cung cấp nhiều phương thức để đọc hình ảnh từ các nguồn phổ biến. Nội dung hình ảnh được lazy load, vì vậy nguồn thường sẽ không được đọc cho đến khi hình ảnh được xử lý hoặc dữ liệu byte của nó được yêu cầu.

<a name="uploaded-files"></a>
### Uploaded Files

Bạn có thể lấy một hình ảnh được upload từ request gửi đến bằng phương thức `image`. Phương thức này trả về một instance `Illuminate\Image\Image` cho file đã được upload, hoặc `null` nếu file không tồn tại:

```php
use Illuminate\Http\Request;

Route::post('/avatar', function (Request $request) {
    $request->validate(['avatar' => ['required', 'image']]);

    $path = $request->image('avatar')
        ->cover(400, 400)
        ->toWebp()
        ->storePublicly('avatars', 'public');

    // ...
});
```

Ngoài ra, bạn có thể tạo một image instance từ một instance `Illuminate\Http\UploadedFile` bằng phương thức `fromUpload`:

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromUpload($request->file('avatar'));
```

Khi một hình ảnh được tạo từ file upload, bạn có thể lấy file upload gốc bằng phương thức `file`:

```php
$file = $image->file();
```

<a name="storage-files"></a>
### Storage Files

Bạn có thể tạo một image instance từ một file được lưu trên một trong các [filesystem disk](/docs/{{version}}/filesystem) của ứng dụng bằng phương thức `fromStorage`. Tham số đầu tiên là đường dẫn đến file, còn tham số thứ hai là tên disk:

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromStorage('avatars/photo.jpg', disk: 'public');
```

Bạn cũng có thể tạo trực tiếp các image instance từ một filesystem disk instance bằng phương thức `image`:

```php
use Illuminate\Support\Facades\Storage;

$image = Storage::disk('public')->image('avatars/photo.jpg');
```

<a name="other-sources"></a>
### Other Sources

Facade `Image` cũng chứa các phương thức để tạo image instance từ dữ liệu byte raw, đường dẫn file local, remote URL, và chuỗi đã mã hóa Base64:

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromBytes($contents);
$image = Image::fromBase64($base64);
$image = Image::fromPath(storage_path('app/avatars/photo.jpg'));
$image = Image::fromUrl('https://example.com/photo.jpg');
```

<a name="manipulating-images"></a>
## Manipulating Images

Các image instance là không thay đổi. Mỗi phương thức xử lý trả về một image instance mới với phép biến đổi được nối thêm vào processing pipeline của nó, cho phép nối thêm các phương thức một cách mượt mà:

```php
$image = $request->image('avatar')
    ->orient()
    ->cover(400, 400)
    ->sharpen(10);
```

Các phép biến đổi được xử lý theo đúng thứ tự chúng được thêm vào image pipeline và hình ảnh chỉ được mã hóa một lần ở bước cuối cùng.

<a name="resizing-images"></a>
### Resizing Images

Phương thức `resize` thay đổi kích thước hình ảnh theo kích thước đã cho. Bạn có thể cung cấp cả chiều rộng và chiều cao, hoặc chỉ cung cấp một chiều bằng tên tham số:

```php
$image = $image->resize(800, 600);
$image = $image->resize(width: 800);
$image = $image->resize(height: 600);
```

Phương thức `scale` thu nhỏ hình ảnh theo đúng tỷ lệ sao cho vừa với kích thước đã cho. Phương thức này sẽ không bao giờ phóng to kích thước của hình ảnh:

```php
$image = $image->scale(800, 600);
$image = $image->scale(width: 800);
$image = $image->scale(height: 600);
```

Phương thức `cover` thay đổi kích thước và cắt hình ảnh để lấp đầy hoàn toàn kích thước đã cho:

```php
$image = $image->cover(400, 400);
```

Phương thức `contain` thay đổi kích thước hình ảnh để vừa khít trong kích thước đã cho mà vẫn giữ nguyên toàn bộ hình ảnh. Nếu cần thiết, khoảng trống sẽ được lấp đầy bằng màu nền tùy chọn:

```php
$image = $image->contain(400, 400);
$image = $image->contain(400, 400, '#ffffff');
$image = $image->contain(400, 400, 'dominant');
```

Bạn có thể chỉ định `dominant` làm màu nền để lấp đầy khoảng trống bằng màu chủ đạo của hình ảnh.

Bạn có thể cắt hình ảnh bằng phương thức `crop`. Hai tham số đầu tiên là chiều rộng và chiều cao mong muốn, còn tham số thứ ba và thứ tư tùy chọn chỉ định tọa độ `x` và `y` của vùng cắt:

```php
$image = $image->crop(300, 200);
$image = $image->crop(300, 200, x: 50, y: 25);
```

<a name="other-transformations"></a>
### Other Transformations

Laravel cũng cung cấp nhiều phương thức biến đổi hình ảnh bổ sung khác:

```php
$image = $image->orient();
$image = $image->rotate(90);
$image = $image->rotate(90, '#ffffff');
$image = $image->rotate(90, 'dominant');
$image = $image->blur(5);
$image = $image->grayscale();
$image = $image->sharpen(10);
$image = $image->flipVertically();
$image = $image->flipHorizontally();
```

Phương thức `orient` xoay hình ảnh theo dữ liệu hướng EXIF của nó. Phương thức `rotate` xoay hình ảnh theo chiều kim đồng hồ một góc đã cho và chấp nhận màu nền tùy chọn. Các phương thức `blur` và `sharpen` chấp nhận giá trị từ `0` đến `100`.

<a name="conditional-transformations"></a>
#### Conditional Transformations

Các image instance hỗ trợ trait `Conditionable` của Laravel, cho phép bạn áp dụng các phép biến đổi có điều kiện bằng phương thức `when` và `unless`:

```php
$image = $request->image('avatar')
    ->when($request->boolean('crop'), fn ($image) => $image->cover(400, 400))
    ->unless($request->boolean('preserve_format'), fn ($image) => $image->toWebp());
```

<a name="encoding-images"></a>
## Encoding Images

Mặc định, hình ảnh sau khi xử lý sẽ được mã hóa theo định dạng gốc của chúng. Tuy nhiên, bạn có thể chuyển đổi hình ảnh sang một định dạng được hỗ trợ khác trước khi lấy ra hoặc lưu trữ:

```php
$image = $image->toWebp();
$image = $image->toJpg();
$image = $image->toJpeg();
$image = $image->toPng();
$image = $image->toGif();
$image = $image->toAvif();
$image = $image->toBmp();
```

Bạn có thể sử dụng phương thức `quality` để thiết lập chất lượng đầu ra. Giá trị chất lượng sẽ được giới hạn trong khoảng từ `1` đến `100`:

```php
$image = $image->toWebp()->quality(80);
```

Phương thức `optimize` là một cách viết tắt tiện lợi để chuyển đổi hình ảnh sang một định dạng cho trước và thiết lập chất lượng cho nó. Mặc định, hình ảnh được tối ưu dưới dạng ảnh WebP với chất lượng `70`:

```php
$image = $image->optimize();

$image = $image->optimize(format: 'jpg', quality: 85);
```

Bạn có thể lấy nội dung hình ảnh đã xử lý dưới dạng chuỗi byte, chuỗi mã hóa base64, hoặc data URI:

```php
$bytes = $image->toBytes();
$base64 = $image->toBase64();
$dataUri = $image->toDataUri();
```

Một image instance cũng có thể được ép kiểu sang chuỗi để lấy dữ liệu byte đã xử lý:

```php
$bytes = (string) $image;
```

<a name="storing-images"></a>
## Storing Images

Phương thức `store` lưu trữ hình ảnh đã xử lý vào một trong các filesystem disk của ứng dụng. Tương tự như file upload, Laravel sẽ tạo một tên file duy nhất và trả về đường dẫn đã lưu. Tham số thứ hai có thể được dùng để chỉ định disk:

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->store(path: 'avatars');

$path = $request->image('avatar')
    ->cover(400, 400)
    ->store(path: 'avatars', disk: 's3');
```

Bạn có thể sử dụng phương thức `storeAs` để chỉ định tên file được lưu:

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->storeAs(path: 'avatars', name: 'avatar.jpg', disk: 'public');
```

Các phương thức `storePublicly` và `storePubliclyAs` lưu trữ hình ảnh với quyền hiển thị `public`:

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->storePublicly(path: 'avatars', disk: 'public');

$path = $request->image('avatar')
    ->cover(400, 400)
    ->storePubliclyAs(path: 'avatars', name: 'avatar.webp', disk: 'public');
```

Nếu không thể lưu trữ hình ảnh, các phương thức lưu trữ sẽ trả về `false`.

<a name="inspecting-images"></a>
## Inspecting Images

Bạn có thể lấy loại MIME, phần mở rộng, kích thước, chiều rộng, chiều cao, và màu chủ đạo của hình ảnh bằng các phương thức sau:

```php
$mimeType = $image->mimeType();
$extension = $image->extension();

[$width, $height] = $image->dimensions();
$width = $image->width();
$height = $image->height();

$dominantColor = $image->dominantColor();
```

Các phương thức này hoạt động trên hình ảnh đã xử lý. Ví dụ, gọi `width` sau `cover(400, 400)` sẽ trả về `400`.

<a name="image-drivers"></a>
## Image Drivers

<a name="custom-image-drivers"></a>
### Custom Image Drivers

Image manager của Laravel kế thừa từ class base `Illuminate\Support\Manager` của Laravel. Điều này có nghĩa là bạn có thể đăng ký các image driver tùy biến bằng phương thức `extend` có sẵn trên image manager và facade `Image`.

Các image driver tùy biến cần implement interface `Illuminate\Contracts\Image\Driver`. Phương thức `process` nhận vào nội dung hình ảnh gốc và `Illuminate\Image\ImagePipeline` theo thứ tự cần áp dụng cho hình ảnh, và phải trả về dữ liệu byte của hình ảnh đã xử lý:

```php
<?php

namespace App\Images;

use Illuminate\Contracts\Image\Driver;
use Illuminate\Image\ImagePipeline;

class VipsDriver implements Driver
{
    /**
     * Process the given image contents with the specified pipeline.
     */
    public function process(string $contents, ImagePipeline $pipeline): string
    {
        // Apply the pipeline's transformations and output options...

        return $contents;
    }

    /**
     * Register a transformation handler.
     */
    public function transformUsing(string $transformation, callable $callback): static
    {
        // Store the handler so it may be applied while processing the pipeline...

        return $this;
    }
}
```

> [!NOTE]
> Để hiểu rõ hơn cách triển khai một image driver tùy biến, bạn có thể tham khảo class `Illuminate\Image\Drivers\InterventionDriver` đã được tích hợp sẵn trong framework.

Sau khi đã triển khai driver tùy biến, bạn có thể đăng ký nó bằng phương thức `extend` của facade `Image`. Thông thường, việc này nên được thực hiện trong phương thức `boot` của một service provider:

```php
use App\Images\VipsDriver;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Image;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Image::extend('vips', function (Application $app) {
        return new VipsDriver;
    });
}
```

Sau khi đăng ký driver, bạn có thể sử dụng nó cho một hình ảnh cụ thể bằng phương thức `using`:

```php
$image = $request->image('avatar')
    ->using('vips')
    ->cover(400, 400);
```

Bạn cũng có thể cấu hình một driver tùy biến làm image driver mặc định của ứng dụng bằng tùy chọn `default` trong file cấu hình `config/images.php` hoặc biến môi trường `IMAGE_DRIVER`:

```ini
IMAGE_DRIVER=vips
```

<a name="custom-transformations"></a>
### Custom Transformations

Các ứng dụng và package có thể định nghĩa các phép biến đổi tùy chỉnh bằng cách tạo một class triển khai contract `Illuminate\Contracts\Image\Transformation`. Sau đó, các phép biến đổi tùy chỉnh có thể được thêm vào image pipeline bằng phương thức `transform`:

```php
<?php

namespace App\Images\Transformations;

use Illuminate\Contracts\Image\Transformation;

class Pixelate implements Transformation
{
    public function __construct(
        public readonly int $size,
    ) {
        //
    }
}
```

Tiếp theo, đăng ký một handler cho phép biến đổi và driver bằng phương thức `transformUsing` của facade `Image`. Thông thường, việc này nên được thực hiện trong phương thức `boot` của một service provider:

```php
use App\Images\Transformations\Pixelate;
use Illuminate\Support\Facades\Image;
use Intervention\Image\Interfaces\ImageInterface;

Image::transformUsing('gd', Pixelate::class, function (ImageInterface $image, Pixelate $transformation) {
    return $image->pixelate($transformation->size);
});
```

Sau khi handler cho phép biến đổi đã được đăng ký, bạn có thể áp dụng phép biến đổi đó cho một hình ảnh:

```php
use App\Images\Transformations\Pixelate;

$image = $request->image('avatar')
    ->transform(new Pixelate(12))
    ->store('avatars');
```
