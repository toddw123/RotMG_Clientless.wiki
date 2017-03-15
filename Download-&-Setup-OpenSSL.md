# DOWNLOAD/SETUP OPENSSL

### What is OpenSSL?

To quote directly from openssl.org:
> OpenSSL is an open source project that provides a robust, commercial-grade, and full-featured toolkit for the Transport Layer Security (TLS) and Secure Sockets Layer (SSL) protocols. It is also a general-purpose cryptography library

For the purposes of this project, we are only relying on the cryptography portion of OpenSSL.

### What to download?

To keep this as easy as possible i recommend downloading the pre-compiled version of OpenSSL. If you want you are more then welcome to go download the raw source and attempt to compile OpenSSL, but i did not do this and dont recommend this unless you know what you are doing.

The site i recommend downloading from is [Shining Light Productions](https://slproweb.com/products/Win32OpenSSL.html).

If you go to that site you should see a few different options to download. 

First thing i can tell you, do NOT download 64bit. This project is setup for 32bit, so you only want a 32bit (Win32) download. 

Next thing to go over is the different options. When i originally downloaded OpenSSL i downloaded 1.0.2j. Currently, at the time of writing this, the site i linked no longer has 1.0.2j. You need to look over the description of each download and find the one that has "Recommended for software developers by the creators of OpenSSL" in it. Please note the fact that is say "for software developers". Some of the descriptions are similar but they read "for users". And again, make sure you only download the 32bit version.

So what one should i download? Currently, the download you want is [Win32 OpenSSL v1.0.2k](https://slproweb.com/download/Win32OpenSSL-1_0_2k.exe) (i will try to keep this updated as newer versions come out).

### Extract and Setup

Once your download has finished simply run it and follow the setup. It will most-likely ask to extract the files to "C:\OpenSSL-Win32", and i will continue under the assumption that you didnt change this.

Let the extraction complete and then go and open your "BuildMacros.props" file for editing. Now that you have OpenSSL downloaded and extracted you need to fill in the OpenSSL path variables to point to where you just extracted everything. If you extracted the files to the default location, you should be able to copy this exactly:

* `<OPENSSL_INCLUDE>C:\OpenSSL-Win32\include</OPENSSL_INCLUDE>`
* `<OPENSSL_LIB>C:\OpenSSL-Win32\lib\VC</OPENSSL_LIB>`

If you changed where OpenSSL extracted too, all you need to change in the above settings are "C:\OpenSSL-Win32\" to point to where you extracted it. Make sure the lib path has the extra "\VC" on it as well if you want to avoid any potential errors.

### Done!

Thats it! Pretty quick to get OpenSSL setup! 