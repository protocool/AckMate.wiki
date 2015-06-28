If you get a big blob of errors at the end of your search results talking about characters, Unicode, UTF-8, and other lovely things, do this:

1. `mate ~/Library/Application\ Support/TextMate/PlugIns/AckMate.tmplugin/Contents/Resources/ackmate_ack`
2. add this directly above `my $header = <$fh>;` on line 1560:
```perl
local $SIG{__WARN__} = sub {
  my $e = shift;
  App::Ack::warn( "$e\n  $filename\n\nYou probably want to either convert this file to utf-8, ignore it in ~/.ackrc, or delete it.\n\n" );
  return;
};
```
3. now you'll know which files are the problem files, and what to do about it. To ignore certain file types, put something like this in your **~/.ackrc** file:
```
--type-set=bin=.pdf
--nobin
```

This will only work if `--all` is not in your **~/.ackrc**.


If it didn't work for you add this:

    no warnings "utf8";

on line 2628 right after

    sub next_text {
