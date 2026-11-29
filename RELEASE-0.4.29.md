# 释手 0.4.29 · 输入法模糊拼音与全形态中英文混输大幅升级

构建号 `20261129-133630`（UTC）。

- **标准模糊拼音与省点整句解码**　默认开启标准模糊拼音（`FuzzyPinyinConfiguration.standard`），完整覆盖平翘舌（`z↔zh`、`c↔ch`、`s↔sh`）、鼻边音与卷舌（`n↔l`、`r↔l`，不跨步传递为 `n↔r`）、唇齿与舌根合口呼（`fa↔hua`、`fan↔huan`、`fang↔huang`、`fei↔hui`、`fen↔hun`、`feng↔hong`、`fo↔huo`、`fu↔hu` 及 `hun↔feng`）、前后鼻音（`an↔ang`、`en↔eng`、`in↔ing`、`ian↔iang`、`uan↔uang`）与 `lu/nu → lv/nv` 省点拼写，支持单音节双特征及多音节整句模糊解码与前缀部分选词（如 `zidao → 知道`、`cifan → 吃饭`、`lusepingguo → 绿色苹果`、`womengzaijia → 我们在家`、`lushi → 律师`），同时结合现代词频与句对语料严格保护常用精确词句（如 `稀饭`、`四分钟`、`喂奶`、`买男装`、`看缰绳`、`三班班长`）不被误替换。
- **全形态无空格中英混合输入**　将中英混输从单一全拼 `中+英` 全面扩展为双向与三段式整词组装，原生支持 `英+中`（`apiwendang → API文档`、`pdfwenjian → PDF文件`、`gitfenzhi → Git分支`）、`中+英+中`（`yongswiftxie → 用Swift写`、`zaislacklishuo → 在Slack里说`、`wodeswiftwenjian → 我的Swift文件`、`bajsongaihaole → 把JSON改好了`）、简拼/模糊音前缀混输（`dcpdf → 导出PDF`、`zngit → 在Git`、`iyonapi → 调用API`）及 `'` 显式分界符（`api'wen'dang`、`git'ku → Git库`）；内置规范大小写词表扩充至 769 项，结合句法与搭配语料消歧同音中文片段并统一整词与分段上屏后的上下文锚点，同时保护 `难成功`、`吃辣`、`可以打包吗` 等纯中文词句不被短英文词劫持。
- **基准与回归验证**　在 1,014 条口语简拼、混输与纠错基准中，首选命中净增 **`+101 / -0`**（`560 → 661`，`+9.96 pp`，零排名回退），其中 200 条开发者双语混输用例实现 **100%（200/200）空格首选**；输入法 1,056 项 Release 回归测试与主程序测试全绿。

打开「设置 → 关于释手 → 检查更新」即可安装本版并复用本机模型。
