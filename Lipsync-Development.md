This is a currently rough draft of how I ported Lipsync from Onikakushi to Himatsubushi.  Hopefully it's a good reference point for other modifications though.

Credit to p-chang for the original work on this.  I worked on bug fixes and polishing.

Supporting code files can be found here https://a.pomfe.co/wznik.7z

```
-- Game system components --
Add Layer.MODDrawLayer
Add SceneController.MODDrawBustshot
Add MODSceneController	
Add MODTextureController
Add MODSystem

-- Scripting layer --
Add these enum values to BurikoOperations
	ModDrawCharacter
	ModDrawCharacterWithFiltering
	ModPlayVoiceLS
Add these to OperationHandler.FillParamValues:
	OperationHandler.paramLookup.Add("ModDrawCharacter", new OpType(BurikoOperations.ModDrawCharacter, "iissiiibiiiiiiiiib"));
	OperationHandler.paramLookup.Add("ModDrawCharacterWithFiltering", new OpType(BurikoOperations.ModDrawCharacterWithFiltering, "iisssiiibiiiiiiib"));
	OperationHandler.paramLookup.Add("ModPlayVoiceLS", new OpType(BurikoOperations.ModPlayVoiceLS, "iisib"));
Add command implementation
	Add MODLipSyncStart and MODDrawLipSync to SceneController
	Add ModPlayVoiceLS to AudioController
		*NOTE* Himatsubushi is distinct from the preceding arcs in that it has both AudioLayer and AudioLayerUnity, yet only uses AudioLayerUnity, so I chose to integrate that one instead.  Preceding arcs just had AudioLayer, to my knowledge.
	Add Operation* implementation methods for the above BurikoOperations values to BurikoScriptFile
		Probably in the process fix that dictioanry decompile error - replace it with a local variable
	Modify BurikoScriptFileExecuteOperation to hook up BurikoOperations values to their implementations	
		case BurikoOperations.ModDrawCharacter:
			return this.OperationMODDrawCharacter();
		case BurikoOperations.ModDrawCharacterWithFiltering:
			return this.OperationMODDrawCharacterWithFiltering();
		case BurikoOperations.ModPlayVoiceLS:
			return this.OperationMODPlayVoiceLS();
Modify existing script command implementations to accodommate lipsync
	Reset lipsync and associated state when scene changes
		Add this..		
			MOD.Scripts.Core.MODSystem.instance.modSceneController.MODLipSyncDisableAll();
			MOD.Scripts.Core.MODSystem.instance.modTextureController.Initialize();
		To the following methods...
			OperationDrawScene
			OperationDrawSceneWithMask
			OperationChangeScene
			OperationFadeScene
			OperationFadeSceneWithMask
		*NOTE* Previously only MODLipSyncDisableAll was called for the following methods, but probably should have included modTextureController.Initialize too, so I chose to include both for consistency.  Should be harmless or beneficial. (no action here)
			OperationChangeScene
			OperationFadeScene
			OperationFadeSceneWithMask
	Interrupt lipsync when sprites enter or exit
		Add before IsSkipping check ....
			MODSystem.instance.modSceneController.MODLipSyncDisableCurrentLayer(<SOME LOCAL VARIABLE>);
		The following ...
			OperationDrawBustshot,
			OperationFadeBustshot,
			OperationDrawBustshotWithFiltering
			OperationDrawSprite
			OperationDrawSpriteWithFiltering
			OperationFadeSprite
			OperationFadeSpriteWithFiltering
		*NOTE* that <SOME LOCAL VARIABLE> is because you never know what the decompiler is going to spit out for local variables; it might be intact as "layer", or it might be "num" or whatever else.  The variable should always be the one that represents the layer number, however, and to my knowledge was always the first parameter in the command.
		
--- Integrate GLipSync flag ---
Forgot GLipSync global flag
	BurikoMemory
		Add this variable reference		
			this.variableReference.Add("GLipSync", 74);
		Set global flag
			this.SetGlobalFlag("GLipSync", 1);
	StateNormal
		Add InputHandler keybinding to toggle GLipSync
		Add `7 : Lip-Sync\n` to instructions
		Add `"\nLip-Sync = " + array2[5] + ` (the target assembly may use commas as a string.concat call instead of plus signs)
		
--- Fix sprite toggling with lipsync ---
Add method ModTextureController.ToggleArtStyle
Replace these lines...
	AssetManager.Instance.UseNewArt = !AssetManager.Instance.UseNewArt;
	BurikoMemory.Instance.SetGlobalFlag("GArtStyle", (!AssetManager.Instance.UseNewArt) ? 0 : 1);
With this line...
	MODSystem.instance.modTextureController.ToggleArtStyle();
In these methods
	StateNormal.InputHandler
	SwitchButton.Click
```