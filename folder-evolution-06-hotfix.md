[Back to Manual]

[\[new\]](./folder-evolution-00-develop) >
[[d] start-release](./folder-evolution-01-develop) >
[[r] finish-rc](./folder-evolution-02-develop) >
[[r] start-rc](./folder-evolution-03-develop) >
[[r] finish-rc](./folder-evolution-04-develop) >
[[r] finish-release](./folder-evolution-05-develop) >
[**[m] start-hotfix**](./folder-evolution-06-develop) >
[[h] finish-hotfix](./folder-evolution-07-develop)

[\[develop\]](./folder-evolution-06-develop)
[\[release/...\]](./folder-evolution-06-release)
[\[master\]](./folder-evolution-06-master)
[**[hotfix/...]**](./folder-evolution-06-hotfix)

```
[hotfix]$ tree src/
src/
├── expert_v0.1.1-hotfix.ex4
├── expert_v0.1.1-hotfix.mq4
├── inc
│   └── include.mqh
├── indicator_v0.1.1-hotfix.ex4
├── indicator_v0.1.1-hotfix.mq4
├── lib
│   ├── library_v0.1.1-hotfix.ex4
│   └── library_v0.1.1-hotfix.mq4
├── script_v0.1.1-hotfix.ex4
├── script_v0.1.1-hotfix.mq4
└── sub
    ├── inc
    │   └── submodule
    │       ├── inc
    │       │   └── submodule_include.mqh
    │       └── sub
    └── lib
        └── submodule
            ├── lib
            │   ├── submodule_library.ex4
            │   └── submodule_library.mq4
            └── sub

[hotfix]$ cat src/expert.mq4
//+------------------------------------------------------------------+
//|                                                       expert.mq4 |
//|                                                    Tobias Polley |
//|                                  http://trading.tobiaspolley.com |
//+------------------------------------------------------------------+
#property copyright "Tobias Polley"
#property link      "http://trading.tobiaspolley.com"
#property version   "v0.1.1-hotfix"
#property strict
#property indicator_chart_window

### reference to standard mql "Include" folder
#include <Arrays\ArrayObj.mqh>

### reference relative to this file
#include "sub\submodule\inc\submodule_include.mqh"
```
[Back to Manual]: https://github.com/tobiaspolley/mql-git-groove/wiki
