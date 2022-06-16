### How to Access the `IMAGE_FILE_HEADER` structure
after initialize the PE class you can get access the `IMAGE_FILE_HEADER` structure by calling `GetImageFileHeader()` method. by calling this function, you get the object of `ImageFileHeader` class, so you can retrieve `IMAGE_FILE_HEADER` fields, changed or modify them.

Note: Every field in `ImageFileHeader` class has two overload method. first overload is getter function to just retrieve the specific field and second overload is a Setter for change and modify the specific field.

```C++
#include <iostream>
#include <POEX.h> // include POEX header

int main()
{
    auto pe = POEX::PE(L"1.exe");

    // Access to Image Nt Header
    auto nt = pe.GetImageNtHeader();

    /// Access to Image File Header
    auto fh = nt.FileHeader();
    
    // Access to 'Machine' and print it in console as string;
    std::cout << "Machine Type: " << fh.ToString(fh.Machine()) << std::endl;

    /// Change the value of `Machine' field 
    fh.Machine(MachineType::Alpha64);

    // print again the `Machine' field for seeing change
    std::cout << "Machine Type: " << fh.ToString(fh.Machine()) << std::endl;

    return 0;
}
```

To access the File Header you need to first access the NT Header after that get access the File Header. For simplicity of working with Machine Type and Characteristics fields, you can use the `MachineType` and `FileCharacteristicsType` enums.

### List of all available method in `ImageFileHeader` class
```C++
auto Machine() const->MachineType;
auto Machine(MachineType machine)->void;

auto NumberOfSection() const->unsigned short;
auto NumberOfSection(const unsigned short& numberOfSection)->void;

auto TimeDateStamp() const->unsigned int;
auto TimeDateStamp(const unsigned int& timeDateStamp)->void;

auto PointerToSymbolTable() const->unsigned int;
auto PointerToSymbolTable(const unsigned int& pointerToSymbolTable)->void;

auto NumberOfSymbols() const->unsigned int;
auto NumberOfSymbols(const unsigned int& numberOfSymbols)->void;

auto SizeOfOptionalHeader() const->unsigned short;
auto SizeOfOptionalHeader(const unsigned short& sizeOfOptionalHeader)->void;

auto Characteristics() const->FileCharacteristicsType;
auto Characteristics(FileCharacteristicsType fileCharacteristicsType)->void;

auto ToString(MachineType machine)->std::string;
auto ToString(FileCharacteristicsType fileCharacteristicsType)->std::string;
```