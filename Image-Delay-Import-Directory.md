### How to Access Image Delay Import Directory
after initialize the PE class you can get access the Image Delay Import Descriptor structure by calling `GetImageDelayImportDescriptor()` method. by calling this function, you get the object of `ImageDelayImportDescriptor` class, so you can retrieve the fields, change or modify them.

```C++
#include <iostream>
#include <POEX.h> // include POEX header

int main()
{
    auto pe = POEX::PE(L"1.exe");

    // Access to Image Delay Import Descriptor
    auto delayImportDirectory = pe.GetImageDelayImportDescriptor();

    // other stuff in here

    return 0;
}
```

With calling `GetImageDelayImportDescriptor` method, you can access the structure and method in bellow:

```C++
/// <summary>
/// RVA to Attribute
/// </summary>
/// <returns>RVA offset</returns>
auto Attributes() const-> unsigned int;

/// <summary>
/// RVA to Attribute
/// </summary>
/// <param name="off">RVA offset</param>
/// <returns></returns>
auto Attributes(const unsigned int& off) -> void;

/// <summary>
/// RVA to the name of the target library (NULL-terminate ASCII string)
/// </summary>
/// <returns>RVA offset</returns>
auto DllNameRVA() const-> unsigned int;

/// <summary>
/// RVA to the name of the target library (NULL-terminate ASCII string)
/// </summary>
/// <param name="off">RVA offset</param>
/// <returns></returns>
auto DllNameRVA(const unsigned int& off) -> void;

/// <summary>
/// RVA to the HMODULE caching location (PHMODULE)
/// </summary>
/// <returns>RVA offset</returns>
auto ModuleHandleRVA() const-> unsigned int;

/// <summary>
/// RVA to the HMODULE caching location (PHMODULE)
/// </summary>
/// <param name="off">RVA offset</param>
/// <returns></returns>
auto ModuleHandleRVA(const unsigned int& off) -> void;

/// <summary>
/// RVA to the start of the IAT (PIMAGE_THUNK_DATA)
/// </summary>
/// <returns>RVA offset</returns>
auto ImportAddressTableRVA() const-> unsigned int;

/// <summary>
/// RVA to the start of the IAT (PIMAGE_THUNK_DATA)
/// </summary>
/// <param name="off">RVA offset</param>
/// <returns></returns>
auto ImportAddressTableRVA(const unsigned int& off) -> void;

/// <summary>
/// RVA to the start of the name table (PIMAGE_THUNK_DATA::AddressOfData)
/// </summary>
/// <returns>RVA offset</returns>
auto ImportNameTableRVA() const-> unsigned int;

/// <summary>
/// RVA to the start of the name table (PIMAGE_THUNK_DATA::AddressOfData)
/// </summary>
/// <param name="off">RVA offset</param>
/// <returns></returns>
auto ImportNameTableRVA(const unsigned int& off) -> void;

/// <summary>
/// RVA to an optional bound IAT
/// </summary>
/// <returns>RVA offset</returns>
auto BoundImportAddressTableRVA() const-> unsigned int;

/// <summary>
/// RVA to an optional bound IAT
/// </summary>
/// <param name="off">RVA offset</param>
/// <returns></returns>
auto BoundImportAddressTableRVA(const unsigned int& off) -> void;

/// <summary>
/// RVA to an optional unload info table
/// </summary>
/// <returns>RVA offset</returns>
auto UnloadInformationTableRVA() const-> unsigned int;

/// <summary>
/// RVA to an optional unload info table
/// </summary>
/// <param name="off">RVA offset</param>
/// <returns></returns>
auto UnloadInformationTableRVA(const unsigned int& off) -> void;

/// <summary>
/// 0 if not bound, Otherwise, date/time of the target DLL
/// </summary>
/// <returns>RVA offset</returns>
auto TimeDateStamp() const-> unsigned int;

/// <summary>
/// 0 if not bound, Otherwise, date/time of the target DLL
/// </summary>
/// <param name="off">RVA offset</param>
/// <returns></returns>
auto TimeDateStamp(const unsigned int& off) -> void;
```