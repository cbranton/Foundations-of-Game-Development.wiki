# Software patterns

## Game management

### Static classes or variables

You use static methods all the time.
Input class as example

DontDestroyOnLoad function

Increment static var in Start.

```java
public sealed class Singleton
    {
    private static readonly Singleton instance = new Singleton();

    // Explicit static constructor to tell C# compiler
    // not to mark type as beforefieldinit
    static Singleton()
    {
    }

    private Singleton()
    {
    }

    public static Singleton Instance
    {
        get
        {
            return instance;
        }
    }
}
    ```

    ## Factories
    static createNPC(enum NPCType)

    ###
    https://csharpindepth.com/Articles/Singleton 
