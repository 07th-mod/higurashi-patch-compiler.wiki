This is a currently rough draft of how I ported Lipsync from Onikakushi to Himatsubushi.  Hopefully it's a good reference point for other modifications though.

Credit to p-chang for the original work on this.  I worked on bug fixes and polishing.

Supporting code files can be found here https://a.pomfe.co/scmlr.zip

```
-- Game system components --
Add Layer.MODDrawLayer
Add SceneController.MODDrawBustshot
Add MODSceneController	
Add MODTextureController
Add MODSystem

-- Scripting layer --
Add these enum values to BurikoOperations
	ModDrawCharacter,
	ModDrawCharacterWithFiltering,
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
		Probably in the process fix that dictionary decompile error - replace it with a local variable
	Modify BurikoScriptFile.ExecuteOperation to hook up BurikoOperations values to their implementations	
		case BurikoOperations.ModDrawCharacter:
			return this.OperationMODDrawCharacter();
		case BurikoOperations.ModDrawCharacterWithFiltering:
			return this.OperationMODDrawCharacterWithFiltering();
		case BurikoOperations.ModPlayVoiceLS:
			return this.OperationMODPlayVoiceLS();
Modify existing script command implementations to accodommate lipsync
	Reset lipsync and associated state when scene changes
		Add this after the IsSkipping check..		
			MOD.Scripts.Core.MODSystem.instance.modSceneController.MODLipSyncDisableAll();
			MOD.Scripts.Core.MODSystem.instance.modTextureController.Initialize();
		...To the following methods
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
		Add this after IsSkipping check ....
			MOD.Scripts.Core.MODSystem.instance.modSceneController.MODLipSyncDisableCurrentLayer(<SOME LOCAL VARIABLE>);
		...To the following
			OperationDrawBustshot
			OperationDrawBustshotWithFiltering
			OperationFadeBustshot
			OperationFadeBustshotWithFiltering
			OperationDrawSprite
			OperationDrawSpriteWithFiltering
			OperationFadeSprite
			OperationFadeSpriteWithFiltering
		*NOTE* that <SOME LOCAL VARIABLE> is because you never know what the decompiler is going to spit out for local variables; it might be intact as "layer", or it might be "num" or whatever else.  The variable should always be the one that represents the layer number, however, and to my knowledge was always the first parameter in the command.
		
--- Integrate GLipSync flag and fix sprite switching ---
BurikoMemory
	Add this variable reference		
		this.variableReference.Add("GLipSync", 74);
	Set global flag
		this.SetGlobalFlag("GLipSync", 1);
StateNormal.InputHandler
	Add lipsync toggle handler below the keycode.6 || keycode.alpha6 handler block
MainUIController.OnGUI()
	Add `7 : Lip-Sync\n` to instructions
	Add `"\nLip-Sync = " + array2[5] + ` (the target assembly may use commas as a string.concat call instead of plus signs)
	Add `, "GLipSync"` to the end of each of the two arrays that are initialized following these checks:
		if (BurikoMemory.Instance.GetGlobalFlag("GFlagMonitor").IntValue() == 1 | BurikoMemory.Instance.GetGlobalFlag("GFlagMonitor").IntValue() == 2)
			(this addition should follow "GAltVoicePriority" in the associated array)
		if (BurikoMemory.Instance.GetGlobalFlag("GFlagMonitor").IntValue() >= 3)
			(this addition should follow "GMOD_DEBUG_MODE" in the associated array)
Replace these lines...
	AssetManager.Instance.UseNewArt = !AssetManager.Instance.UseNewArt;
	BurikoMemory.Instance.SetGlobalFlag("GArtStyle", (!AssetManager.Instance.UseNewArt) ? 0 : 1);
...With this line...
	MODSystem.instance.modTextureController.ToggleArtStyle();
...In these methods
	StateNormal.InputHandler
	SwitchButton.Click
```