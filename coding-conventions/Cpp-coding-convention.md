Descriptive names. If necessary, prefer long names over shortcuts.

- Class names: PascalCase
- Methods/Function names: PascalCase
- Local variables: camelCase
- Class fields: m_Name
- Static names: s_Name
- Global variables: g_Name
- Namespaces: PascalCase
- Constants: UPPERCASE_WITH_UNDERSCORES
- Macros: SAME_AS_ABOVE
- Enum names: PascalCase
- Constants in enums: UPPERCASE_WITH_UNDERSCORES

Braces: 
```C++
if (true)
{
// not java-like
}
```
Also, prefixing pointers with p, i. e. m_pWindow, or pObject.

Please avoid using auto as it can potentially make the code barely readable.

When in doubt, please refer to 
http://www.insomniacgames.com/core-coding-standard/