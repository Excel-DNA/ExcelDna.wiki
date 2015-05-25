# Method Registration

## Introduction

Excel-DNA examines libraries specified in the .dna configuration file by Reflection, and registers appropriate methods with Excel using the `xlfRegister` C API call. The page describes the default registration processing, trouble-shooting and options for customization in the add-in.

## Registration
### Default registration

### Dynamic registration with `ExcelIntegration.RegisterDelegates`

### ExplicitExports option

* Valid in `Project` and `ExternalLibrary` tags in the .dna file.

### ExplicitRegistration option

The `ExplicitRegistration` option allows specific methods or libraries to opt out of the default registration processing. Such methods and libraries have to 'explicitly register' by calling one of the `ExcelIntegration.RegisterXXX` methods. 
* Valid on `ExcelFunctionAttribute` and `ExcelCommandAttribute`.
* Valid in `Project` and `ExternalLibrary` tags in the .dna file.
* When `ExcelIntegration.RegisterMethods` or `ExcelIntegration.RegisterDelegates` is called, the flag is removed from any attributes passed in before further processing.

## Registration Logging

## Custom registration using the [ExcelDna.Registration](https://github.com/Excel-DNA/Registration) library

* Requires .NET 4+.