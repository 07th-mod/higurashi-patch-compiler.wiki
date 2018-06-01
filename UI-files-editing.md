(written by @enumag)

To edit the UI files (sharedassets0.assets) you will need a program such as [AssetBundleExtractor](https://7daystodie.com/forums/showthread.php?22675-Unity-Assets-Bundle-Extractor) or UnityEx.

So far I only tried AssetBundleExtractor so I'll describe how to work with that.

To export a PNG, select the texture you want to export, click Plugins -> Export PNG.

For importing select the texture again, click Plugins > Edit. Here check Texture format and if it is RBG24 then change it to ARBG32 (this is necessary for transparent images to work correctly). The click the Load button (at the bottom right) and select the png file you want to use.

There are some gotchas you need to know about to work on these:

1. From Tata onwards you need to have `sharedassets0.assets.resS` next to `sharedassets0.assets` for the edits to work correctly. You also need to ship the resS file along with the assets file. The resS file is not always changed but not having it present while editing can lead to errors. (Note: Inochi told this to me but I was not able to confirm it.)
2. Windows and Mac are using different verions of the assets files so we need 2 variants for each chapter.
3. You cannot save to the same file you have opened.
4. Make sure to use the latest version from [this page](https://7daystodie.com/forums/showthread.php?22675-Unity-Assets-Bundle-Extractor). Older versions are known to not work with Meakashi.

Also some issues specific for certain chapters:

5. Arrow keys in TipsPrefab.png are swapped in Onikakushi.
6. MG version of Tatarigoroshi uses older engine and needs separate assets file. Combined with OS variants we need 4 versions of the assets and resS files for Tatarigoroshi.
7. TipsPrefab.png in Himatsubushi assets contains tip previews for Tatarigoroshi as well. Apparently some MG employee forgot to remove them when compiling Hima assets.
8. ChapterPreview.png for Meakashi has the lines swapped. You can't use the same file as for question arcs. Hopefully it will be consistent with the other answer arcs.
9. configbg.png is contained twice in the Meakashi assets file. Editing the first one has no effect in the game.
