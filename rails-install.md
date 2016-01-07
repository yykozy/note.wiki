
## mac rails install
```
% XML2_INCLUDE=`find /Applications/Xcode.app -name libxml2 | fgrep '/MacOSX10'`
% sudo gem install nokogiri -- --use-system-libraries \
   --with-xml2-include=$XML2_INCLUDE
% sudo gem install rails --no-ri --no-rdoc -V
```

## RSense
```
% brew install rsense
:set ft:ruby

```

## ruby indent
http://easyramble.com/set-vim-indent-with-filetype.html