# Convention

## General

The C# coding convention has been described in detail
[here](http://www.dofactory.com/reference/csharp-coding-standards).

## Ambiguities resolved

This section will enlarge as doubts will appear.

Current convention:

* Private variables are started with underscore

# IDisposable

Please keep in mind, that resources have to be maintained appropriately, even
in presence of .NET's Garbage Collector. Proper implementation and using of
[IDisposable](https://msdn.microsoft.com/pl-pl/library/system.idisposable.aspx)
interface is obligatory.

Its usage may be simplified through
[using](https://msdn.microsoft.com/en-US/library/yh598w02.aspx) directive.
How to implement IDisposable pattern is described in details
[here](https://msdn.microsoft.com/pl-pl/library/fs2xkftw.aspx).

**Note:** *Microsoft uses slightly different notation, than the rest of the
world. They use terms `managed` and `unmanaged` oppositely.*
