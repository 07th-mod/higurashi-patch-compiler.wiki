Better formating for PS3 scripts
----

By @Norgus.

Whole script:
```
sed '/^$/ d' HigurashiPS3-Script.txt | sed -e 's/^\(.*\)rv/\n\1/' | sed -r -e 's:[a-z|]*(.[0-9]+/[0-9]+/[0-9a-z]+):\n\1:g' | sed -e 's:\.:\t:' | sed -e 's:^r::'
```

For a specific range of lines in the file:
```
sed -n '27271,27625p' HigurashiPS3-Script.txt  | sed '/^$/ d' | sed -e 's/^\(.*\)rv/\n\1/' | sed -r -e 's:[a-z|]*(.[0-9]+/[0-9]+/[0-9a-z]+):\n\1:g' | sed -e 's:\.:\t:' | sed -e 's:^r::'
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

Example output:

```
官僚
S13/00/551200017        「万事、私に任せてください。
S13/00/551200018        あなたがやりやすい候補者をこちらで探します。
S13/00/551200019        鷹野さんはその中から、組みやすいと思う相手を選べばいいということです」
これならば何の不安もない。
表向きの代表は私ではないが、研究の実質は私の手元に残る。
…もちろん私とて権威ではない。
研究の上で頼れるパートナーがいてくれればそれに越したことはないのだ。

官僚
S13/00/551200020        「この件、しばらく先方と私の方で調整します。
S13/00/551200021        もちろん、鷹野さんの満足の行く形で決着できるようにしますので、しばらく朗報を待ってください」
```