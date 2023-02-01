With Debuggable Editors, you can make use of the `[ShowInInspector]` attribute to expose properties and methods at runtime in the Inspector.

`[ShowInInspector]` does the opposite to the built-in [`[HideInInspector]`](https://docs.unity3d.com/ScriptReference/HideInInspector.html) attribute, except the latter is for fields while the former is for properties and methods.

An example of usage is shown below:

```
public class SampleObject : MonoBehaviour {
    [ShowInInspector] public int IntValue => 5;

    [ShowInInspector]
    public IEnumerable<string> ListOfStrings => new[] { "This", "is", "a", "list", "of", "strings" };

    [ShowInInspector] public void Echo(string input = "Hello") => Debug.Log(input);

    [ShowInInspector] public int AddOne(int input) => input + 1;
}	
```