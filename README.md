# Layer Archive

**Layer Archive는 분산된 공공/공간 데이터를 수집·정제하여 분석과 개발에 활용 가능한 최적의 데이터를 제공합니다.**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Data Status](https://img.shields.io/badge/Data_Update-Monthly-blue)](https://github.com/dboxcorpo/layer-archive)
[![Tech Stack](https://img.shields.io/badge/Powered_By-PostGIS_%7C_Python_%7C_QGIS-green)](https://github.com/dboxcorpo/layer-archive)

---

### Key Features

* **Pre-Processed:** 번거로운 좌표계 변환(EPSG:4326) 및 기하학적 토폴로지(Topology) 오류 처리가 처리된 데이터입니다.
* **Multi-Format Support:** `Shapefile`, `GeoJSON`, `PostGIS SQL Dump`, `CSV` 포맷을 동시에 지원합니다.

---

### Data Catalog

| Category | Dataset Name | Available Format | Update Cycle | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Administrative** | 전국 표준 행정동/법정동 경계 데이터 | `SHP`, `GeoJSON` | 분기별 (Quarterly) | ✔ Available |
| **POI (Hot)** | 전국 업종별 최신 신규 인허가 및 폐업 POI | `CSV`, `SQL`, `GeoJSON` | 매월 (Monthly) | 🚧 Preparing |
| **Mobility** | 전국 주차장 및 이륜차 통행 제한 링크 데이터 | `SHP`, `GeoJSON` | 반기별 (Half-year) | 🚧 Preparing |

---

### 🛠 Usage Example

#### Python (Geopandas)를 활용한 실시간 레이어 로드
본 저장소의 GeoJSON 링크를 복사하여 전처리 없이 바로 공간 분석 및 지도 시각화에 활용할 수 있습니다.

```python
import geopandas as gpd
import matplotlib.pyplot as plt

# Layer Archive에서 표준 행정동 경계 직접 로드
url = "[https://raw.githubusercontent.com/dboxcorpo/layer-archive/main/data/administrative/seoul_hangjungdong.geojson](https://raw.githubusercontent.com/dboxcorpo/layer-archive/main/data/administrative/seoul_hangjungdong.geojson)"
gdf = gpd.read_file(url)

# 즉시 분석 및 시각화 가능 (EPSG:4326 변환 완료 상태)
print(gdf.head())
gdf.plot(cmap='Oranges', edgecolor='black')
plt.show()
