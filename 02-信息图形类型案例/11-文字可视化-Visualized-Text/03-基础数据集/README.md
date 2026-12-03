# Visualized-Text基础数据集

本目录汇总文字可视化案例的登记、可辨识基础数据和视觉编码。案例级CSV保留在各案例目录。

## 文件
- [visualized_text_case_register.csv](./visualized_text_case_register.csv)：案例来源、01/02分类、文字承担的图形角色和数据限制。
- [visualized_text_data.csv](./visualized_text_data.csv)：跨案例基础数据转录。定性/序数等级与真实数值分开。
- [visualized_text_visual_encoding.csv](./visualized_text_visual_encoding.csv)：字体属性、文本内容、空间位置、路径/区域及其数据映射。

## 数据质量约束
- VT-001只记录六个月顺序与字号等级；没有糖摄入量、单位或样本测量数据，不能反推数值。
- VT-002底层空间来源为OpenStreetMap；本次不完整转录图1的所有街道/区域名称，因此保留not_transcribed，不补造地图要素。
- 论文提到的字号、颜色、字重主题映射属于方法能力；除非图例/图面确认，不将其写成Chicago Fig.1已经编码的人口、交通或犯罪数值。
- 文字内容、字体参数、文字空间位置三者分别记录；不可把装饰性字体变化误当作数据变量。
- 图片/论文可访问不等于取得图像转载许可；未授权核实不上传图像二进制。
