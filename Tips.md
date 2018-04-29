Better formating for PS3 scripts
----

By @Norgus.

```
sed -n '27271,27625p' HigurashiPS3-Script.txt | sed '/^$/ d' | sed -e 's/^\(.*\)rv/\n\1/' | sed -r -e 's:[a-z|]*(.[0-9]+/[0-9]+/[0-9a-z]+):\n\1:g' sed -e 's:\.:\t:' | sed -e 's:^r::'
```

Explained:

```
# print range of lines
sed -n '27271,27625p'

# remove empty lines
sed '/^$/ d'

# put character name on own line
sed -e 's/^\(.*\)rv/\n\1/'

# get rid of crap before audio paths and use new line
sed -r -e 's:[a-z|]*(.[0-9]+/[0-9]+/[0-9a-z]+):\n\1:g'

# replace periods (only appear after file paths) with tabs
sed -e 's:\.:\t:' 

# get rid of leading "r" characters
sed -e 's:^r::'
```