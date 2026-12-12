# Marine Eye · 智海渔图

面向西北太平洋的海洋环境预报演示平台（创新创业大赛路演）。

## 启动

后端（FastAPI，端口 5002）：

```bash
cd marine-eye
python -m uvicorn backend.main:app --host 0.0.0.0 --port 5002
```

前端（Vite + React，端口 5173）：

```bash
cd marine-eye/frontend
pnpm install
pnpm dev
```

浏览器打开 http://localhost:5173

## 功能

- 海洋要素可视化：2D 栅格叠加（PNG 切片）+ 深度切换
- 3D 等值面体渲染：marching cubes → b3dm 3D Tiles，可旋转（移植自 DOVis）
- 时间轴播放：2022 年逐日共 365 步，驱动 2D 栅格与 3D 等值面
- 重点区域标注：浙江沿海、舟山、福建宁德 GeoJSON 高亮
- 渔场数据与灾害预警：静态数据打点 + 预警面板（纯前端）
- 渔场天气实况：气温 / 湿度 / 海温 / 海浪高度（和风天气实时接口 + 模拟回退）

## 数据

> 真实数据为 CMEMS（Copernicus Marine）NetCDF 文件，体积大，**不随仓库分发**。
> 代码在缺少真实文件时会自动回退到确定性模拟场，因此克隆后即可运行演示。

全局网格统一为 105–140E / 3–50N / 0.25°，时间轴为 2022 年逐日共 365 步，深度 31 层（0.5–200m）。

### 数据来源（CMEMS 产品）

| 要素 | 变量 | CMEMS 产品 | 数据集 ID | 版本 | 分辨率 |
| --- | --- | --- | --- | --- | --- |
| 温度 | `thetao` | GLOBAL_MULTIYEAR_PHY_001_030 | `cmems_mod_glo_phy_my_0.083deg_P1D-m` | 202311 | 0.083°×50 层（重采样到 0.25°×31 层） |
| 盐度 | `so` | GLOBAL_MULTIYEAR_PHY_001_030 | `cmems_mod_glo_phy_my_0.083deg_P1D-m` | 202311 | 同上 |
| 溶解氧 | `o2` | GLOBAL_MULTIYEAR_BGC_001_029 | `cmems_mod_glo_bgc_my_0.25deg_P1D-m` | 202406 | 0.25°×31 层 |
| 叶绿素 a | `chl` | GLOBAL_MULTIYEAR_BGC_001_029 | `cmems_mod_glo_bgc_my_0.25deg_P1D-m` | — | 0.25°×31 层 |
| 洋流 | `uo`/`vo` | GLOBAL_MULTIYEAR_PHY_001_030 | `cmems_mod_glo_phy_my_0.083deg_P1D-m` | 202311 | 表层 1/12° |
| 海浪 | `VHM0` | GLOBAL_MULTIYEAR_WAV_001_032 | `cmems_mod_glo_wav_my_0.2deg_PT3H-i` | 202411 | 表层 0.2° |
| 海风 | `eastward_wind`/`northward_wind` | WIND_GLO_PHY_L4_MY_012_006 | `cmems_obs-wind_glo_phy_my_l4_0.125deg_PT1H` | 202211 | 0.125° 逐时（重采样到 0.25° 逐日 + 陆地掩膜） |

CMEMS 产品门户：https://data.marine.copernicus.eu/products

### 下载方式（copernicusmarine CLI）

1. 安装并登录：

   ```bash
   pip install copernicusmarine
   copernicusmarine login   # 配置 CMEMS 账号（免费注册）
   ```

2. 运行仓库内脚本（位于 `backend/tmp/`，含完整产品 ID / 版本 / 变量 / 范围参数）：

   ```bash
   python backend/tmp/download_cmems_temp_sal_oxygen.py   # 温度 / 盐度 / 溶解氧
   python backend/tmp/download_cmems_current_wave.py      # 洋流 / 海浪
   python backend/tmp/download_cmems_wind.py              # 海风
   ```

3. 重采样（温度 / 盐度重采样到 0.25°×31 层；海风重采样到 0.25° 逐日 + 陆地掩膜）：

   ```bash
   python backend/tmp/regrid_temp_sal.py
   python backend/tmp/regrid_wind.py
   ```

### 数据路径与覆盖

各数据模块有内置默认路径，均可通过环境变量覆盖（详见 `.env.example`）：

| 要素 | 环境变量 | 说明 |
| --- | --- | --- |
| 温度 | `MARINE_EYE_TEMP_NC` | `temperature_2022.nc` |
| 盐度 | `MARINE_EYE_SAL_NC` | `salinity_2022.nc` |
| 溶解氧 | `MARINE_EYE_OXYGEN_NC` | `oxygen_o2_2022.nc` |
| 叶绿素 a | `MARINE_EYE_CHL_NC` | `029_chl_0-200m_2022_105E-140E_3N-50N.nc` |
| 洋流 | `MARINE_EYE_CURRENT_NC` | `current_uo_vo_2022.nc` |
| 海浪 | `MARINE_EYE_WAVE_NC` | `wave_vhm0_2022.nc` |
| 海风 | `MARINE_EYE_WIND_NC` | `wind_2022.nc` |

> 说明：真实数据原文件存放于外部磁盘（U 盘 / D 盘），仓库 `backend/tmp/` 内的下载与重采样脚本
> 记录了默认的本地输出路径，你可按需调整。

## 和风天气 API（可选）

天气实况接口（气温 / 湿度）使用和风天气（QWeather）实时 API；海温来自模拟温度场表层插值，海浪高度由风速经验估算。**未配置密钥时自动回退为确定性模拟数据，演示不受影响。**

获取与配置：

1. 注册并登录 [和风天气控制台](https://console.qweather.com)，创建「应用」后复制 API Key。
2. 在项目根目录复制 `.env.example` 为 `.env`，填入：

   ```bash
   QW_API_KEY=你的_API_Key
   ```

   或直接设置环境变量：

   ```bash
   export QW_API_KEY=你的_API_Key
   ```

密钥仅通过环境变量注入（`backend/api/routers/weather.py` 读取 `QW_API_KEY`），**不要提交到仓库**。

## 仓库结构

```
marine-eye/
├── backend/            # FastAPI 后端
│   ├── api/routers/    # 各接口（raster / vector / volume / weather / fishery ...）
│   ├── core/           # 数据源（真实 CMEMS + 模拟回退）
│   ├── isoGeometry/    # marching cubes
│   ├── isoExport/      # gltf / b3dm / tileset 导出
│   ├── services/       # 3D Tiles 缓存服务
│   ├── static/regions/ # 重点区域 GeoJSON
│   └── tmp/            # 数据下载 / 重采样脚本
└── frontend/           # Vite + React + Cesium 前端
```

> 生成物（`tiles/` 3D 切片缓存、`shots/` 截图、`frontend/dist/`、`node_modules/`）均不入库，运行后由程序按需生成。
