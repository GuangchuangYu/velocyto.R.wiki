1. install Boost C++ Libraries

```bash
scoop install boost
```

2. link `boost` directory to `inst/include`

Open `CMD` as administrator and run the following command:

```cmd
mklink /D .\inst\include E:\software-data\scoop\apps\boost\current\boost
```

3. modify `src/Makevars`

see <https://github.com/GuangchuangYu/velocyto.R/commit/c5f3710b6c6f4ad488a56ad9d4393fde727dd77b>.


Reference: <https://github.com/velocyto-team/velocyto.R/issues/141#issuecomment-1413357117>