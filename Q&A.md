## Quick Q & A 

### Is this tool in production?
AssetBundleGraphTool is currently in experimental/prototype phase. However if you find the tool useful, please give a try and let us hear what you think.

### Which version of Unity should I use?
The tool is developed for 5.4 or higher.

### Can I mix this tool with current inspector-based asset bundle build settings?
Yes. AssetBundleGraphTool does not change any assetBundle settings of existing assets, so you can combine with current configuration. However, both ImportSetting and Modifier node may change asset configuration which may give you a side effects. Please use them with caution.

### Where is the example I can find?
Check out [example branch](https://github.com/unity3d-jp/AssetGraph/tree/example) for the example usage. The branch is also useful how it can be worked along with [AssetBundleManager](https://unity3d.com/jp/learn/tutorials/topics/scripting/assetbundles-and-assetbundle-manager). ([AssetStore](https://www.assetstore.unity3d.com/#!/content/45836)).

### Can I use this with AssetBundleManager found at Learn page?
Certainly! Check out [example branch](https://github.com/unity3d-jp/AssetGraph/tree/example) for the AssetBundleManager integration.

### Can I use this with command line?
You can create command line tool by selecting **Menu>Window>AssetBundleGraph>Create CUI Tool**. Tool will be generated under Assets/AssetBundleGraph/Editor/Generated/CUI. 

#### Target
After creating command line tool, you can build your asset bundle like this:

**Mac**
```
$> sh -e buildassetbundle.sh -target WebGL
```

**Windows**
```
 .\buildassetbundle.bat -target WebGL
```

To specify target, use **-target** argument with target name. Acceptable target name matches to [BuildTarget](https://docs.unity3d.com/ScriptReference/BuildTarget.html).


#### Graph
After creating command line tool, you can execute a graph like this:

**Mac**
```
$> sh -e buildassetbundle.sh -graph Assets\PipelineGraph.asset
```

**Windows**
```
 .\buildassetbundle.bat -graph Assets\PipelineGraph.asset
```

### When building asset bundles with AssetBundleGraphTool, Unity keep asking me if I want to save files. How can I turn this off?
You can turn it off from Preference Window by unchecking **"Verify Saving Assets"**.
