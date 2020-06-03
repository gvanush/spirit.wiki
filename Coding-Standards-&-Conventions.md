##  Files
File names are upper camel case. If there is a designated class in the file, its name must match with the class name.   
C++ header files have '.hpp' extension while Objective-C ones '.h' extension.   
Each include directive must be on its own line. The include order of headers is the following:
1. headers that are in the same folder as the includer, then empty line
2. headers that are in subfolders of the includer's folder, then empty line
3. headers that are in parent folders of the includer's folder, then empty line
4. system headers, then empty line

This separation should facilitate quick identification of file dependencies. 

## Name clashes
If a name clashes with the keyword of the language used, underscore it in the end: 'default' -> 'default_'.

## Namespaces
Namespace names are in lower case separated by underscores. For each namespace, a folder matching the namespace name must be present and all files that declare/define entities inside the namespace must reside in appropriate folders. This makes it very easy to locate and/or include desired files.

## Constants
All constants are upper camel case and start with letter 'k'.


## Scoped enums
Scoped enum names are upper camel case. Its items are lower camel case. 

## Plain enums
Plain enum names are upper camel case. Its items must be treated as constants and named accordingly.

## Classes
Class names are upper camel case. 

