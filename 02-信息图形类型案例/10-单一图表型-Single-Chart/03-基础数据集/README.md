# Single-Chart基础数据集

本目录汇总单一图表型案例的登记信息、图表数据与视觉编码。案例级原始文件仍保留在各自文件夹中；此处为跨案例分析提供统一结构。

## 文件
- [single_chart_case_register.csv](./single_chart_case_register.csv)：案例编号、来源、01/02分类、图表类型和数据质量说明。
- [single_chart_data.csv](./single_chart_data.csv)：跨案例数据表，统一记录类别/对象、数值、单位、次级属性、转录状态和置信度。
- [single_chart_visual_encoding.csv](./single_chart_visual_encoding.csv)：跨案例视觉编码表，记录视觉单元、通道、字段映射、编码规则和证据状态。

## 数据原则
- SC-001数据由Visme指南对Statista/Emporis图表的文字转录而来，未独立核验Emporis原始历史数据。
- SC-002数据由NHSDC会议讲义示例转录；百分比分母与营养数据原始来源未注明。
- SC-002未命名剩余扇区83%是根据图面已列四项计算的派生值，不是图面直接标注。
- 不可将图面演示数据等同于已验证的原始统计事实。
- 未知字段留空或使用not_shown；不根据图形面积/像素反推未标注数值。
