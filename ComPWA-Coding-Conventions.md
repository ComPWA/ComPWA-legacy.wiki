=== LLVM Conventions ===  
We use the [LLVM Coding Conventions](http://llvm.org/docs/CodingStandards.html) for the ComPWA source code. In XCode, you can select it in the formatter plugin. In Eclipse, you can replace the built-in formatter with the clang-format, see the instructions below.  

=== Install LLVM Formatter in Eclipse ===  
To switch the default formatter of eclipse to a LLVM-style one, first install the [marketplace](http://www.eclipse.org/mpc/) via the Eclipse update:  
* Help -> Install new Software -> All available sties -> type "marketplace" in the search box -> install  

Then install the [CppStyle plugin](https://marketplace.eclipse.org/content/cppstyle#group-details) with the marketplace:  
* Help -> Marketplace -> type "CppStyle" in the search box -> install  

Afterwards, go to  
* Window -> Preferences -> C++ -> Code Style -> Formatter  
* Switch "Code Formatter" from "[built in]" to "CppStyle (clang-format)"  

When you let format your code by Eclipse it is now based on clang-format with the standard Google style.