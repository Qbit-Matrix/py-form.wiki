# Welcome to the py-form wiki!


使用 Cython 作为 C/C++ 和 Python 之间的桥梁是一个很好的选择，因为它允许您以更简洁和高效的方式编写扩展模块。以下是使用 Cython 构建 FORM 项目的 Python 包的详细步骤：

1. 安装 Cython：确保您已经安装了 Cython。如果尚未安装，请使用以下命令进行安装：

```
pip install cython
```

2. 创建 Python 包结构：创建一个新的 Python 包目录，其中包括一个 `setup.py` 文件（用于构建和安装包）、一个 `__init__.py` 文件（用于声明包）以及一个或多个 C/C++ 源文件（`.c` / `.cpp` 和相关的头文件）。

3. 编写 Cython 接口：创建一个 `.pyx` 文件，该文件将包含您的 Cython 代码。在此文件中，您需要编写包装函数，它们将接收 Python 对象作为参数，并将其转换为 C/C++ 代码所需的数据类型。同样，这些包装函数还需要将 C/C++ 代码的输出转换为适当的 Python 对象。在这个过程中，您可以使用 `cdef` 、 `cpdef` 和 `def` 关键字定义 C/C++ 函数、类和变量。

4. 编写 C/C++ 头文件：为了在 Cython 代码中调用 C/C++ 函数，您需要编写一个头文件（`.pxd` 文件），其中包含 C/C++ 函数的声明。这将允许 Cython 生成正确的 C 代码，以便调用 C/C++ 函数。

5. 编译和链接扩展模块：编写一个 `setup.py` 文件，用于编译、链接并安装扩展模块。这通常涉及使用 `setuptools` 和 `distutils` 库，并指定源文件、编译器选项和链接选项。一个简单的 `setup.py` 示例如下：

```python
from setuptools import setup, Extension
from Cython.Build import cythonize

ext_modules = [
    Extension(
        "form",  # Python module name
        ["form.pyx", "form_c_code.c"],  # Cython and C source files
        language="c",
        extra_compile_args=["-O3"],
        extra_link_args=[],
    )
]

setup(
    name="FORM",
    ext_modules=cythonize(ext_modules),
)
```

6. 编写 Python 接口：在 Python 包的 `__init__.py` 文件中，导入 Cython 扩展模块并定义高级 Python 函数，以便用户可以方便地调用 C/C++ 代码的功能。这些函数可以处理一些预处理和后处理工作，例如参数验证、数据转换等。

7. 测试和文档：编写测试用例，以确保您的 Python 包按预期工作。同时，编写文档，说明如何安装、使用和扩展您的 Python 包。

8. 打包和发布：如果您希望向

Python 社区分享您的 FORM 包，可以将其发布到 Python Package Index (PyPI)。以下是发布 Python 包的基本步骤：

1. 安装 `setuptools` 和 `wheel`：首先确保您已经安装了 `setuptools` 和 `wheel`，这两个库将帮助您打包和发布 Python 包。如果尚未安装，请使用以下命令进行安装：

```
pip install setuptools wheel
```

2. 创建 `README` 和 `LICENSE` 文件：创建一个 `README.md` 文件，其中包含关于您的项目的描述、安装说明和使用示例。此外，还应选择一个许可证并将其添加到 `LICENSE` 文件中。

3. 添加 `MANIFEST.in` 文件（可选）：如果您的项目包含其他非代码文件，例如文档、示例等，您需要创建一个 `MANIFEST.in` 文件，以确保这些文件也会被打包。

4. 安装 `twine`：使用以下命令安装 `twine`，该库将帮助您上传 Python 包到 PyPI：

```
pip install twine
```

5. 生成发行版：运行以下命令以生成发行版：

```
python setup.py sdist bdist_wheel
```

这将在 `dist` 目录下生成源代码发行版和二进制发行版。

6. 上传到 PyPI：运行以下命令以使用 `twine` 将您的包上传到 PyPI：

```
twine upload dist/*
```

请注意，您需要在 PyPI 上注册一个帐户并通过认证才能上传包。

现在，您的 FORM 包已发布到 PyPI，其他用户可以通过运行 `pip install FORM` 轻松安装和使用它。