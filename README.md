# 口袋刷题题库

medical.json 为默认医学题库，2027-01-01 版共 3431 题，全部带答案、解析、核心机制和易错辨析。包含病理学 254 题（14 章）、病理生理学 620 题（18 章）、药理学 2557 题（50 章）。不含隔离待核题。

QP-20270101 记录项目所有者对收录全部可练题和解析、供同学免费使用的确认。[直接打开口袋刷题](https://wangpx2006.github.io/QuizPocket/)，也可查看[应用源码](https://github.com/wangpx2006/QuizPocket)。源码的许可不覆盖题库。demo.json 为独立的 12 道原创计算示例题，编号 QP-DEMO-01，不随默认构建发布。

## 更新

复制 demo.json 的格式，在独立文件中维护获准分发的内容。每道题的 id 全库唯一且长期固定，内容变化就递增 version，同时更新 edition。A 为普通单选，B 为共用选项题，须提供 groupId。可选 material 为共用材料。

确认题干、选项、解析和材料的传播范围，保存授权依据。只有已审校并在目标范围内获准的题才能填写 reviewed 为 true、status 为 active、distribution 为 approved 和对应的 permissionRef 编号。review、待核和未授权内容不要提交。授权原件保存在库外。编号只供构建前核对，不进应用。

在相邻的 QuizPocket 源码目录执行 node build.mjs 即可打包。公开发布前另行复核实际输出和授权范围。
