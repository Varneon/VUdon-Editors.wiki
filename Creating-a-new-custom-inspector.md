## 1. Create a script you want to create a custom inspector for

```csharp
using UnityEngine;

namespace Varneon.Examples
{
    public class MyScript : MonoBehaviour
    {
        [SerializeField]
        private bool myBool;

        [SerializeField]
        private float myFloat = 7f;

        [SerializeField]
        private GameObject myGameObject;
    }
}
```

## 2. Create a new editor script which inherits from [`Varneon.VUdon.Editors.Editor.InspectorBase`](https://github.com/Varneon/VUdon-Editors/blob/main/Packages/com.varneon.vudon.editors/Editor/InspectorBase.cs)
### 2. 1 Implement the abstract properties
```csharp
using UnityEditor;
using Varneon.VUdon.Editors.Editor;

namespace Varneon.Examples
{
    [CustomEditor(typeof(MyScript))]
    public class MyScriptEditor : InspectorBase
    {
        // This is the preferences key for storing foldout states
        protected override string FoldoutPersistenceKey => "Varneon/Examples/MyScript/Editor/Foldouts";

        // You have to provide your own header, we will look at this next
        protected override InspectorHeader Header => throw new System.NotImplementedException();
    }
}
```

### 2. 2 Provide a new header for the inspector
2. 2) A) Utilize the provided [`InspectorHeaderBuilder`](https://github.com/Varneon/VUdon-Editors/blob/main/Packages/com.varneon.vudon.editors/Editor/InspectorHeaderBuilder.cs)
```csharp
        [SerializeField]
        private Texture2D headerIcon;

        // The toolkit provides an easy builder that you can utilize to build the header
        protected override InspectorHeader Header => new InspectorHeaderBuilder()
            .WithTitle("My Example Script")
            .WithDescription("This is how to make a new custom inspector")
            .WithURL("GitHub", "https://github.com/Varneon")
            .WithIcon(headerIcon)
            .Build();
```

2. 2) B) Create a new header manually by creating a new instance of [`InspectorHeader`](https://github.com/Varneon/VUdon-Editors/blob/main/Packages/com.varneon.vudon.editors/Editor/InspectorHeader.cs)
```csharp
        // You can also create the header object manually
        protected override InspectorHeader Header =>
            new InspectorHeader("My Example Script", "This is how to make a new custom inspector");
```

## Done!
You should now have a basic inspector that looks like this:

![image](https://user-images.githubusercontent.com/26690821/235869355-cf9a8934-c4ab-41c2-a61c-053f4d1ce5d8.png)