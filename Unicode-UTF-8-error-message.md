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
3. now you'll know which files are the problem files, and what to do about it.

@krikis wrote this about what to do with files when you figure out the problem files:
```I solved this problem as follows. I opened ackmate_ack in mate
mate /Users/samuel/Library/Application Support/TextMate/PlugIns/AckMate.tmplugin/Contents/Resources/ackmate_ack
and added this on line 1560
App::Ack::warn( "$filename" );
Then I did a search. At the end of the search output, all searched files are now listed and the ones followed by the error you mentioned are the ones that are not UTF8 encoded.

In my case it turned out these were .pdf files. By simply adding
--type-set=bin=.pdf
--nobin
to my ~/.ackrc file, the problem was solved.
```

