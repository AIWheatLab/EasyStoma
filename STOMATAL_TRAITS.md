# EasyStoma stomatal trait reference

**EasyStoma 59 项气孔表型性状说明**

This guide follows the numbering of Supplementary Table S1 and documents the calculations and Excel column names in the EasyStoma Windows build with **Sequence** mode. See the [EasyStoma README](README.md) for installation and the [`test_img` folder](test_img/) for example input images.

本说明沿用补充表 S1 的性状编号，按带有 **Sequence** 功能的 EasyStoma Windows 版本记录计算口径和 Excel 导出列名。安装与基本操作见 [EasyStoma README](README.md)，示例输入图像见 [`test_img` 文件夹](test_img/)。

## Reading the output files / 查看输出文件

| File / 文件 | Contents / 内容 |
| --- | --- |
| `batch_summary.xlsx` | One row per processed image, with 59 trait columns. Instance-level traits appear as image-level means unless specified otherwise below. <br> 每张成功处理的图像占一行，包含 59 项性状列。除下文另有说明外，个体性状以图内均值汇总。 |
| `batch_individual.xlsx` | One row per detected stoma, including centroid coordinates, pore association, and individual measurements. <br> 每个检出的气孔占一行，包含质心坐标、孔隙关联结果和个体测量值。 |
| `batch_mask_diagnostics.xlsx` | Pixel counts by class before and after filtering. Use it with `masks/` and `overlays/` to inspect the segmentation behind a measurement. <br> 记录过滤前后各类别的像素数，可结合 `masks/` 和 `overlays/` 核查测量所依据的分割结果。 |
| `batch_dynamic_tracks.xlsx` | Frame-level measurements, track IDs and changes for matched stomata when **Sequence** is enabled and tracks are available. <br> 启用 **Sequence** 且取得轨迹时，记录各帧测量值、轨迹编号和性状变化。 |
| `batch_sequence_summary.xlsx` | One row per processed time series with available stomatal tracks. <br> 每个取得气孔轨迹的时间序列占一行，记录整段序列的动态性状汇总。 |

### Measurement conventions / 测量和汇总口径

- **Stoma and pore.** The software measures the filled external stoma contour, which includes the pore region. A pore is associated with a stoma when its centroid lies inside or on the stoma contour. The software retains at most one pore per stoma and processes larger pore candidates first. An “open stoma” is a stoma with an associated pore under this rule. <br> **气孔和孔隙。** 完整气孔区域取外轮廓填充后的区域，包含孔隙。孔隙质心位于气孔轮廓内或边界上时，可与该气孔配对。软件优先分配较大的孔隙，每个气孔最多保留一个孔隙。表中的“开放气孔”指按此规则配对到孔隙的气孔。
- **Image area and filtering.** Image area is `width × height` for the analyzed image. Instance extraction uses the filtered segmentation mask. Use the same **Border** and **Small** settings when comparing samples. <br> **图像面积和过滤。** 分母中的图像面积为分析图像的`宽 × 高`，实例测量使用过滤后的分割掩膜。比较样本时应统一 **Border** 与 **Small** 设置。
- **Units and calibration.** The Excel exports report lengths in pixels (`px`), areas in square pixels (`px²`), and angles in degrees (`°`). With an isotropic calibration of `s` µm/px for the analyzed image, multiply lengths and length rates by `s`, and multiply areas, area rates and area accelerations by `s²`. For trait 22, divide the exported value by `10⁶ × s²` to obtain stomata/µm², or by `s²` to obtain stomata/mm². <br> **单位和标定。** Excel 导出的长度、面积和方向角分别用像素（`px`）、平方像素（`px²`）和度（`°`）表示。若分析图像采用各向同性标定 `s` µm/px，长度及长度变化率乘以 `s`，面积、面积变化率及面积加速度乘以 `s²`。性状 22 的导出值除以 `10⁶ × s²` 可换算为个/µm²，除以 `s²` 可换算为个/mm²。
- **CV and blank cells.** Coefficients of variation (CVs) are reported as `population SD / arithmetic mean` with at least two valid values and a nonzero mean. Ratios and CVs are stored as fractions. A blank cell indicates an unavailable value, for example when an image has too few detections, a pore measurement is unavailable, or an image has no usable temporal match. Count and area-fraction fields can contain true zeros. <br> **变异系数和空白值。** 变异系数（CV）采用`总体标准差 / 算术均值`，要求至少有两个有效值且均值不为零。比值和 CV 以小数表示。检测对象不足、孔隙测量不可用或缺少有效跨帧匹配时，对应单元格可为空白。计数和面积占比可出现实际的零值。

In the tables, `Aₛ` and `Pₛ` denote complete stoma area and perimeter, `Aₚ` and `Pₚ` denote pore area and perimeter, and `Aᵢ` denotes image area. `N` is the number of retained stomata. A sum over pores includes valid associated pores only.

下表中 `Aₛ`、`Pₛ` 分别为完整气孔面积和周长，`Aₚ`、`Pₚ` 为孔隙面积和周长，`Aᵢ` 为图像面积，`N` 为保留的气孔数。孔隙求和仅使用成功配对的有效孔隙。

## 1–17. Basic individual morphology / 基础个体形态

| No. | Excel column | 中文名称 | Unit / 单位 | Calculation / 计算方法 |
| ---: | --- | --- | --- | --- |
| 1 | `Stoma Area` | 气孔面积 | px² | Count of pixels enclosed by the filled external stoma contour. <br> 统计填充气孔外轮廓后的像素数。 |
| 2 | `Stoma Perimeter` | 气孔周长 | px | Arc length of the closed external stoma contour. <br> 计算闭合气孔外轮廓的弧长。 |
| 3 | `Stoma Length` | 气孔长度 | px | Range of contour-point projections on the first principal axis from PCA. <br> 对气孔轮廓点做主成分分析（PCA），取沿第一主轴投影的最大值与最小值之差。 |
| 4 | `Stoma Width` | 气孔宽度 | px | Range of contour-point projections on the axis perpendicular to the first principal axis. <br> 取气孔轮廓点沿垂直于第一主轴方向的投影跨度。 |
| 5 | `Stoma Aspect Ratio` | 气孔长宽比 | dimensionless / 无量纲 | Stoma length divided by stoma width for each instance. <br> 每个气孔的长度除以宽度。 |
| 6 | `Stoma Equivalent Diameter` | 气孔等效直径 | px | Diameter of a circle with the same area, `sqrt(4 × Aₛ / π)`. <br> 与气孔等面积的圆的直径，`sqrt(4 × Aₛ / π)`。 |
| 7 | `Major/Minor Axis Ratio` | 气孔拟合椭圆长短轴比 | dimensionless / 无量纲 | Major axis divided by minor axis of the fitted ellipse. A valid ellipse fit is required. <br> 气孔轮廓拟合椭圆的长轴除以短轴，需获得有效的椭圆拟合结果。 |
| 8 | `Stoma Orientation` | 气孔方向角 | ° | Angle of the PCA major axis relative to the horizontal image axis, in `[0°, 180°)`. The image summary uses an axial mean. <br> 气孔 PCA 主轴与图像水平轴的夹角，范围为 `[0°, 180°)`。图像汇总值采用轴向平均角。 |
| 9 | `Pore Area` | 孔隙面积 | px² | Count of pixels enclosed by the filled contour of the associated pore. <br> 统计配对孔隙轮廓填充后的像素数。 |
| 10 | `Pore Perimeter` | 孔隙周长 | px | Arc length of the closed contour of the associated pore. <br> 计算配对孔隙闭合轮廓的弧长。 |
| 11 | `Pore Length` | 孔隙长度 | px | Range of pore contour-point projections on its first PCA axis. <br> 取孔隙轮廓点沿其 PCA 第一主轴的投影跨度。 |
| 12 | `Pore Width` | 孔隙宽度 | px | Range of pore contour-point projections on the axis perpendicular to its first PCA axis. <br> 取孔隙轮廓点沿垂直于其 PCA 第一主轴方向的投影跨度。 |
| 13 | `Pore Equivalent Diameter` | 孔隙等效直径 | px | Diameter of a circle with the same pore area, `sqrt(4 × Aₚ / π)`. <br> 与孔隙等面积的圆的直径，`sqrt(4 × Aₚ / π)`。 |
| 14 | `Guard Cell Area` | 保卫细胞区域面积 | px² | Area of the guard-cell region estimated as `max(0, Aₛ − Aₚ)`. Use zero for the pore term when no pore is associated. <br> 以 `max(0, Aₛ − Aₚ)` 估算气孔中保卫细胞区域的面积。没有配对孔隙时，孔隙面积项取零。 |
| 15 | `Guard Cell Perimeter` | 保卫细胞区域周长 | px | Estimated boundary length `Pₛ + Pₚ`, including the outer stoma boundary and the inner pore boundary when present. <br> 以 `Pₛ + Pₚ` 估算边界长度，包含气孔外周界和存在配对孔隙时的内周界。 |
| 16 | `Guard Cell Length` | 保卫细胞长度估计值 | px | Stoma length used as a geometric proxy for guard-cell length. <br> 以气孔长度作为保卫细胞长度的几何估计值。 |
| 17 | `Guard Cell Width` | 保卫细胞宽度估计值 | px | Half the difference between stoma width and pore width, bounded below by zero. Use zero for the pore width when no pore is associated. <br> 气孔宽度减去孔隙宽度后除以 2，最小取零。没有配对孔隙时，孔隙宽度项取零。 |

Traits 9–13 use the pores retained by the association rule. Traits 14–17 estimate guard-cell geometry from the stoma and pore contours.

性状 9–13 使用通过配对规则保留的孔隙。性状 14–17 根据气孔和孔隙的几何关系估算保卫细胞性状。

## 18–34. Counts and image-level statistics / 计数及图像汇总性状

| No. | Excel column | 中文名称 | Unit / 单位 | Calculation / 计算方法 |
| ---: | --- | --- | --- | --- |
| 18 | `Total Stoma Count` | 气孔总数 | count / 个 | Number of retained stoma instances, `N`. <br> 过滤及实例提取后保留的气孔数 `N`。 |
| 19 | `Open Stoma Count` | 开放气孔数 | count / 个 | Number of retained stomata with an associated pore. <br> 保留气孔中成功配对到孔隙的个数。 |
| 20 | `Closed Stoma Count` | 闭合气孔数 | count / 个 | Total count minus open count. <br> 气孔总数减去开放气孔数。 |
| 21 | `Open Ratio` | 开放气孔比例 | dimensionless / 无量纲 | Open count divided by total count. The export reports zero when `N = 0`. <br> 开放气孔数除以气孔总数。`N = 0` 时软件导出零。 |
| 22 | `Stomatal Density` | 气孔密度 | count/10⁶ px² / 个每百万平方像素 | `10⁶ × N / Aᵢ`. Convert using the calibration of the analyzed image to compare physical densities. <br> `10⁶ × N / Aᵢ`。比较物理密度时，使用分析图像对应的标定系数换算。 |
| 23 | `Stoma Proportion` | 气孔面积占比 | dimensionless / 无量纲 | Sum of complete stoma areas divided by image area, `ΣAₛ / Aᵢ`. <br> 完整气孔面积之和除以图像面积，`ΣAₛ / Aᵢ`。 |
| 24 | `Average Stoma Distance` | 平均气孔最近邻距离 | px | Compute the Euclidean distance from each stoma centroid to its nearest other centroid, then average. At least two stomata are required. <br> 对每个气孔质心计算到最近其他气孔质心的欧氏距离，再取平均值。至少需要两个气孔。 |
| 25 | `Stoma Area CV` | 气孔面积变异系数 | dimensionless / 无量纲 | CV of individual stoma areas. <br> 各气孔面积的变异系数。 |
| 26 | `Stoma Length CV` | 气孔长度变异系数 | dimensionless / 无量纲 | CV of individual stoma lengths. <br> 各气孔长度的变异系数。 |
| 27 | `Stoma Width CV` | 气孔宽度变异系数 | dimensionless / 无量纲 | CV of individual stoma widths. <br> 各气孔宽度的变异系数。 |
| 28 | `Stoma Perimeter CV` | 气孔周长变异系数 | dimensionless / 无量纲 | CV of individual stoma perimeters. <br> 各气孔周长的变异系数。 |
| 29 | `Stoma Angle CV` | 气孔方向角变异系数 | dimensionless / 无量纲 | CV of the numeric orientation angles in `[0°, 180°)`. <br> 对 `[0°, 180°)` 范围内的方向角数值计算变异系数。 |
| 30 | `Pore Proportion` | 孔隙面积占比 | dimensionless / 无量纲 | Sum of valid pore areas divided by image area, `ΣAₚ / Aᵢ`. <br> 有效孔隙面积之和除以图像面积，`ΣAₚ / Aᵢ`。 |
| 31 | `Pore Area CV` | 孔隙面积变异系数 | dimensionless / 无量纲 | CV of valid pore areas. <br> 有效孔隙面积的变异系数。 |
| 32 | `Pore Length CV` | 孔隙长度变异系数 | dimensionless / 无量纲 | CV of valid pore lengths. <br> 有效孔隙长度的变异系数。 |
| 33 | `Pore Width CV` | 孔隙宽度变异系数 | dimensionless / 无量纲 | CV of valid pore widths. <br> 有效孔隙宽度的变异系数。 |
| 34 | `Pore Perimeter CV` | 孔隙周长变异系数 | dimensionless / 无量纲 | CV of valid pore perimeters. <br> 有效孔隙周长的变异系数。 |

## 35–40. Dynamic traits / 动态性状

Enable **Sequence** under **3. Pre-processing** before starting **4. Batch Analysis**, then enter the interval between consecutive frames in minutes. Put frames from the same field of view in one folder. Each relative folder is treated as a separate time series, with frames sorted by filename in natural order, for example `frame_2` before `frame_10`. The software links stomata across consecutive frames using one-to-one centroid matching with distance and area checks. Traits 35–37 and 59 require a track of at least two matched frames. Traits 38–39 require at least three matched frames and the relevant pair of opening or closing intervals.

在 **3. Pre-processing** 中勾选 **Sequence**，启动 **4. Batch Analysis** 后输入相邻帧的时间间隔（分钟）。同一视野的连续帧放在同一文件夹。软件将各相对文件夹视为独立时间序列，按文件名自然排序，例如 `frame_2` 在 `frame_10` 之前。软件按质心距离进行相邻帧间的一对一匹配，并检查位移与面积变化。性状 35–37 和 59 至少需要连续匹配两帧。性状 38–39 至少需要匹配三帧，并符合连续开放或连续闭合的条件。

Let `Δt` be the frame interval in minutes. Pore-area velocity `v` is the change in pore area divided by `Δt`. For this velocity calculation, a tracked stoma with no associated pore is assigned a pore area of zero.

设 `Δt` 为相邻帧的时间间隔（分钟）。孔隙面积变化速度 `v` 等于孔隙面积差除以 `Δt`。计算该速度时，已追踪但没有配对孔隙的气孔，其孔隙面积取零。

| No. | Excel column | 中文名称 | Unit / 单位 | Calculation / 计算方法 |
| ---: | --- | --- | --- | --- |
| 35 | `Area Change Rate` | 气孔面积变化率 | px²/min | Signed change in complete stoma area between two matched frames, divided by `Δt`. <br> 按相邻匹配帧计算完整气孔面积差，再除以 `Δt`，保留正负号。 |
| 36 | `Length Change Rate` | 气孔长度变化率 | px/min | Signed change in stoma length between two matched frames, divided by `Δt`. <br> 按相邻匹配帧计算气孔长度差，再除以 `Δt`，保留正负号。 |
| 37 | `Width Change Rate` | 气孔宽度变化率 | px/min | Signed change in stoma width between two matched frames, divided by `Δt`. <br> 按相邻匹配帧计算气孔宽度差，再除以 `Δt`，保留正负号。 |
| 38 | `Opening Acceleration` | 孔隙开放加速度 | px²/min² | `(v_current − v_previous) / Δt` when both consecutive pore-area velocities are positive. <br> 连续两个时间区间的孔隙面积变化速度均为正时，计算 `(当前速度 − 上一速度) / Δt`。 |
| 39 | `Closing Deceleration` | 孔隙闭合减速度 | px²/min² | `(v_current − v_previous) / Δt` when both velocities are negative. A positive result indicates that the closure is slowing. <br> 连续两个时间区间的孔隙面积变化速度均为负时，计算 `(当前速度 − 上一速度) / Δt`。数值为正表示闭合速度的绝对值减小。 |
| 40 | `Rate Variation Coeff.` | 孔隙面积变化速率变异系数 | dimensionless / 无量纲 | CV of the absolute pore-area velocities. The image summary uses valid velocities for that frame, and the sequence summary pools valid velocities across frames. <br> 取孔隙面积变化速度的绝对值，再计算变异系数。图像表使用该帧的有效速度，序列表汇总使用各帧的有效速度。 |

In `batch_summary.xlsx`, traits 35–39 are means over valid measurements assigned to each frame. Trait 59 is a sequence-level value repeated on the rows for that sequence.

在 `batch_summary.xlsx` 中，性状 35–39 对每帧对应的有效测量值取平均。性状 59 是序列级结果，在同一序列各帧对应的行中重复显示。

## 41–52. Shape, orientation and opening / 形状、方向和开度性状

| No. | Excel column | 中文名称 | Unit / 单位 | Calculation / 计算方法 |
| ---: | --- | --- | --- | --- |
| 41 | `Stoma Circularity` | 气孔圆度 | dimensionless / 无量纲 | `4π × Aₛ / Pₛ²`. The continuous geometric value is 1 for a perfect circle. <br> `4π × Aₛ / Pₛ²`。理想圆的连续几何圆度为 1。 |
| 42 | `Stoma Eccentricity` | 气孔偏心率 | dimensionless / 无量纲 | `sqrt(1 − (b/a)²)` from a valid fitted ellipse, where `a` and `b` are its semi-major and semi-minor axes. Larger values indicate a more elongated fitted ellipse. <br> 根据有效拟合椭圆计算 `sqrt(1 − (b/a)²)`，`a`、`b` 分别为半长轴和半短轴。值越大，拟合椭圆越狭长。 |
| 43 | `Pore Circularity` | 孔隙圆度 | dimensionless / 无量纲 | `4π × Aₚ / Pₚ²` for the associated pore. <br> 对配对孔隙计算 `4π × Aₚ / Pₚ²`。 |
| 44 | `Pore Eccentricity` | 孔隙偏心率 | dimensionless / 无量纲 | Eccentricity of the ellipse fitted to the pore contour using the same formula as trait 42. <br> 对孔隙轮廓拟合椭圆，按性状 42 的公式计算偏心率。 |
| 45 | `Stomatal Opening Degree` | 单气孔相对开度 | dimensionless / 无量纲 | Pore area divided by the estimated guard-cell region area. A stoma with no associated pore contributes zero when its guard-cell area is positive. <br> 孔隙面积除以估算的保卫细胞区域面积。没有配对孔隙且保卫细胞区域面积大于零的气孔，其开度取零并纳入汇总。 |
| 46 | `Stoma Circularity CV` | 气孔圆度变异系数 | dimensionless / 无量纲 | CV of valid stoma circularity values. <br> 有效气孔圆度值的变异系数。 |
| 47 | `Stoma Eccentricity CV` | 气孔偏心率变异系数 | dimensionless / 无量纲 | CV of valid stoma eccentricity values. <br> 有效气孔偏心率值的变异系数。 |
| 48 | `Pore Circularity CV` | 孔隙圆度变异系数 | dimensionless / 无量纲 | CV of valid pore circularity values. <br> 有效孔隙圆度值的变异系数。 |
| 49 | `Pore Eccentricity CV` | 孔隙偏心率变异系数 | dimensionless / 无量纲 | CV of valid pore eccentricity values. <br> 有效孔隙偏心率值的变异系数。 |
| 50 | `Stoma Orientation Consistency` | 气孔方向一致性 | ° | Population standard deviation of numeric stoma orientation angles. Smaller values indicate less angle dispersion under this calculation. <br> 气孔方向角数值的总体标准差。按此算法，值越小，方向角离散程度越低。 |
| 51 | `Nearest Stoma Distance` | 最小气孔间距 | px | Minimum Euclidean distance among all distinct pairs of stoma centroids. At least two stomata are required. <br> 所有不同气孔质心两两欧氏距离的最小值。至少需要两个气孔。 |
| 52 | `Stomatal Opening Index` | 群体气孔开度指数 | dimensionless / 无量纲 | Total valid pore area divided by total complete stoma area, `ΣAₚ / ΣAₛ`. <br> 有效孔隙总面积除以完整气孔总面积，`ΣAₚ / ΣAₛ`。 |

Traits 29 and 50 use linear dispersion on the exported numeric angles. When many axes fall near the `0°`/`180°` boundary, these dispersion values can be large even when the axes are closely aligned.

性状 29 和 50 按导出的角度数值计算线性离散程度。若较多气孔的方向接近 `0°`/`180°` 分界，实际轴向相近的气孔也可能得到较大的离散值。

## 53–59. Spatial structure and dynamic range / 空间结构及动态幅度

| No. | Excel column | 中文名称 | Unit / 单位 | Calculation / 计算方法 |
| ---: | --- | --- | --- | --- |
| 53 | `Row Alignment Score` | 气孔行排列得分 | dimensionless / 无量纲 | `1 / (1 + r / d)`. Here `r` is the mean perpendicular residual to the estimated parallel rows and `d` is mean nearest-neighbor distance. The implementation estimates a common row direction from the stomatal axes and groups centroids by their perpendicular offsets. A value closer to 1 indicates tighter alignment at the given spacing. Interpret primarily in leaves with visible stomatal rows. <br> `1 / (1 + r / d)`。`r` 为质心到估计平行行线的平均垂直残差，`d` 为平均最近邻距离。软件根据气孔轴向估计共同的行方向，再按质心的横向投影分组。取值越接近 1，表示在相应间距下气孔排列越接近行线。主要适用于具有明显气孔行的叶片。 |
| 54 | `Stomatal Pore Index (SPI)` | 气孔孔隙指数 | dimensionless / 无量纲 | `(N / Aᵢ) × mean(Lg²)`, where `Lg` is the estimated guard-cell length of each stoma. Uses all retained stomata and the mean of the squared lengths. <br> `(N / Aᵢ) × mean(Lg²)`，`Lg` 是各气孔的保卫细胞长度估计值。先对每个长度平方再取平均，纳入全部保留的气孔。 |
| 55 | `Voronoi Cell Area` | Voronoi 单元面积 | px² | Mean area of valid Voronoi cells constructed from stomatal centroids and clipped to the image boundary. <br> 以气孔质心生成 Voronoi 单元，沿图像边界裁剪后，取有效单元面积的平均值。 |
| 56 | `Voronoi Area CV` | Voronoi 单元面积变异系数 | dimensionless / 无量纲 | CV of valid clipped Voronoi cell areas. Larger values indicate greater variation in cell area within the field of view. <br> 有效裁剪单元面积的变异系数。值越大，表示视野内单元面积差异越大。 |
| 57 | `Voronoi Homogeneity` | Voronoi 均匀度 | dimensionless / 无量纲 | `1 / (1 + CVᵥ)`, where `CVᵥ` is trait 56. A higher value indicates more uniform cell areas. <br> `1 / (1 + CVᵥ)`，`CVᵥ` 即性状 56。值越大，表示单元面积越均匀。 |
| 58 | `Coordination Number` | 平均相邻单元数 | count / 个 | Mean number of Voronoi neighbors per stoma, defined by shared Voronoi edges. <br> 每个气孔在 Voronoi 图中与其单元共享边的邻居数，再对所有气孔取平均。 |
| 59 | `Dynamic Range` | 气孔面积动态幅度 | px² | Maximum minus minimum complete stoma area along a valid track. Sequence and image summaries report the mean of these track-level ranges. <br> 对每条有效轨迹，以完整气孔面积的最大值减去最小值。序列表和图像表汇总列报告这些轨迹幅度的平均值。 |

Traits 55–58 require at least four stomata and a valid two-dimensional tessellation. The SPI calculation in trait 54 uses the guard-cell length convention described by Sack et al. (2003) and averages squared individual lengths in this implementation. [Sack et al. (2003)](https://doi.org/10.1046/j.0016-8025.2003.01058.x)

性状 55–58 至少需要四个气孔，并要求质心能够生成有效的二维 Voronoi 图。性状 54 沿用 Sack 等（2003）基于保卫细胞长度估算 SPI 的思路，软件采用个体长度平方的平均值。[Sack 等（2003）](https://doi.org/10.1046/j.0016-8025.2003.01058.x)

For trait 53, the common direction is the axial mean of the stomatal directions. The software uses the first PCA axis of the centroids if the axial mean is unavailable. It sorts the perpendicular offsets and starts a new row when the gap exceeds the larger of 1 px and 1.5 times the median valid stoma width. Each group of at least two centroids contributes residuals to its median-offset line. If no such group exists, one line is placed at the median offset of all centroids. The score requires at least two stomata and a positive mean nearest-neighbor distance.

性状 53 以气孔方向的轴向平均角作为共同行方向。无法获得轴向平均角时，使用质心坐标的 PCA 第一主轴。软件对质心的垂直投影位置排序，相邻位置之差超过 1 px 与有效气孔宽度中位数的 1.5 倍中的较大值时另起一行。每组至少包含两个质心时，以该组投影位置的中位数确定行线并计算残差。如没有满足条件的分组，则使用所有质心的投影中位数确定一条行线。该得分至少需要两个气孔，且平均最近邻距离须为正。

## Mapping the supplement to the software / 补充材料与软件口径对照

The 59 IDs follow Supplementary Table S1. Use the definitions above to reproduce the Windows software exports. Table S1 specifies calibrated physical units. The software exports pixel-based measurements. For recorded analyses, retain the software build, filtering settings, and any applied scale factor.

本说明沿用补充表 S1 的编号。复算 Windows 软件导出的结果时，使用上面的计算口径。补充表 S1 列出了标定后的物理单位，软件原始导出采用像素单位。记录分析时，请保留软件版本、过滤设置和所采用的标定系数。

| Trait / 性状 | Software export / 软件导出 | Supplementary description / 补充材料中的表述 |
| --- | --- | --- |
| 2 and 10 | Arc length of the closed contour. <br> 闭合轮廓弧长。 | Supplementary S1 describes contour-pixel counting for perimeter. <br> 补充材料 S1 的周长说明采用边缘像素计数。 |
| 50 | Population standard deviation of orientation angles, in degrees. <br> 方向角总体标准差，单位为度。 | The Table S1 definition uses “variance,” and the accompanying prose specifies standard deviation. <br> 表 S1 的定义写作“方差”，同一补充材料的计算说明写作“标准差”。 |
| 53 | Normalized residual to estimated parallel rows. <br> 采用到拟合平行行线的归一化距离。 | Supplementary S1 describes an inverse mean distance to a fitted line. <br> 补充材料 S1 写作到拟合行线的平均距离的倒数。 |
| 54 | Density multiplied by mean squared guard-cell length. <br> 气孔密度乘以保卫细胞长度平方的均值。 | The pore-area fraction described in Table S1 is exported as trait 30, `Pore Proportion`, under the image-area denominator. <br> 表 S1 对该项描述的孔隙面积占比，以图像面积为分母时，对应导出中的性状 30 `Pore Proportion`。 |
