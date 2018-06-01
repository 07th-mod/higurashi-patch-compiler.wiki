This page describes major DLL modifications made to the game.  So far by no means a complete list.

# Lipsync

Nothing yet here as far as high-level documentation, but [this page](07th-mod/higurashi-patch-compiler/wiki/Lipsync-Development) details how to start from scratch and arrive at the final implementation.

# Movie Support

[Issue Thread](/07th-mod/higurashi-dlls/issues/3)

Here's a brief summary which can be elaborated later.  There was no support in-game for movies, so we had to code it all in ourselves aside from the actual video rendering and codecs

On the scripting layer, we added a command `ModPlayMovie(path)`, where `path` is the name of the movie located in `StreamingAssets/Movies`.

On the engine side, we needed a new state for movies.  This is called `StateMovie`.  Upon initializing, it detects the user's operating system and decides from there how to play the video.  Movies are rendered by hijacking the background layer and using that.  When entering StateMovie, the background layer is destroyed and replaced with a black screen.  Upon exiting the state, the background layer is reinitialized.  We had to add some accessors in `SceneController` to expose the internals that we wanted to get this to work; interestingly, we found that setting some of those variables to public alone caused a sprite animation (the Higurashi logo on the start menu) to become really fucked up, so we can only imagine it messed up a bunch of other things too, but who knows why.  So we added property accessors as needed that just forwarded to those fields.

The video rendering is done through `IMovieRenderer` implementations.  The implementations are `MonoBehaviour`s, meaning they are Unity `Component`s that can be enabled or disabled to loop an `Update()` function every frame.  The `IMovieRenderer` objects upon construction immediately start trying to load and play the video; the `IMovieRenderer` interface mostly is there for demanding the video to be stopped when the user tries to exit early and also to execute cleanup operations when the state exits.