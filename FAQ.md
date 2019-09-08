# <a name="top"></a> Frequently asked questions

* [Why is the translation for language xx not included?](#faq-01)
* [Where do I find translations for my language?](#faq-02)
* [I found a bug or want a new feature. What should I do?](#faq-03)
* [How do I install IMagick library?](#faq-04)
  * [Installing Webhost Manager and CPanel](#faq-04a)

[Goto top](#top)


## <a name="faq-01"></a> Why is the translation for language [xx] not included?
I decided not to include other languages than **en** (british english) and **de** (german - casual and formal variant **de-x-sie**) into this extension.
Those two languages are included because
* **en** is required by the validation policy of phpBB
* **de** (together with the formal variant **de-x-sie**) is my mother language and therefore I don't need a translator 

Other languages will not be included. This is mainly because I can't provide support for those translations by myself, and having them in the main package means I have to wait with submitting a new release to cdb until all translators have finished their work or drop languages again when they are not translated in a reasonable time after finishing the release candidate. 

See also [the translation support topic at phpBB.com](https://www.phpbb.com/customise/db/extension/imagemagick_thumbnailer/support/topic/198661)

[Goto top](#top)
## <a name="faq-02"></a> Where do I find translations for my language?
[Look here for a list of current translations](https://www.phpbb.com/customise/db/extension/imagemagick_thumbnailer/support/topic/198661).

If your language is currently unsupported, feel free to translate the languages files found in "language/en" to your designated language and attach them to a topic in the [Support forum of ImageMagick Thumbnailer](https://www.phpbb.com/customise/db/extension/imagemagick_thumbnailer/support). Please create a new topic for every language to make it easier to identify the appropriate translation for other users.
 
See also [the translation support topic at phpBB.com](https://www.phpbb.com/customise/db/extension/imagemagick_thumbnailer/support/topic/198661)

[Goto top](#top)
## <a name="faq-03"></a> I found a bug or want a new feature. What should I do?
Please report any bug or feature request in the [issue tracker at github](https://github.com/canonknipser/imthumbnailer/issues) - it makes it easier to have them all at the same site. Before opening a new ticket, please check if there is already a ticket with the same issue.

If you have problems using the bug tracker at github, feel free to [open a topic in the support forum](https://www.phpbb.com/customise/db/extension/imagemagick_thumbnailer/support); I will open a bug tracker report for you.

[Goto top](#top)
## <a name="faq-04"></a> How do I install IMagick library?
The php ImageMagick library should be installed together with other php libraries by your host. If the installation of ImageMagick Thumbnailer is denied because of the missing ImageMagick library, you need to contact your host and ask him to install that library for your account.
As this library only provides a interface to the ImageMagick program, ImageMagick also needs to be installed on your server (which should be standard nowadays with common hosting plans).

If you host the server by your own, you should be able to install the library by using [pecl as described here](http://php.net/manual/en/imagick.installation.php). If you are not able to install this extension, please don't ask me how to do, because I'm not a server setup specialist.

### <a name="faq-04a"></a> Installing ImageMagick using Webhost Mangager and CPanel
If your host offers Webhost Manager and CPanel, you may find [this instruction](https://www.phpbb.com/customise/db/extension/imagemagick_thumbnailer/support/topic/207476) useful

Thanks to [thecoalman](url=https://www.phpbb.com/community/memberlist.php?mode=viewprofile&u=156933) for this instructions

[Goto top](#top)
