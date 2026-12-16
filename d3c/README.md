# d3c - d3m0n compiler

d3c is a fork of `arm-none-eabi-g++`, edited to compile apps for d3m0n devices.

## Installation

In order to install d3c, first clone the official firmware repository, and then compile & install the compiler using these commands.

```bash
git clone https://github.com/d3m0n-project/d3m0n_os
cd d3m0n_os
make -C compiler
```

> [!NOTE]
> You may need to add `~/com.ares/` to your PATH environement variable.

> On Linux: `export PATH="$PATH:$HOME/com.ares/"`

> On Windows: `set PATH=%PATH%;%userprofile%\com.ares\`
