# RS-GISer-Awesome-3D-Urban-Benchmark-Datasets

A collection of public benchmark datasets for 3D urban remote sensing, photogrammetry, computer vision, and GIS research.

## OverView

## SUM

> SUM (Semantic Urban Meshes) is a benchmark dataset of annotated semantic urban meshes covering about 4 km² of central Helsinki, Finland. It provides textured 3D meshes labeled into six classes: Terrain, Vegetation, Building, Water, Vehicle, and Boat, and is intended for evaluating semantic segmentation of urban meshes. The data are derived from Helsinki’s 2017 3D textured meshes, originally covering about 12 km² and reconstructed from oblique aerial imagery with a ground sampling distance of about 7.5 cm using ContextCapture. The city is tiled into units of roughly 250 m × 250 m; the SUM study area comprises 64 tiles in the city center.

- **Links:** [Description](https://3d.bk.tudelft.nl/projects/meshannotation/) · [Paper](https://www.sciencedirect.com/science/article/pii/S0924271621001854) · [Code](https://github.com/tudelft3d/SUMS-Semantic-Urban-Mesh-Segmentation-public)
- **Tasks:** Semantic segmentation
- **With RGB:** Yes
- **Classes:** 6 classes: Terrain, Vegetation, Building, Water, Vehicle, and Boat
- **Scale:** 4 km², 19 million triangles
- **Download:** [Official Download](https://3d.bk.tudelft.nl/opendata/sum/) · [Baidu Cloud](https://pan.baidu.com/s/17CAhA00vqcr92IxqyO-l6g) (access code: `qehp`)

![SUM semantic urban mesh benchmark](./images/SUM.png)


---

## 模板二：标准数据集介绍

## Template 2: Standard Dataset Description

适合为每个数据集建立独立小节，包含复现实验通常需要的信息。
Use this template for a dedicated dataset section containing the information commonly required to reproduce experiments.

```markdown
## <Dataset Name>

### Overview

<用 1–2 段介绍数据来源、采集区域、采集平台、发布机构、主要特点以及推荐用途。>
<In one or two paragraphs, describe the data source, acquisition area, platform, provider, main characteristics, and recommended applications.>

### Key Information

| Official name | <Full dataset name> |
| Version | <Version and release date> |
| Provider | <Institution or research group> |
| Geographic coverage | <City, country/region, approximate area> |
| Geographic coverage | <City, country/region, and approximate area> |
| Acquisition platform | <Airborne / UAV / Vehicle / Backpack / Satellite / Synthetic> |
| Sensors | <LiDAR / Camera / GNSS / IMU / Multispectral / ...> |
| Data modalities | <Point cloud / Image / Mesh / Vector / Raster / ...> |
| Coordinate reference system | <EPSG code or local coordinate system> |
| Spatial resolution / density | <GSD, points per square metre, or voxel size> |
| Total size | <Number of samples, points, tiles, and disk size> |
| Annotation type | <Point-wise / Bounding box / Polygon / Instance / No labels> |
| Number of classes | <Number and class list link> |
| Number of classes | <Number of classes and a link to the class definitions> |
| Recommended tasks | <Supported benchmark tasks> |
| File formats | <Formats> |
| License | [<License name>](<License URL>) |
- Alternative mirror: <URL or N/A>
- Access requirements: <Public / Registration / Application required>
- Expected download size: <... GB>
- Checksum: `<SHA256 or link to checksum file>`
- Checksum: `<SHA256 or link to a checksum file>`

### Directory Structure

├── train/
│   ├── <sample-file>
│   └── ...
├── validate/
├── validation/
├── test/
├── labels/
└── metadata/
```

### Evaluation Protocol

- Official split: <Yes / No; describe split rules>
- Official split: <Yes / No; describe the split rules>
- Metrics: <mIoU / OA / F1 / AP / Chamfer Distance / ...>
- Evaluation server or script: 
- Important preprocessing: <Coordinate normalization, tiling, downsampling, ignored labels, etc.>

---

## 模板三：同类数据集对比表

## Template 3: Dataset Comparison Table

适合在 README 顶部按任务或数据类型汇总多个数据集。
Use this table near the top of the README to summarize datasets by task or data type.

```markdown
## Dataset Comparison
| [<Name 2>](<Project URL>) | <City/Country> | <Year> | <Mesh + imagery> | <...> | <...> | <Reconstruction> | <License> | [Link](<Download URL>) |
```

## 推荐分类方式

## Suggested Dataset Categories

当数据集数量增多时，可以在主 README 中采用以下层级：
As the collection grows, organize the main README using the following hierarchy:

```text
Datasets
└── Change Detection and Temporal Datasets
```

## 收录检查清单

## Submission Checklist

- The dataset has a stable official website or paper source.
- The download link works, and any registration requirement is stated.
- The scale, formats, coordinate system, and annotation classes have been verified.
- The license and redistribution restrictions are clearly identified.
- The paper link and BibTeX citation are included.
- Official or custom training, validation, and test splits are documented.
- Known issues, data biases, and usage limitations are described.
- The date on which the information was last verified is provided.
- 数据集具有稳定的官方网站或论文来源
- 下载链接可以访问，并注明是否需要注册
- 数据规模、格式、坐标系和标注类别已核实
- 明确注明许可证和再分发限制
- 提供论文链接及 BibTeX 引用
- 标明官方或自定义的训练、验证与测试划分
- 说明已知问题、数据偏差和使用注意事项
- 填写信息最后核验日期

```

```

