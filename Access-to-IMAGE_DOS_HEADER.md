### How to Access the IMAGE_DOS_HEADER structure

after initialize the `PE class` you can get access the `IMAGE_DOS_HEADER` structure by calling `GetImageDostHeader()` method.
by calling this function, you get the object of `ImageDosHeader` class, so you can retrieve `IMAGE_DOS_HEADER` fields, changed or modify them.

Note: Every field in `ImageDosHeader` class has two overload method. first overload is getter function to just retrieve the specific field and second overload is a Setter for change and modify the specific field.

```C++
#include <iostream>
#include <POEX.h>  // include POEX header

int main()
{
    auto pe = POEX::PE(L"1.exe");

    // Access to Image DOS Header
    auto dos = pe.GetImageDosHeader();

    // Access to 'e_magic' and 'e_lfanew' and print them in console as hex;
    std::cout << "Magic: 0x" << std::hex << dos.E_magic() << std::endl;
    std::cout << "e_lfanew: 0x" << std::hex << dos.E_lfanew() << std::endl << std::endl;

    // Change 'e_magic' and 'e_lfanew' values
    dos.E_magic(23118);
    dos.E_lfanew(249);

    /// Try to print again 'e_magic' and 'e_lfanew' field the structure
    std::cout << "Magic: 0x" << std::hex << dos.E_magic() << std::endl;
    std::cout << "e_lfanew: 0x" << std::hex << dos.E_lfanew() << std::endl;

    return 0;
}
```

### List of all available method in `ImageDosHeader` class

```C++
auto E_magic() const ->unsigned short;
auto E_magic(const unsigned short& magic)->void;

auto E_cblp() const ->unsigned short;
auto E_cblp(const unsigned short& cblp)->void;

auto E_cp() const ->unsigned short;
auto E_cp(const unsigned short& cp)->void;

auto E_crlc() const ->unsigned short;
auto E_crlc(const unsigned short& crlc)->void;

auto E_cparhdr() const ->unsigned short;
auto E_cparhdr(const unsigned short& cparhdr)->void;

auto E_minalloc() const ->unsigned short;
auto E_minalloc(const unsigned short& minalloc)->void;

auto E_maxalloc() const ->unsigned short;
auto E_maxalloc(const unsigned short& maxalloc)->void;

auto E_ss() const ->unsigned short;
auto E_ss(const unsigned short& ss)->void;

auto E_sp() const ->unsigned short;
auto E_sp(const unsigned short& sp)->void;

auto E_csum() const ->unsigned short;
auto E_csum(const unsigned short& csum)->void;

auto E_ip() const ->unsigned short;
auto E_ip(const unsigned short& csum)->void;

auto E_cs() const ->unsigned short;
auto E_cs(const unsigned short& cs)->void;

auto E_lfarlc() const ->unsigned short;
auto E_lfarlc(const unsigned short& lfarlc)->void;

auto E_ovno() const ->unsigned short;
auto E_ovno(const unsigned short& evno)->void;

auto E_res() const->std::vector<unsigned short>;
auto E_res(const std::vector<unsigned short>& evno)->void;

auto E_oemid() const ->unsigned short;
auto E_oemid(const unsigned short& oemid)->void;

auto E_oeminfo() const ->unsigned short;
auto E_oeminfo(const unsigned short& oeminfo)->void;

auto E_res2() const->std::vector<unsigned short>;
auto E_res2(const std::vector<unsigned short>& res)->void;

auto E_lfanew() const ->unsigned int;
auto E_lfanew(const unsigned int& elfanew)->void;
```