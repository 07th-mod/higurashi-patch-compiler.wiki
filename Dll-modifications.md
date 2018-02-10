## Getting Started
dnSpy is the tool used to modify the Assembly-CSharp.dll.  You can download it here: https://github.com/0xd4d/dnSpy

Start dnSpy. Ensure that the supporting DLLs (such as UnityEngine.dll) are present in the same folder as Assembly-CSharp.dll, then drag Assembly-CSharp.dll to the Assembly Explorer section to open the dll for modification.  You can navigate though the entire project and drill down to a particular file or down to the individual functions in the file, and look at its code.

File->Save Module will recompile the dll with all your latest changes.  When you add a new class or function to the code, it won't be available for use right away.  You have to recompile the dll to get those changes to be visible, so be sure to recompile often. (even if you try calling your new function from within the same class, it won't work without a recompile).

You may need to change some settings or else certain classes will fail to compile. Here are the settings I used (they may not be the best ones!):

![dnspy settings](https://i.imgur.com/jc5FpGT.png)

## Making changes
Changes need to be made one file at a time, and the updated code needs to be able to compile or you won't be able to save it.  That seems obvious enough, except that there are a bunch of classes in the code that won't compile even before you make any changes.  Hopefully the file you need to change isn't one of them, but if it is I have some tips farther down.

To modify an existing class / function, right-click on it and select Edit Class or Edit Method.  It opens a code editor.  Try clicking the compile button right away to see if the code will compile before wasting any time making changes.  Unless you absolutely need to modify the entire class (adding a new class-scope variable, adding a new function), try to modify just the function, because it's far more likely to compile.

**NOTE:** If you haven't made any changes yet and things are shown in red/stuff doesn't compile, likely the supporting dlls (like UnityEngine.dll) are not present in the same folder as Assembly-CSharp.dll. You can either move the Assembly-CSharp.dll to the game folder, or copy the dlls from the game folder into the same folder as the Assembly-CSharp.dll.

To add a new function... you're in for some shit. Edit Method will give you a compilation error if you try to change the function signature (return type, parameters, or any other modifiers like static) so you have to have all that specified correctly when you first create the function.  Right-click the file and select Create Method.  Give it a name in the top left.  If you want to give it a return type other than void, go to the Signature tab and click the Return Type button, click Clear to remove the void type, click Type to open the list of possible types, and then select your type from the list.  There's a handy search box if you know the name of your variable type.  If you're looking for float, you actually have to search for "single" to find it, of course.  If you want to give your function parameters, go to the Signature tab and click Type.  Select your parameter type the same way you did for return type and click ok, then click Add to actually add it.  Repeat as necessary.  Once that's all sorted out, click ok.  It'll create your new function with the external keyword, which makes it useless.  Right-click your new function and select Edit Method Body, then set Body Type to IL and click ok, which should remove the extern keyword.  After all of that, you can finally right-click your function and do Edit Method to edit it.  Whew.

Adding a new class is actually easier than adding a function.  Right-click Assembly-CSharp.dll and select Add Class.  Just type in the code for your class.  It'll figure out the file name based on your namespace and class name.

## The code I want to modify doesn't compile, now what?
Any code using a get_something() or set_something() method won't compile, but you can easily fix this by changing it to access it by the property instead of the getter/setter.  So, something.get_width() becomes something.width and something.set_width(10) becomes something.width=10.

Make sure your code has all the appropriate using directives at the top.  If you add a using command that is never actually used, it'll get removed when you save.  So you have to add code that calls it before you add the using directive.

If your code uses the "this" keyword, dnSpy can't handle that.  A super convoluted workaround if to replace "this" with "null" and save it like that, then right-click the line with the "this" keyword and Edit IL Instructions. In there, change the highlighted ldnull OpCode to ldarg.0.  It'll turn back into "this" once you hit ok.