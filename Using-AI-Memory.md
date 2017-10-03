AI memory allows you to store some information between the graph nodes and The AI agent.

The AI memory stores every element as object type that means that you can store on the memory almost every data type.

### Adding Elements to memory 

Add element to memory list:

-- image here -- 

Modify the content: 

-- image here -- 

**Using code:**
 
```csharp
using MoonBehavior;
using UnityEngine;
 
public class ExampleClass : MonoBehavior 
{
    public MoonAI ai;
     
    void Start()
    {
        ai.Memory.SetItem("Label" , value);
    }
}
```

### Removing elements
To removing elements in the inspector it's just clicking on the (-) buttun and it will remove the selected item.

**Using Code:**
 
```csharp
using MoonBehavior;
using UnityEngine;

public class ExampleClass : MonoBehavior 
{
    public MoonAI ai;
 
    void Start()
    {
        ai.Memory.Remove("Label");
    }
}
```
**Get value from Memory**

Simple item:

```csharp
using MoonBehavior;
using UnityEngine;
 
public class ExampleClass : MonoBehavior 
{
    public MoonAI ai;
 
    void Start()
    {
        float a =  ai.Memory.GetValue<float>("Label");
    }
}
```

MemoryItem:
Allows support of constant values and Diferent types of data (NOTE: it doesn't support array.) as single data 
type that gets value automatically.

code:
```csharp
using UnityEngine;
using MoonBehavior.Memory;
using MoonBehavior;

public class ExampleScript : MonoBehaviour
{

    public MemoryItem Item = new MemoryItem(MemoryItem.ItemType.FLOAT);

    public MoonAI ai; 

    private void Start()
    {
        float b = Item.GetValue<float>(ai);
    }
}
```




