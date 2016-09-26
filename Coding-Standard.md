## Name Space 
### Use ```PascalCase```  
* Name space’s name is the same as folder’s name  
* Every class must be included in a name space !  

## Class 
### Use ```PascalCase```

## Member Block
### Use ```PascalCase``` / ```camelCase``` / ```ALL_CAPITAL```  
* Group order:  
  1. // public
  2. // protected
  3. …(function)
  4. // private  
* Naming:  
 * public/protected - use ```PascalCase```
 * private - use ```camelCase```
 * readonly(enum/const/static readonly) - use ```ALL_CAPITAL_LETTER```

## Function Block
### Use ```PascalCase``` / ```[ _ ]camelCase```
* Group order
 1. // Unity’s function
 2. // My Function
* Naming:  
 * use ```PascalCase```
* Argument - use ```camelCase```
* Local variable - use ```_camelCase``` (underscore + camelCase)
* Principle of logic
 * Do Not Use [ do while ]
 * Do Not Overwrite [ the function or member already in mono-behavior ]
 * Base on this book - The art of readable code  

## Comment
* Principle
 * Comment the important codes only
* Normally  
```
// Explain the logic
 ```
* FIXME: - Something is weird but it works(Waiting for fixing)  
```
// FIXME: programmer’s name     
// Explain the problem
```
* TODO: - Waitting for finishing( It will be done)  
```
// TODO: programmer’s name
// Explain the task will be done
```

## Indent = 2 spaces
[Policy file](https://drive.google.com/file/d/0B-0NruyAI6SKVk42Y0w3emczMEU/view?usp=sharing)

## Sample code
```C#
using UnityEngine;
using System.Collections;

namespace FolderName
{
  public class CodingStyleSample : MonoBehaviour
  {   
    /// public
    // for something
    public int PublicNormal;
    public int PublicNormalA{ get; set; }
    public int PublicNormalB{ get; private set; }
    public int PublicNormalC 
    {
      get{ return privateNormal; } 
      private set 
      {
        // some completed algorithm
        var _localVal = Mathf.Abs (value);
        privateNormal = _localVal;
      }
    }
    
    // for something
    public static int PublicStatic;
    
    // for something
    public static readonly int PUB_CAN_NOT_BE_CHANGE_A;
    public const int PUB_CAN_NOT_BE_CHANGE_B = 10;
    
    // for someting
    public enum PUB_ENUM { ONE, TWO, THREE };
    
    // protected
    // for something
    protected int ProtectedNormal;
    protected int ProtectedNormalA{ get; set; }
    protected int ProtectedNormalB{ get { return privateNormal; } private set { privateNormal = value; } }
    
    // Unity Function
    // do init parameter
    void Start ()
    {
      // TODO: zhang-yang
      // init all of members
    }
    
    // do normal update
    void Update ()
    {
      // FIXME: zhang-yang
      // move about 5 pixels to right along axis of x
    }
    
    // My Function
    // do test
    public void MyFunctionPublic (int paramA)
    {
      // do some test
      this.enabled = false;
      int _localVarible = -10;
      this.PublicNormalC = _localVarible;
    }
    
    // do sth else
    void MyFunctionPrivate ()
    {
      
    }
    
    // private
    // for something
    [HideInInspector]
    [SerializeField]
    int privateNormal;
    
    // for something
    static int privateStatic;
    static readonly int PRV_CAN_NOT_BE_CHANGE_A;
    const int PRV_CAN_NOT_BE_CHANGE_B = 10;
    enum PRV_ENUM { ONE, TWO, THREE };
  }
}
```