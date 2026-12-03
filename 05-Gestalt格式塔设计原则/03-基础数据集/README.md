# Gestalt案例基础数据集

本目录保存Gestalt案例的可转录基础数据与视觉编码记录。

## 当前数据文件
- [gestalt_proximity_case_register.csv](./gestalt_proximity_case_register.csv)：接近律案例元数据、来源、作者、平台、证据状态和许可状态。
- [gestalt_proximity_visual_encoding.csv](./gestalt_proximity_visual_encoding.csv)：接近律案例的视觉单元、字段、视觉通道、编码规则、感知含义与读者任务。
- [gestalt_similarity_case_register.csv](./gestalt_similarity_case_register.csv)：相似律案例元数据、来源、作者、平台、证据状态和许可状态。
- [gestalt_similarity_visual_encoding.csv](./gestalt_similarity_visual_encoding.csv)：相似律案例的视觉单元、视觉通道、编码规则、感知含义与读者任务。
- [gestalt_good_continuation_case_register.csv](./gestalt_good_continuation_case_register.csv)：良好连续律案例元数据、01/02分类、来源与证据状态。
- [gestalt_good_continuation_module_inventory.csv](./gestalt_good_continuation_module_inventory.csv)：良好连续律案例的模块结构与路径证据。
- [gestalt_good_continuation_visual_encoding.csv](./gestalt_good_continuation_visual_encoding.csv)：良好连续律案例的路径、节点、符号和视觉通道。
- [gestalt_common_fate_case_register.csv](./gestalt_common_fate_case_register.csv)：共同命运律案例登记及分类/证据边界。
- [gestalt_common_fate_module_inventory.csv](./gestalt_common_fate_module_inventory.csv)：共同命运律案例的模块、视图和关系线索。
- [gestalt_common_fate_visual_encoding.csv](./gestalt_common_fate_visual_encoding.csv)：共同命运律案例的视觉单元、方向/连接线索和证据置信度。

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
11. 共同命运律案例须记录共同变化/运动对象、方向、节奏、动态证据或静态方向暗示；无箭头、无运动对象时降低置信度。
12. 连接线只证明图面存在连接，不自动证明共同运动、因果、流向或路径功能；良好连续律、连接律和共同命运律应分开编码。
13. 对空间关系示意图，区分空间位置/邻接、关系边和可能的通行路径；没有比例尺时不得推断真实尺寸或空间测量值。

## 良好连续律数据补充规则
1. 区分平滑连续路径、普通连接线、方向箭头和真实因果关系；不得把所有箭头都记为良好连续律。
2. 记录起点、终点、路径节点、方向、连续性/中断情况和读者追踪任务。
3. 若以多个主题模块组成整体，先判01主导数据逻辑，再按现有17项标签判断02表现类型；Gestalt原则不属于02标签。
4. 只有图面可辨识的模块信息和视觉单元才进入基础数据；模糊文字、来源和统计口径留空。

## G-GC-002 数据记录说明
- G-GC-002是四阶段项目步骤模板，新增记录位于三份良好连续律CSV中。
- 该图的连续路径没有箭头；阶段顺序由01—04编号与模块布局共同表达。
- 四个红色圆形是重复的阶段锚点，不是已知的数值气泡；不录入面积数值或精确色值。
- “Lorem ipsum”属于占位正文，不转录为项目真实内容。
- 01编年型判断基于明确的阶段先后推进，而不是仅凭数字编号；02主标签为流程图型（Process）。

## G-CF-001 数据记录说明
- 本案例建立登记表、模块清单和视觉编码表三份CSV。
- 左侧圆形节点和右侧平面房间区域分别记录；黑色虚线与深红色路径分开记录。
- 红色路径无明确箭头或运动对象，共同命运仅作为待验证的静态方向暗示；连接律/良好连续律证据更直接。
- 房间大小、圆形大小、颜色深浅、房间实际面积、比例、路径功能与方向均未核验，不得补造。
- 01地理图形型仅指室内空间关系/邻接的空间逻辑应用，不代表地理地图或真实测绘图。


## G-CF-002 数据记录说明
- 案例为Gapminder国家发展动态气泡图，当前截图显示2007年；界面时间滑块标示1962—2017。
- 图面明确标注X轴GDP per Capita、Y轴Life Expectancy、气泡大小Population、颜色Region；坐标轴为log scales。
- 右侧控件列出可切换指标：Life Expectancy、Births per Women、Child Survival %、GDP per Capita；国家名称可切换显示。
- 当前截图只提供单帧视觉证据；不得从单帧推断国家运动方向、速度或同步性。共同命运证据需跨帧播放核验。
- 不从气泡像素反推精确国家数值；国家—年份原始数据表需从可核验来源另行获取。


## 共同区域律数据集
- [gestalt_common_region_case_register.csv](./gestalt_common_region_case_register.csv)：共同区域律案例元数据、出处、证据状态及授权状态。
- [gestalt_common_region_module_inventory.csv](./gestalt_common_region_module_inventory.csv)：案例中的容器、卡片、看板和面板模块。
- [gestalt_common_region_visual_encoding.csv](./gestalt_common_region_visual_encoding.csv)：边界、背景、容器、内部元素及区域间隔的视觉编码。
- 对来源图像无法直接访问的案例，CSV明确记录“待复核”，不虚构边框、颜色、数量、坐标或内容。
- UX界面示例不强制套用01五类与02标签；若不是信息图作品，记录“不适用”。

- [gestalt_connectedness_case_register.csv](./gestalt_connectedness_case_register.csv)：连接律案例元数据与证据边界。
- [gestalt_connectedness_node_inventory.csv](./gestalt_connectedness_node_inventory.csv)：可辨识节点/领域的有限转录。
- [gestalt_connectedness_edge_inventory.csv](./gestalt_connectedness_edge_inventory.csv)：图面可见关系带的有限观察记录；未核验边端点和语义留空。
- [gestalt_connectedness_visual_encoding.csv](./gestalt_connectedness_visual_encoding.csv)：连接律案例视觉单元、通道与编码规则。

## G-CON-001 数据记录说明
- 本例依据用户上传的静态低分辨率图像建立观察数据，不是完整的原始研究数据集。
- 五个宏观领域标签可直接转录；概念节点仅录入当前可辨识的部分文本，低置信度字段标注待核验。
- 关系带的存在、连续形态和颜色差异可观察；起止节点、关系语义、方向性、因果性及颜色图例均未核验。
- 不从节点大小推断权重，不把静态色带写成真实流动，不把交叠自动解释为关系汇合。
- 图像二进制未上传仓库，作者、出处与许可状态未核验。

- G-CON-002新增记录已追加至连接律四份CSV：案例登记、节点清单、关系类别/边清单、视觉编码表。
- G-CON-002节点清单依据原始论文Figure 1及其文字说明作部分转录，并非完整节点库。
- G-CON-002边清单以来源明确的关系类别和颜色图例为主；关系代码全称、每条边的具体起止节点，以及未分类黑色连线语义未核验时留空。
- 来源论文说明Gigamap采用设计迭代，并整合不同类别、图形表达、媒介与混合方法；本案例逐步复现流程仍标注为分析推演，不能冒充作者公开的逐步操作流程。



## 闭合律数据集
- [gestalt_closure_case_register.csv](./gestalt_closure_case_register.csv)：闭合律案例身份、来源、01/02分类、闭合证据、证据状态和授权状态。
- [gestalt_closure_visual_encoding.csv](./gestalt_closure_visual_encoding.csv)：闭合律案例的图形单元、视觉通道、编码规则、感知含义和读者任务。
- [gestalt_closure_unit_inventory.csv](./gestalt_closure_unit_inventory.csv)：两例可辨识的图形/信息单元清单。
- 两例均无可核验的数值型底层数据；本组CSV记录视觉单元与组织关系，不虚构数值、点数、坐标、色值、缺失比例或识别率。
- G-CL-001原始作者/发布日期待核验；教材PDF中的图像说明不能替代原始发布证据。
- G-CL-002作者归属以演示PDF资料为依据；PDF上传路径中的日期不等于原始创作日期。
- 图片预览链接不等于图片二进制已上传，也不代表获得转载或商用许可。



## 对称律数据集
- [gestalt_symmetry_case_register.csv](./gestalt_symmetry_case_register.csv)：对称律案例身份、01/02分类、作者/平台、来源、数据源、对称证据和授权状态。
- [gestalt_symmetry_visual_encoding.csv](./gestalt_symmetry_visual_encoding.csv)：对称律案例的视觉单元、字段、视觉通道、编码规则、感知含义与读者任务。
- [gestalt_symmetry_unit_inventory.csv](./gestalt_symmetry_unit_inventory.csv)：两例可辨识的图形、轴线、标签和图表单元。
- G-SYM-001为教学示意图，无数值型数据；只记录三角形、轴线、轮廓和对照标签，不虚构几何参数。
- G-SYM-002使用UN World Population Prospects 2017（Medium Variant）；本次只转录可观察的视觉结构，不从像素反推人口数值，也不把2017数据版本称为最新预测。
- 对称结构只表示可比较的对应关系，不代表两侧数值相等；数据差异必须保留。
- G-SYM-001作者/首发日期与许可状态待核验；G-SYM-002的OWID自制可视化按CC BY署名，底层第三方数据另行遵循来源许可。


## 平行律数据集
- [gestalt_parallelism_case_register.csv](./gestalt_parallelism_case_register.csv)：平行律案例身份、来源、01/02适用性、方向证据和授权状态。
- [gestalt_parallelism_visual_encoding.csv](./gestalt_parallelism_visual_encoding.csv)：平行律案例的视觉单元、方向/斜率、形状、颜色、间距、感知含义和读者任务。
- [gestalt_parallelism_unit_inventory.csv](./gestalt_parallelism_unit_inventory.csv)：两例可辨识的条形组、方向组、背景与署名单元。
- 两例均为抽象教学示意图，没有真实量化数据；CSV记录可观察的视觉单元和关系，不虚构角度、坐标、尺寸、精确条形数量或色值。
- 平行律的主要证据是多条线状单元之间的共同方向/斜率关系；颜色、形状和接近仅作为辅助线索单独记录。
- 静态条形的方向只表示朝向，不代表运动、流向或共同命运；需要动态证据才能判断共同运动。
- 01五类和02现行17项标签对纯Gestalt原理教学示意图记录为“不适用”，不新增伪分类。
- Lyssna与Maze图像均保留来源链接；个人插画作者、Pinterest Pin与独立许可未核验，图片未复制到仓库。


## 图底关系数据集
- [gestalt_figure_ground_case_register.csv](./gestalt_figure_ground_case_register.csv)：图底关系案例元数据、来源、作者、01/02分类及证据/授权状态。
- [gestalt_figure_ground_visual_encoding.csv](./gestalt_figure_ground_visual_encoding.csv)：主体、背景、轮廓、对比、细节与读者任务的视觉编码。
- [gestalt_figure_ground_unit_inventory.csv](./gestalt_figure_ground_unit_inventory.csv)：两个案例可辨识的主体、背景、边界与过渡单元清单。

## 图底关系数据记录补充规则
1. 每案分别记录Figure、Ground、主体/背景边界及边界归属，不可只写“前景与背景有对比”。
2. 记录图底分离的具体线索：轮廓、明度、色彩、面积、包围、纹理/细节密度、遮挡、阴影、羽化或负空间；指出主导线索与辅助线索。
3. 记录图底关系属于稳定、可逆或模糊，并说明是否符合读者任务；未测试的感知效果标为分析推断。
4. 负空间可以作为背景形状参与识别；若正负形可互换，记录双重阅读，不擅自指定唯一主体。
5. 羽化/阴影/光晕属于视觉效果，不可编码为真实缓冲区、边界不确定性或测量数据。
6. 地图案例需保留必要的地理上下文；背景降噪不等于删除空间定位信息。
7. 对比度是图底线索之一，不等于图底关系本身；需明确读者究竟把哪个对象识别为图。
8. 若同时存在共同区域、相似、接近或闭合，分别记录各原则的证据，不互相替代。
9. 没有真实数值的数据案例，只记录可辨识视觉单元和关系，不制造数值型基础数据集。

- [gestalt_pregnanz_case_register.csv](./gestalt_pregnanz_case_register.csv)：良好形态原则案例元数据、01/02分类、来源与证据状态。
- [gestalt_pregnanz_visual_encoding.csv](./gestalt_pregnanz_visual_encoding.csv)：简化前后图表的视觉单元、通道、编码规则、感知含义与读者任务。
- [gestalt_pregnanz_unit_inventory.csv](./gestalt_pregnanz_unit_inventory.csv)：案例中可辨识图形单元与信息角色清单。

## 良好形态原则数据补充规则
1. 记录简化前的复杂性来源、实际简化操作、保留信息、整体结果和读者任务，不以“简洁/美观”作为充分分析。
2. 区分排序、分组、接近、相似、对齐、对称、闭合、连续和图底等具体机制；它们可共同支持良好形态，但不能互相替代。
3. 不得为追求简洁而删除必要的数据字段、单位、类别标签、异常值、来源或不确定性说明。
4. 没有真实主题数据的抽象教学示意图，01主类可记“不适用”；02只能使用现行17项正式标签。
5. 未经用户测试，不把认知负担降低、识别更快或记忆提升写成已验证结论；应标注为设计推断/待验证假设。
6. 简化前后对照应记录两版之间实际改变的变量；若同时改变排序、颜色、间距和形状，不应将效果归因于单一线索。
