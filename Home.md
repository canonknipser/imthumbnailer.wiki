# About ImageMagick Thumbnailer
ImageMagick Thumbnailer is a tool to create thumbnails for image attachments in the open source bulletin board software phpBB. It  can easily be installed using the extension system of phpBB.

## Why was this software created

In phpBB versions prior to 3.2.4, thumbnails for images could be created in two different ways:
1. as preferred method, using a external program called ImageMagick, which is very often preinstalled on most web servers
2. as a fallback method, using the php library GD, which is commonly part of a basis php installation

In phpBB version 3.2.4, the support for external called programs was dropped because of a critical vulnerability [as described in this article](https://www.phpbb.com/community/viewtopic.php?f=14&t=2492206). 
So, the only way to create image thumbnails remaining was using the GD library, but the generated thumbnail have a poorer quality and are lacking all meta informations (eg. exif data).

So I decided to create a extension which brings back the functionality using ImageMagick without opening the vulnerability again.



## Installation

Copy the extension to phpBB/ext/canonknipser/imthumbnailer

Go to "ACP" > "Customise" > "Extensions" and enable the "ImageMagick Thumbnailer" extension.

## License

[GPLv2](license.txt)

## recent Changes

please visit the [Changelog](CHANGELOG.md) for a complete list of Changes 

### 1.0.1

- Improved error handling
- validation issues fixed
- rotate thumbnails according to their exif information 

### 1.0.0

- Initial Version

[Frequently Asked Questions](FAQ)