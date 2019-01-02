# About ImageMagick Thumbnailer
ImageMagick Thumbnailer is a tool to create thumbnails for image attachments in the open source bulletin board software phpBB. It  can easily be installed using the extension system of phpBB.

## Why was this software created

In phpBB versions prior to 3.2.4, Thumbnails could be created in two different ways:
1. using the php library GD, which is commonly part of a basis php installation
2. using a external program called ImageMagick, which is also very often preinstalled on most web servers



## Features

- Uses the php library IMagick instead of the command line version of ImageMagick
- You can control the image quality of the generated thumbnail via acp setting page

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