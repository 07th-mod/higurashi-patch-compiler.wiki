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


Similar formating to the above for PC scripts
----
for a given script file:
```
grep -P '(Output|ModPlayVoiceLS)' omake_04.txt | sed -r -e 's:^[^>]*>([^<]+)<.*:###\1:g' | sed -r -e 's:^\s*ModPlay.*"(.*)".*:\1\t:' | grep -v "^\s\+if" | sed -r -e 's:^.*"(.*)".*:\1:' | sed 's:###:\n:' | perl -p -e 's:\t\n:\t:' | sed -r -e 's:^ps./::'
```

Explained:
```
# get printed lines and voices
grep -P '(Output|ModPlayVoiceLS)'

# truncate name lines to just the Japanese name preceded by ###
sed -r -e 's:^[^>]*>([^<]+)<.*:###\1:g'

# trunkate voice lines to the path + a tab
sed -r -e 's:^\s*ModPlay.*"(.*)".*:\1\t:'

# get rid of empty conditional lines
grep -v "^\s\+if"

# keep only what's in quotes on lines containing quotes
sed -r -e 's:^.*"(.*)".*:\1:'

# replace ### with newline (newline above character name)
sed 's:###:\n:'

# bring spoken lines onto same line as voice path
perl -p -e 's:\t\n:\t:'

# remove ps2 / ps3 prefix from paths
sed -r -e 's:^ps./::'
```

Example output:
```
レナ
……ですが、ご存知の通り、劇中にはたくさんの謎が提示されています。
それらに挑もうとした時、…この作品は初めてゲームとなるのです。」

レナ
s20/02/440200346        「プレイヤーの皆さんには、この謎に満ちた物語を様々な角度から捉え、吟味する権利があります。

レナ
s20/02/440200347        …例えば、劇中に散りばめられた謎について、推理をし、それを発表して反響を得たりすることもまた、楽しいかと思います。」

レナ
s20/02/440200348        「いよいよ…、次回のシナリオから解答編。

レナ
『目明し編（仮称）』となります。

```