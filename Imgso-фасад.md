## Методы

**Imgso::url( $url, $width, $height, $params )<br/>Imgso::url( $url, $params )**

Создайте URL-адрес с параметрами изображения.

##### Аргументы
- `$url`: URL исходного изображения.
- `$width`: ширина изображения. Если приоритет `null` находится на `$height`
- `$height`: Высота изображения. Если приоритет `null` находится на `$width`. Если обе `$width` и `$height` являются `null`, изображение не будет изменено.
- `$params`: массив [Imgso-фильтры] (Фильтры изображения). (Необязательный)
##### Возвращаемое значение
`(string)` URL-адрес, содержащий все параметры

--

#### `Image::make( $path, $params )`

Create an Image instance and apply the parameters

##### Return value
`(Imagine\Image\ImageInterface)` An Image instance from the Image library

--

#### `Image::serve( $url, $config )`

Create an Image instance and apply the parameters

##### Arguments
- `$url` : The url of an image containing parameters.
- `$config` : An array of serving configuration options

##### Return value
`(Illuminate\Http\Response)` A response object for the image

--

#### `Image::parse( $url )`

Parse an URL and get the original path of the image and the parameters.

##### Arguments
- `$url` : The url of an image containing parameters

##### Return value
`(array)` An array containing the original `path` of the image and manipulation `options`