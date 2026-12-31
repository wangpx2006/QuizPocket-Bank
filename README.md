# 口袋刷题示例题库

本仓只收录本项目原创的 12 道计算示例题与解析，编号 QP-DEMO-01。已复算答案并核对解析。仅作为本地演示和测试用，公开分发及内容许可待项目所有者确认。应用源码许可不适用于题库。

## 更新

复制 demo.json 的格式，在独立文件中维护获准分发的内容。每道题的 id 全库唯一且长期固定，内容变化就递增 version，同时更新 edition。A 为普通单选，B 为共用选项题，须提供 groupId。可选 material 为共用材料。

确认题干、选项、解析和材料的传播范围，保存授权依据。只有已审校并在目标范围内获准的题才能填写 reviewed 为 true、status 为 active、distribution 为 approved 和对应的 permissionRef 编号。review、待核和未授权内容不要提交。授权原件保存在库外。编号只供构建前核对，不进应用。

在相邻的 QuizPocket 源码目录执行 node build.mjs ../QuizPocket-Bank/demo.json 即可打包。公开发布前另行复核实际输出和授权范围。
