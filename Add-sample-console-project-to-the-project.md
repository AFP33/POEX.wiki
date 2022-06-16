### How to add Console app that references the library 

1. In Solution Explorer, right-click on the top node, Solution 'POEX', to open the shortcut menu. Choose Add > New Project to open the Add a New Project dialog.
2. At the top of the dialog, set the Project type filter to Console.
3. From the filtered list of project types, choose Console App then choose Next. In the next page, enter `PoexClient` in the Name box to specify a name for the project.
4. Choose the Create button to create the client project.
5. After you create a console app, an empty program is created for you. The name for the source file is the same as the name that you chose earlier. In the example, it's named PoexClient.cpp.

### Use the functionality from the static library in the app
1. Before you can use the math routines in the static library, you must reference it. Open the shortcut menu for the PoexClient project in Solution Explorer, and then choose Add > Reference.
2. The Add Reference dialog box lists the libraries that you can reference. The Projects tab lists the projects in the current solution and any libraries they reference. Open the Projects tab, select the `POEX` check box, and then choose the OK button.
3. To reference the `POEX.h` header file, you must modify the included directories path. In Solution Explorer, right-click on PoexClient to open the shortcut menu. Choose Properties to open the PoexClient Property Pages dialog box.
4. In the PoexClient Property Pages dialog box, set the Configuration drop-down to All Configurations. Set the Platform drop-down to All Platforms.
5. Select the **Configuration Properties > C/C++ > General** property page. In the **Additional Include Directories** property, specify the path of the `POEX` directory, or browse for it.
6. You can now use the `PE class` in this app by including the `#include <POEX.h>` header in your code. Replace the contents of PoexClient.cpp with this code:
```C++
// PoexClient.cpp
// compile with: cl /EHsc PoexClient.cpp /link POEX.lib

#include <iostream>
#include <POEX.h>

int main()
{
    auto pe = POEX::PE(L"1.exe"); // use the PE class
    return 0;
}
```
7. To build the executable, choose **Build > Build Solution** on the menu bar.