[Back to Manual]

[\[new\]](./folder-evolution-00-develop) >
[[d] start-release](./folder-evolution-01-develop) >
[[r] finish-rc](./folder-evolution-02-develop) >
[[r] start-rc](./folder-evolution-03-develop) >
[[r] finish-rc](./folder-evolution-04-develop) >
[[r] finish-release](./folder-evolution-05-develop) >
[[m] start-hotfix](./folder-evolution-06-develop) >
[**[h] finish-hotfix**](./folder-evolution-07-develop)

[**\[develop\]**](./folder-evolution-07-develop)
[\[release/...\]](./folder-evolution-07-release)
[\[master\]](./folder-evolution-07-master)
[\[hotfix/...\]](./folder-evolution-07-hotfix)

```
[develop]$ tree src/
src/
├── expert.ex4
├── expert.mq4
├── inc
│   └── include.mqh
├── indicator.ex4
├── indicator.mq4
├── lib
│   ├── library.ex4
│   └── library.mq4
├── script.ex4
├── script.mq4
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

[develop]$ cat src/expert.mq4
//+------------------------------------------------------------------+
//|                                                       expert.mq4 |
//|                                                    Tobias Polley |
//|                                  http://trading.tobiaspolley.com |
//+------------------------------------------------------------------+
#property copyright "Tobias Polley"
#property link      "http://trading.tobiaspolley.com"
#property version   "v0.1.1-dev"
#property strict
#property indicator_chart_window

### reference to standard mql "Include" folder
#include <Arrays\ArrayObj.mqh>

### reference relative to this file
#include "sub\submodule\inc\submodule_include.mqh"
```
[Back to Manual]: https://github.com/tobiaspolley/mql-git-groove/wiki
