# Gestalt案例基础数据集

本目录保存Gestalt案例的可转录基础数据与视觉编码记录。

## 当前数据文件
- [gestalt_proximity_case_register.csv](./gestalt_proximity_case_register.csv)：接近律案例元数据、来源、作者、平台、证据状态和许可状态。
- [gestalt_proximity_visual_encoding.csv](./gestalt_proximity_visual_encoding.csv)：接近律案例的视觉单元、字段、视觉通道、编码规则、感知含义与读者任务。
- [gestalt_similarity_case_register.csv](./gestalt_similarity_case_register.csv)：相似律案例元数据、来源、作者、平台、证据状态和许可状态。
- [gestalt_similarity_visual_encoding.csv](./gestalt_similarity_visual_encoding.csv)：相似律案例的视觉单元、视觉通道、编码规则、感知含义与读者任务。

## 数据规则
1. 一列只存一个字段；一个单元格只存一个值。多个标签可用分号分隔，但不得把多个实体拼成一个单元格。
2. 原作作者、平台发布者、Pinterest发布者分别记录，不得混为一人。
3. 未核验字段留空；不得根据图像风格猜测作者、日期、Pin ID或精确参数。
4. 区分图面直接观察、来源文字描述、分析推断和待验证信息。
5. 复现流程必须标注为推演，不得冒充原作者真实制作步骤。
6. 图片URL仅作为来源预览；不代表获得再发布、下载或商用许可。
7. 抽象构成案例若无真实量化数据，不得虚构数字数据集；应记录可辨识的图形单元和关系字段。
8. 新案例增加时，保持稳定的case_id，并同步更新案例索引与对应CSV。
9. 相似律数据记录应区分形状、尺寸、颜色、方向、纹理等视觉通道；若存在多个辅助线索，需在备注中注明，避免把接近或对齐作用混记为相似性。

10. 对兼具时间序列与Gestalt原则的案例，数据集应分开记录01主导数据逻辑与Gestalt辅助原则；不能因重复色彩、图形或版式而把编年型数据误判为相似律主导。
