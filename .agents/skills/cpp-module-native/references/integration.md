# 把模块关系映射到构建系统

判断一个文件的角色时，先看预处理后生效的模块声明。全局模块片段的 `module;`、私有模块片段的 `module :private;` 和分区声明 `module M:P;` 含义不同。不要通过文件后缀或搜索第一个 `module` 字样来决定归类。

## Buck2 和 rules_cpp

先查项目使用的规则版本和工具链。以下约定适用于 [rules_cpp](https://github.com/zhscn/rules_cpp) 的 Clang 规则。

- 同一模块的主接口和全部分区放在同一个目标内。一个模块通常使用 `cpp_module`，目标名不同于模块名时设置 `module`。多个主模块共用一个 `cpp_library` 时，可以用 `exported_modules` 限制允许直接导入的本地主模块。
- 当前目标自己使用的库放入 `deps`。只有消费者也应能直接导入依赖模块，或需要继承它的公开头文件和编译要求时，才放入 `exported_deps`。Buck2 的 `visibility` 决定谁可以依赖该目标。三者分别核对。
- 包含文本头文件时声明对应的输入、生成规则、包含目录及影响头文件的宏。模块扫描和编译都要看到这些输入。依赖 CMake 模块时，检查提供方能否给出接口源码和配置匹配的库。
- Clang 规则按扫描结果决定是否为实现分区生成 BMI。用 `[plan]` 查看具体单元的 `reason`、`imports` 和 `indirect`，用消费目标的 `[impact]` 查反向依赖，用 `[compilation-database]` 对照实际命令。比较编译参数时保留同一源文件的不同变体。
- 已安装 `cxx-check` 时，可补做源级检查。将标签替换成项目实际的目标。

```sh
manifest=$(./buck2 build '//wire:wire[module-sources]' --show-full-simple-output)
cxx-check modules "$manifest"
```

## CMake 和 cmk

对启用命名模块扫描的 CMake 项目，按扫描器报告的模块提供者组织源文件。参考 [CMake 的模块构建说明](https://cmake.org/cmake/help/latest/manual/cmake-cxxmodules.7.html)和[文件集定义](https://cmake.org/cmake/help/latest/command/target_sources.html#file-sets)。

| 声明 | 典型的库目标归类 |
| --- | --- |
| `export module M;` 与 `export module M:P;` | 对外提供库接口时放入 `PUBLIC FILE_SET ... TYPE CXX_MODULES` |
| `module M:P;` | 放入 `PRIVATE FILE_SET ... TYPE CXX_MODULES`，包括没有导入者的 `.cc` 实现分区 |
| `module M;` | 普通源文件，确保启用模块扫描 |
| 只有 `import M;` 的消费者 | 普通源文件，确保启用模块扫描，并链接提供模块的目标 |

程序内部的模块可以使用私有文件集。公开文件集的接口不能依赖只随私有文件集提供的分区。检查导出、安装及消费侧重建 BMI 时是否仍能获得所有必需的接口。CMake 的文件集可见性与 C++ 中的 `export` 分别决定构建输入和语言可见性。

使用 [cmk 的 CmkModules.cmake](https://github.com/zhscn/clangup/blob/main/docs/cxx-modules.md) 时，先看项目实际使用的 helper。默认的库布局将 `ROOT` 下常规 `.cppm` 作为公开接口，将 `detail/` 下的 `.cppm` 和实现源文件作为私有模块提供者。普通 `main.cc`、仅含 `import` 的测试和 `module M;` 放到发现根目录之外，用普通目标源文件显式添加。可用 `cmk modules check` 核对布局。

是否为无人导入的分区写出 BMI，取决于 CMake 和编译器组合。即使构建工具能省去 BMI，仍要保留扫描、对象文件和链接输入。

## 既有 API 与编译诊断

- 旧头文件必须继续工作时，先区分“转出头文件已有声明”和“把声明移入命名模块”。前者可在全局模块片段包含原头文件，在模块声明后用 `export using` 选择需要公开的名字。核对重载、模板、运算符、宏和头文件配置。后者适合允许调整 ABI 并可重建消费方的库。参考 [Clang 的模块迁移说明](https://clang.llvm.org/docs/StandardCPlusPlusModules.html)。
- 出现找不到模块时，先查源文件是否进入所选配置、所属目标、扫描得到的完整名字和允许直接导入的边。出现同名 BMI 冲突时，沿静态库、动态库及 CMake 依赖分别追溯同一生产者，检查是否把普通与 PIC 变体带进同一翻译单元。
- 编译通过却链接失败时，检查模块接口及分区的对象文件是否进入链接、静态库是否被正确提取，以及共享库是否导出所需符号。BMI 供编译器读取，无法替代对象文件。避免用重复编译同一份实现的方式补符号。
- 增量构建异常时，对照变更前后的扫描依赖和编译命令，检查是否存在隐式主接口依赖、全局编译选项变化、生成头文件漏报或宏改变导入关系。保留原构建目录用于对比，在独立目录验证干净构建。
