# Development Environment Setup

## Requirements

* [Python v3.6.8](https://www.python.org/downloads/release/python-368/)
* [JDK 11](https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html)
* [Visual Studio Code - System Installer](https://code.visualstudio.com/#alt-downloads)
* [PyCharm](https://www.jetbrains.com/pycharm/download/download-thanks.html?platform=windows&code=PCC)

## Steps

1) Install Python including Environment variable PATH
2) Confirm Python Setup by running `python` command in cmd terminal
3) If `python` command fails then add System Variable to the root of Python installation directory and another path to the subdirectory named *Scripts* inside Python installation directory.
4) Install PyCharm.
5) Install JDK.
6) Confirm JDK by running `java` command in cmd terminal.
7) If `java` command fails then add System variable with Path `C:\Program Files\Java\jdk-xx.x.x\bin` *(with your respective version)*
8) Install Visual Studio Code - System Installer
9) Start Visual Studio Code > View > Extensions
10) Install **[ANTLR4 grammar syntax support](https://marketplace.visualstudio.com/items?itemName=mike-lischke.vscode-antlr4)** by *Mike Lischke* version 2.1.0
11) Install **[Python](https://marketplace.visualstudio.com/itemdetails?itemName=ms-python.python)** Extension by *Microsoft*
12) Open PyCharm > Configure/File > Settings > Plugins and then install  **[ANTLR v4 grammar plugin](https://plugins.jetbrains.com/plugin/7358-antlr-v4-grammar-plugin)** version 1.9 
13) Open cmd and install **[antlr4 python3 runtime 4.7.2](https://pypi.org/project/antlr4-python3-runtime/)** by running this command `pip install antlr4-python3-runtime`
14) Last step is to clone HindiCode repository with this command `git clone https://github.com/pishangujeniya/HindiCode.git` and grab a cup of coffee at the desk.


## Grammar rules graph and Parse Tree viewing

* Open `hindicode.g4` file in Visual Studio Code and right click on any parser rule name and select show **ATN Graph for Rule** to open its graph.
* For Parse tree generation you need to setup debug configuration in Visual Studio Code
* Press `F5` in Visual Studio Code it would open Debugging mode (*Ignore the errors*)
* Open Debug Configuration `launch.json`
* Add following code with your respecive full path at the placeholders.
``` json
{
    "version": "0.2.0",
    "configurations": [
        {
        "name": "antlr4-hindicode",
        "type": "antlr-debug",
        "request": "launch",
        "input": "tests/hindicode.hc",
        "grammar": "",
        "startRule": "hindicode",
        "printParseTree": true,
        "visualParseTree": true
        }
    ]
}
```
* Open `hindicode.g4` and press F5 it would generate few files in .antlr folder and we already added those files into `.gitignore` to exclude.
* If the ATN Graph doesn't display then you can check the terminal console of Visual Studio Code for errors in your `.g4` .