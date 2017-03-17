# General
It's important to use a version of the Visual Studio extension that is compatible with the installed version of Starcounter. Here's the compatibility chart:

Starcounter 2.0.* => 2.3.* | Starcounter 2.4.*
--------------|-----
Extension >= 1.0 < 2.* | Extension >= 2.*

Incompatible versions will result in errors building your project. Read further for more information.

# Troubleshooting

## Building my project fails
If building your project fails with a message pointing you here, indicating some incompatibility, and if ...

* **...you have Starcounter 2.3 (or lower) installed**:
    * You probably created your project using 2.x of the extension

* **...you have Starcounter 2.4 (or higher) installed**:
    * You probably created your project using 1.x of the extension, **or**
    * You created the project manually, and forgot adding the required `<StarcounterCompatiblity>` property.

TBD: Advice.

## I can't find version 2.x of the extension on the Visual Studio marketplace
TBD.

## How do I migrate a project from 2.[1-3] => 2.4 (or vice versa)
Compare differences between how to create a project without the templates:

TBD.

# Relation to branches
The code base for each extension version lives in separate branches:

* **master** branch: Choose this for extension version 1.x
* **develop** branch: Choose this for extension version 2.x
