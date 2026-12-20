# Pycwr_scripts

<!-- local-audit:2026-12-20:start -->

## 仓库说明与审计记录

### 用途

基于 pycwr 的 PPI、RHI、垂直剖面和多雷达 CAPPI 后处理；独立于 pycwr 库本身。

### 主要入口

- `CAPPI_combine_ref_output_netcdf_multilevel.py`、`PPI_overlay_terrain.py`、`RHI_tianqileida_test.py`、`auto_combine_ref_output_netcdf_multilevel.sh`。
- 输入为雷达文件与地形资料；需要 pycwr、Matplotlib、Cartopy，批处理可生成图和多层 NetCDF。

### 已核对的范围

- 基准提交：`92da0ef231d9`。Python 3.12 语法 7 个文件；Pyflakes 7 个文件；Shell 语法 2 个文件；ShellCheck 2 个文件。
- 执行的是只读静态检查，不是集成测试；未执行此仓库的脚本、联网下载或科研计算。

### 发现与限制

- 在上述覆盖范围内，未确认新的失败项；不等于代码可运行或算法正确。

### 建议的下一步

先做一站一时次，核对经纬度顺序、距平或海拔基准、波束高度与无回波值；再做多站拼图。

<!-- local-audit:2026-12-20:end -->
