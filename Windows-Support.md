My configuration : Windows 7 \ nodejs x64 

I installed below based on suggestions on information in [bcrypt-dependencies](https://github.com/ncb000gt/node.bcrypt.js/#dependencies) & [node-gyp-dependencies](https://github.com/TooTallNate/node-gyp#installation)

OpenSSL-Win64 \ Python 2.7.3 \ Windows 7 64-bit SDK \ Microsoft Visual Studio C++ 2012 for Windows Desktop

Still no luck.

Finally, [this](http://stackoverflow.com/a/10568427) worked for me

After building bcrypt from git, don't forget to do an `npm install`.

Thanks.