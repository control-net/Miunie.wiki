## Building and using Miunie

These instructions are going to walk you through downloading a copy of Miunie and running it.

> 🔧 If you want to know how to setup your environment for development, see [this guide](CONTRIBUTING.md#setting-up-a-development-environment).

> ℹ️ Checkout our [deployment section](#deployment) for notes on how to set the project up for hosting on a dedicated machine.

## Prerequisites

- **IDE / Code Editor**

For picking which IDE to use, take a look at the following table.

* ⭐ - Recommended for a given platform
* ⚠ - Known issues for a given platform
* ✅ - Will work for a given platform

> _If you are a beginner, we suggest sticking to the ⭐ recommended options._

|                   | Miunie.ConsoleApp | Miunie.WindowsApp | Miunie.AspNet |
|-------------------|:-----------------:|:-----------------:|--------------:|
| [Visual Studio **2019** (Community)](https://visualstudio.microsoft.com/downloads/)| ⭐ | ⭐ | ⭐ |
| [Visual Studio 2017 (Community)](https://visualstudio.microsoft.com/downloads/)| ⚠ | ⚠ | ⚠ |
| [Visual Studio Code](https://code.visualstudio.com/)                           | ✅ | ❌ | ⚠  |
| [Rider: The Cross-Platform .NET IDE](https://www.jetbrains.com/rider/)         | ✅ | ❌ | ✅ |

⚠️ **Earlier version of Visual Studio (like 2017) are known for SDK issues.**

- **Visual Studio Prerequisites**

During the installation process of Visual Studio, you should always include the following options:

![visual studio base dependencies](https://i.imgur.com/kn1fQky.png)

If you would like to build the ASP.NET project, include the following option:

![visual studio asp dependencies](https://i.imgur.com/0jlTSxm.png)

If you would like to build the Universal Windows Platform App, include the following option:

![visual studio UWP dependencies](https://i.imgur.com/kSkHclt.png)

- **Ensuring .NET Core 2.2 (or higher) is installed**

To make sure you have the correct version of .NET Core, open your `command promt`/`Terminal`/`Powershell` and type in the following command:

```
dotnet --list-sdks
```

_Here is an example of this command's output on Windows:_

```
2.1.602 [C:\Program Files\dotnet\sdk]
2.2.202 [C:\Program Files\dotnet\sdk]
3.0.100-preview3-010431 [C:\Program Files\dotnet\sdk]
```

Your output will most likely differ a bit.

If you see a version higher or equal to `2.2`, you can continue to the next step.

If you don't see the right version or if you got a response similar to `Command not found`, you need to download an install the latest version of .NET Core.

You can install it [here](https://dotnet.microsoft.com/).

- **Getting a copy of the project**

> If you want to clone or fork this repository instead, please follow the [contributing guide](CONTRIBUTING.md).

Download the project by pressing the green "Clone or download" button and selecting the "Download ZIP" option.

![GitHub download repo](https://i.imgur.com/12Jlc1U.png)

Unzip the directory and navigate into the `src` folder inside it.

Open the `Miunie.sln` in your IDE.

🎉 Congratulations, you are now set up for building and running Miunie.

If you need more information about how to build and run the project, please contact us on our Discord server:

<a href="https://discord.gg/cGhEZuk">
  <img src="https://img.shields.io/discord/377879473158356992.svg" alt="license">
</a>
