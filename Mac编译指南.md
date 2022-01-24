当前香山未对(Arm)Mac进行专门适配，如需编译，需要对编译中Makefile做一些修改并对各工具版本有较严要求。

要点如下：

1. 注释掉difftest中`src/test/csrc/common/keyboard.cpp`全部内容，clang对该文件的宏识别存在问题。
2. 在difftest中`src/test/csrc/common/lightsss.h`文件中为macOS去除`#include <sys/prctl.h>`，避免引入Linux独有header。
3. 使用verilator不早于2022.1.24的master commit，避免x86 only header问题。
4. 自行使用MacPorts/HomeBrew安装GNU实现的sed工具并替换所有Makefile中`sed`调用为`gsed`，macOS所带BSD sed不支持用到的全部语法。
5. 香山根目录`Makefile`中TIMECMD清空，macOS的`time`工具实现与Linux不同。
6. `src/test/csrc/difftest/refproxy.cpp`中对`dlmopen`的调用全部换成`void *handle = dlopen(difftest_ref_so, RTLD_LAZY);`以避免使用macOS不支持特性。
