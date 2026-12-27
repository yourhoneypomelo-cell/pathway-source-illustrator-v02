## 可编辑布局与导出

先读真实工作单、原图和可用数据。要保源编辑时跳过新建布局，使用下方保源方案。新建关系图时可在工作目录写 plan.json。下方为自拟的标识示例，真实任务用原件中的关系、位置和依据。

~~~json
{"title":"Source review","nodes":[{"id":"s","label":"Source","cell":[0,0],"source":"demo p.1"},{"id":"v","label":"View","cell":[1,0],"tone":"teal","source":"demo p.2"}],"edges":[{"from":"s","to":"v","end":"arrow","label":"read","source":"demo p.2"}],"legend":"Arrow = reading order","dpi":300}
~~~

在 /app/work 下运行以下命令。用新的目标目录和前缀，保留旧版。

~~~sh
python3 /skills/weekly-skill/scripts/layout.py plan.json view
python3 /skills/weekly-skill/scripts/chart.py view/export.json final
~~~

得到可编辑的 view/layout.svg 和含坐标、来源及警告的 view/layout.json。导出成功后核对 final.svg、final.png、final.pdf 与 final.audit.json。只提交任务要求的文件，核对实际像素和可编辑文字。检查输入和导出件之间的比例、线端和图例对应。画框只是底稿，若题目需要实物轮廓、面板、数据标记或曲线，在 SVG 内分组绘制真实几何。先完成内容，再统一版面。不要用两个框的例子冒充正式结果。

节点 cell 为从零开始的列和行，也可写 xy 绝对坐标。node_width 可统一调整宽度。tone 取 blue、teal、gold、coral、slate。每个节点和边填写 source 真实位置。边 end 可以是 arrow、bar、line、both。方向由 from 和 to 决定，虚线用 dashed。ports 的两个字母分别是起点和终点端口，L/R/T/B 代表左、右、上、下。via 是有序拐点数组，label_xy 可调整边注。节点重叠会停止，边穿过节点会提示。警告不覆盖文字或线条间的所有碰撞。

### 保源编辑

在本案工作副本上用 chart.py --inspect 源图.svg 查找图元，再按 [局部编辑和数据绑定](chart.md) 写 svg 和 edits 配置。保留未修改图元、图层、id、线宽、字体、尺寸和坐标系，只做授权改动。若没有改动，只需写含 svg 路径及 dpi 的配置。禁止外部链接和执行嵌入指令。生成版与编辑版分开留存。校对输出图，不凭导出命令成功声明版面正确。

可用 font_family 指定本地已安装的中文字体族名。核对 layout.json 的 font_family、warnings 和 PNG 中的真实汉字，出现空框就换字体并重新导出。

## 本题操作

把每条线的两端回查到材料，注意实体与类别、不同区室和不同来源条件。原件没有支持的连接不画成事实。保留可编辑图层及文字，核对标签与线端是否被遮挡。仅呈现已有图示，不推导新的干预方式、实验操作或生物体改造建议。

重点留意标签相同却指不同对象，把相关性画成确定的有向作用。

验收时，将一个区室边界两侧的标识和图例逐项对回原图。
