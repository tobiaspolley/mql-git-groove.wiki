[Back to Manual]

The figure below show the resulting structure for the branches 'develop', 'release', 'master' and 'hotfix'. The commits on the right indicate which commit was made by which script.

```bash
[develop]$ git log --graph --oneline master develop
*   1757dc4 (develop) MERGE BACK FROM 0.1.1                 # finish-hotfix.sh
|\                                                          #
| * f074709 TOWARDS 0.1.1-dev                               # finish-hotfix.sh
| * 85cede6 (master) FINISH HOTFIX 0.1.1-hotfix             # finish-hotfix.sh
| * 7ccc19e ... make adjustments here ...                   #
| * b93134d ... make fixes here ...                         #
| * b4cb3f2 START HOTFIX 0.1.1-hotfix                       # start-hotfix.sh
| * e7907df NEW RELEASE 0.1.0                               # finish-release.sh
* |   a111c53 MERGE BACK FROM 0.1.0-rc1                     # finish-rc.sh
|\ \                                                        #
| * | 6d566ae TOWARDS 0.1.0-dev                             # finish-rc.sh
| |/                                                        #
| * 0caa14b FINISH RC 0.1.0-rc1                             # finish-rc.sh
| * a80ca51 ... make adjustments here ...                   #
| * 93c0b31 ... make fixes here ...                         #
| * 059112e START RC 0.1.0-rc1                              # start-rc.sh
* |   bc0b69b MERGE BACK FROM 0.1.0-rc0                     # finish-rc.sh
|\ \                                                        #
| * | 8ec23b3 TOWARDS 0.1.0-dev                             # finish-rc.sh
| |/                                                        #
| * 7d8edae FINISH RC 0.1.0-rc0                             # finish-rc.sh
| * ec79405 ... make adjustments here ...                   #
| * a9d9a19 START RC 0.1.0-rc0                              # start-release.sh
|/                                                          #
* aa347ea MOVE TO NEW BASE 0.1.0                            # start-release.sh
* fb7d6ef **** Full Implementation ****                     #
* 91f2e0f Initial commit                                    #
```
[Back to Manual]: https://github.com/tobiaspolley/mql-git-groove/wiki
