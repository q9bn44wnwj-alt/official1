# 校内题库与组卷系统技术说明文档（完整版·最终定稿）
## 一、项目概览
### 1.1 目标
建设校内题库及组卷系统，功能高度仿组卷网（zujuan.xkw.com），兼顾出版系统（方正书版）、Word 导入/显示、题目图片预览、源代码显示。
### 1.2 功能覆盖率
组卷网 98% + 校内自定义功能 2%（源代码显示、高亮规则、Word + 方正双格式兼容）。
### 1.3 技术栈
- 前端：Vue 3 + Node.js + Vue Router + Pinia/Vuex
- 后端：Spring Boot 3.x + MySQL / MariaDB
- 端口：1071
- UI 框架：Element Plus / Naive UI
- 富文本编辑器：Quill / WangEditor（公式、图片、文本）
- Word 解析 / XML 渲染：mammoth.js/docx4j /python-docx
- PDF 导出：jsPDF /pdfmake
- 公式渲染：MathJax / KaTeX
- 认证：JWT（与 HR 系统共用密钥 ukc8BDbRigUDaY6pZFfWus2jSH）

## 二、系统架构
### 2.1 前端（Vue.js SPA）
```plaintext
├── 登录鉴权（对接HR系统）
├── 教师首页（数据概览）
├── 题库管理
│   ├── 题目列表页（XML渲染/图片/源代码）
│   ├── 新增/编辑题目页
│   └── 批量导入页
├── 组卷中心
│   ├── 智能组卷页
│   ├── 手动组卷页
│   ├── 细目表组卷页
│   └── 试卷编辑页
├── 试卷管理
│   ├── 我的试卷
│   └── 试卷导出（Word/PDF/答题卡/打印）
├── 作业/考试（可选）
└── 个人中心
```
### 2.2 后端（Spring Boot 端口 1071）
```plaintext
├── Controller 层
│   ├── AuthController（对接HR系统鉴权）
│   ├── QuestionController
│   ├── PaperController
│   ├── UserController
│   └── HighlightController
├── Service 层
│   ├── QuestionService（含Word转XML解析逻辑）
│   ├── PaperService
│   ├── HighlightService
│   └── AuthService（HR系统token验证）
├── Repository 层
│   ├── QuestionRepository
│   ├── PaperRepository
│   └── UserRepository
└── 数据库 MySQL
    ├── 用户表（role, username, password, hr_user_id）
    ├── 题库表（题干 XML/图片/知识点/分值/题型/难度/源代码）
    ├── 试卷表（题目 ID 列表、总分、生成时间、类型）
    ├── 试卷模板表
    └── 日志表
```

## 三、数据库设计（核心表）
| 表名 | 核心字段 | 说明 |
|------|----------|------|
| users | id, username, hr_user_id, role, created_at | 系统用户（关联 HR 系统用户 ID） |
| questions | id, title_text, images[], knowledge_points, difficulty, type, score, xml_url, word_url, fbd_dir, source_code_url, version, uuid | 题库题目（新增 version 记录 XML 版本、uuid 用于版本追溯） |
| papers | id, name, type, total_score, question_ids (JSON), template_id, created_by, created_at | 试卷信息 |
| paper_templates | id, name, subject, type, structure(JSON) | 试卷模板，支持题型比例、分值、难度 |
| logs | id, user_id, action, timestamp, ip | 操作日志（新增ip字段） |
| settings | id, name, value | 系统全局配置（含统一色系） |

## 四、前端全局调色方案
```javascript
// src/styles/theme.js
export const theme = {
  primary: '#3B82F6', // 蓝色（按钮/高亮）
  secondary: '#FFFFFF', // 白色背景/文字
  highlight: '#1E40AF', // 深蓝用于选中/高亮
  text: '#000000', // 黑色文本
  codeBackground: '#1E1E1E', // 源代码窗口背景
  codeFont: 'CR-BD',
};

// 修改 color 系统：
function setThemeColor(newColors) {
  Object.assign(theme, newColors);
  document.documentElement.style.setProperty('--primary', theme.primary);
  document.documentElement.style.setProperty('--secondary', theme.secondary);
}
```
所有组件按钮、背景、源代码窗口颜色统一从 theme 调用，可随时全局修改色系。

## 五、核心页面及功能
### 5.1 登录鉴权（对接 HR 系统）
- 无本地登录 / 注册页面，全部通过 HR 系统鉴权
- 前端首次访问自动检查本地 token，无 token 则跳转 HR 系统登录页
- 登录成功后通过回调地址获取 token，验证并存储到本地
- 所有接口请求自动携带 token，后端统一验证有效性

### 5.2 题库管理
#### 5.2.1 题目列表页
- 功能：XML 结构化渲染显示、图片预览（题目上传时自动解析）
- 操作按钮：预览 / 编辑 / 加入试卷 / 查看源代码（书版代码） / 收藏
- 批量操作：批量选择、多选删除或加入试卷
- 筛选条件：学段 / 学科 / 教材 / 章节 / 知识点 / 题型 / 难度 / 来源、质量标签（真题 / 模拟题 / 原创题 / 改编题）、考频标签（高频考点 / 低频考点）、易错标签（易错题 / 混淆项题）、关键字搜索（题干、标签）
- 统计信息：知识点覆盖率、已加入试卷数量、难度分布

#### 5.2.2 新增 / 编辑题目页
- Word 上传 → CDN 存储 → 后端解析生成 XML → 数据库保存 URL
- 可编辑题干、分值、知识点、题型、难度
- 单独上传框上传方正书版文件（与 XML 对应同一道题，仅格式不同）
- 支持图片 / 音频 / 视频附件管理（自动关联到 XML 文件）
- 自动生成 XML 预览，公式通过 MathJax/KaTeX 渲染
- 版本管理：每次上传新 Word 文件生成新 XML，保留历史版本，支持回滚
- 题目序列号：系统自动生成15位唯一标识（YYYYMM + 学段码 + 学科码 + 顺序号），只读不可修改

#### 5.2.3 批量导入页
- 支持批量导入 Word 文件，自动批量解析生成 XML
- 支持批量上传方正书版文件，关联对应题目 XML
- 自动识别题目知识点、题型、难度等元数据
- 批量上传时每一项为单独题目，zip 文件需检查是否含.fbd 文件，无则报错

### 5.3 试题篮（核心过渡功能）
#### 5.3.1 核心定位
试题篮是临时存放选中题目的 “中转站”，连接题库检索与正式组卷两大环节，支持用户在筛选题目后先暂存目标试题，再统一进行组卷操作，提升组卷效率。
#### 5.3.2 题目添加方式
- 单题添加：题库列表每道题目右侧设「加入试题篮」按钮，点击后状态变为「已加入」，防止重复添加
- 批量添加：勾选多道题目，通过「批量加入试题篮」功能一次性存入
#### 5.3.3 试题篮内操作
- 题目预览：基于 XML 结构化渲染预览题干、题型、难度、知识点、来源（真题 / 模拟题 / 原创题）等信息
- 题目管理：支持删除单题 / 批量删除、拖拽调整题目顺序
- 组卷转化：点击「生成试卷」直接导入手动组卷界面；支持一键清空试题篮
- 跨会话保存：内容云端临时保存（默认 24-48 小时），跨设备登录仍可查看

### 5.4 组卷功能
#### 5.4.1 手动组卷页
- 左侧题库 / 试题篮拖拽题目加入右侧试卷题目卡片区（基于 XML 渲染题目）
- 拖拽排序 / 修改分值 / 替换题目
- 支持 XML 渲染 / 图片 / 查看源代码（书版代码）显示
- 批量操作：选择多题加入试卷
- 题型 / 知识点实时统计
#### 5.4.2 智能组卷页
- 输入规则：题型数量、分值、难度比例、知识点覆盖、章节覆盖
- 难度精准调控：逐题难度微调、难度曲线生成（可视化展示试卷难度分布）、适配地区考情（新课标卷 / 自主命题）
- 防作弊设置：题目乱序、选项乱序（选择题 ABCD 顺序打乱）
- 自动解析 XML 中的题型 / 知识点 / 难度信息，生成试卷并进入编辑页
#### 5.4.3 细目表组卷页
- 表格输入题型 / 知识点 / 数量 / 分值 / 难度
- 校验总分与规则
- 可导出 Excel / PDF 作为标准细目表
#### 5.4.4 试卷模板管理
- 模板内容：题型比例、分值、难度规则、知识点规则
- 模板复用：基于模板快速生成多套试卷
- 个性化设置：自定义试卷标题、副标题、学校 Logo、页眉页脚
#### 5.4.5 组卷历史与版本对比
- 保存多次组卷版本记录，支持对比不同版本题目差异、分值变化
- 一键恢复历史版本
#### 5.4.6 题目推荐
- 根据 XML 解析的知识点和难度推荐题目
- 最近使用、收藏夹推荐（收藏夹支持按知识点 / 题型 / 难度分类管理）
- 基于用户组卷习惯的个性化题目推荐

### 5.5 试卷编辑页
- 基于 XML 完整渲染题目卡片（XML / 图片 / 查看源代码（书版代码）按钮）
- 拖拽调整题序，分值可编辑，替换题目
- 统计试卷分布（题型、难度、知识点覆盖）
- 支持多教师协作编辑（设置只读 / 可修改权限，实时同步修改记录）

### 5.6 试卷管理
#### 5.6.1 试卷基础操作
- 历史组卷试卷列表、筛选、搜索
- 试卷预览（XML 渲染）与编辑
- 批量操作：复制试卷、删除、导出多套
#### 5.6.2 试卷导出页
- 导出格式：Word / PDF / 答题卡 / 教师版 / 学生版
- 打印功能：双面打印、答题卡裁剪线、纸张大小 / 排版方向设置（A4/16 开，横排 / 竖排）
- 导出精细化设置：选择是否显示解析 / 答案、是否保留题号
- 导出逻辑：基于 XML 内容渲染到 Word 模板 / PDF，保持原始排版和公式样式
- 出版兼容导出（调用方正书版 fbd 文件 + TXT + EPS + TIF）
#### 5.6.3 题目统计
- 按题型、难度、知识点覆盖率统计（基于 XML 解析的元数据）
- 自动生成答题卡信息

### 5.7 作业 / 考试（可选功能）
- 在线作业布置、考试生成及答题统计
- 答题卡智能批改：客观题自动批改、主观题人工批改 + 评分标准参考
- 作答统计与分析：正确率、知识点掌握情况、错题记录、个人薄弱知识点图谱、班级学情对比、高频错误类型分析
- 错题自动归集到个人错题本，推送针对性复习建议和题目
- 离线模式：支持离线下载试卷 / 题目（XML 格式），个人组卷数据、错题本自动云备份

### 5.8 系统辅助功能
#### 5.8.1 用户管理
- 角色体系：通过 HR 系统返回的用户信息自动匹配（教师、管理员、学生）
- 权限控制：题库 / 试卷 / 导出权限精细化管控；编辑 / 删除题目仅对总编室（01）、编辑部（15）、考试开发中心组（07）成员开放
#### 5.8.2 日志管理
- 覆盖题目操作日志（含 XML / 书版文件上传记录、上传人、时间、IP）、试卷生成日志、导出日志全流程记录
#### 5.8.3 高亮与源代码显示
- 查看源代码功能仅展示方正书版代码（非 XML），支持 BP / 括号 / 特殊符号高亮（详见本文档第六部分）
- XML 仅用于前端渲染和组卷，不作为源代码展示
#### 5.8.4 文件管理
- XML 文件、方正书版文件、图片 / 音频 / 视频附件统一通过 CDN 管理
- 存储目录规范（核心升级）：
| 类型 | 存储路径 | 说明 |
|------|----------|------|
| XML 文件 | cdnqust/<年份>/<年级>/<学科>/<题目序列号>/docx/document.xml | 解析后的结构化题目内容，前端渲染与组卷使用 |
| 图片附件（docx） | cdnqust/<年份>/<年级>/<学科>/<题目序列号>/files/docx/img1.jpg | Word 中的图片，XML 中记录 URL |
| 方正书版文件 | cdnqust/<年份>/<年级>/<学科>/<题目序列号>/fbd/<题目>.txt | 书版源代码文件，由.fbd 转换而来，用于查看源代码功能 |
| 图片附件（fbd） | cdnqust/<年份>/<年级>/<学科>/<题目序列号>/files/fbd/<附件>.jpg|.eps|.tif | 书版 zip 中的附件 |
- 核心说明：XML 和方正书版文件对应同一道题，仅格式不同；XML 用于渲染和组卷，书版文件用于源代码查看
#### 5.8.5 全局配置
- 支持统一修改按钮、背景、源代码窗口等全局主题色
- 同步教材与学段适配：严格匹配各版本教材（人教版 / 北师大版 / 苏教版）和学段年级
#### 5.8.6 资源共享与生态
- 校本题库管理：上传自建校本题库（Word/XML/ 书版格式），设置私密 / 公开权限
- 资源共享：平台内共享优质试卷，形成校际资源交流生态
#### 5.8.7 系统服务与支持
- 帮助中心：内置常见问题知识库、在线客服实时咨询
- 教师培训教程：智能组卷技巧、系统操作指南等

### 5.9 题目上传与审核系统
#### 5.9.1 题目唯一序列号规则（系统自动生成）
- 序列号结构（15 位）：YYYYMM + 学段码 + 学科码 + 顺序号
- 示例：202603HMA00123
- 字段说明：
| 字段 | 长度 | 含义 | 取值示例 |
|------|------|------|----------|
| YYYYMM | 6 | 年月 | 202603（2026 年 3 月） |
| 学段码 | 1 | 学段（小学 / 初中 / 高中） | M（小学）/ J（初中）/ H（高中） |
| 学科码 | 2 | 按课标设定（取学科英文前两位） | MA（数学）/ CH（语文）/ EN（英语）/ PH（物理）/ CE（化学）/ BI（生物）/ HI（历史）/ GE（地理）/ PO（政治） |
| 顺序号 | 5 | 当月同学段同学科自增（不足 5 位补 0） | 00123 |
- 规则约束：序列号系统自动生成，只读不可修改；作为题目核心唯一标识，文件目录、XML、书版附件均以此绑定；顺序号按「年月 + 学段 + 学科」维度自增，跨维度重新从 00001 开始。

#### 5.9.2 单次上传题目页面
- 基础信息区：题目序列号（自动生成，只读）、学段（下拉）、科目（下拉）、次册（下拉）、教材版本（下拉，管理员后台配置）
- 文件上传区：Word 上传框（仅支持.docx）、书版上传框（仅支持.zip）一道题仅支持一个zip和docx文件上传
- 操作区：上传并提交审核
- 系统记录：上传人用户名、时间、IP

#### 5.9.3 批量上传题目页面
先采用单次上传题目页面，不过可以批量，自动检测并进入列表，一道题目时候自动转到单次。
- 列表式上传页，每一行对应一个独立题目
- 每行包含：docx 上传、zip 上传（可选）、自动生成题号、状态提示（待解析 / 成功 / 失败）
- 批量规则：支持多个 docx 和 zip 上传；zip 逐个校验是否含.fbd，单个失败不影响其他题目；成功题目进入待初审列表

#### 5.9.4 两级审核流程
审核时候顶部有筛选框

- 状态流转：待初审 → 初审通过 → 待终审 → 终审通过 → 正式入库；初审不通过则退回上传人
- 初审核：初审员/题目管理员可修改除序列号外的信息，支持通过/不通过、上下一题、待审核列表一键通过/退回
- 终审核：终审员/超级管理员仅可查看和一键通过，允许修改和退回

#### 5.9.5 题目修改与二次审核
- 题目管理员可修改已入库题目，修改时候页面的网址时候生成新 UUID，状态回退至待初审，需重新走审核流程
-审核通过不予进入修改页

#### 5.9.6 上传人状态查看页面
- 列表内容与审核员待审列表一致，展示题目状态与审核进度
- 操作权限：所有审核按钮冻结；仅提供修改按钮，审核中时修改按钮冻结

## 六、文本高亮规则解析
### 6.1 核心目标
将方正书版源代码（非 XML）按照预设规则转换成带 HTML 样式类的字符串，通过不同 CSS 类（如 hl-yellow、hl-blue 等）实现差异化高亮效果，且规则执行有明确优先级。
### 6.2 基础准备
- 特殊符号集（默认高亮黄色）：、、、、、、、、、、、〓、、、
- 括号标识：左括号「〖」、右括号「〗」，括号本身高亮类：hl-bracket
- HTML 转义：所有文本先经过 escapeHtml 处理，避免 XSS 漏洞
- CSS 类与颜色对应关系：
| CSS 类名 | 对应颜色 | 适用场景 |
|----------|----------|----------|
| hl-yellow | 黄色 | 特殊符号默认、「」自身 |
| hl-blue | 蓝色 | 括号内规则 C/B 的前两位字符 |
| hl-purple | 紫色 | 括号内规则 B/A 的剩余字符、规则 C 括号类字符 |
| hl-white | 白色 | 「」后跟字符、括号内规则 D 普通字符、全局普通字符 |
| hl-pink | 粉色 | 括号内规则 C 的中间内容 |
| hl-bracket | 自定义 | 「〖」「〗」括号专属 |
### 6.3 规则优先级
括号内规则（C > B > A > D）> 特殊符号变黄 > 「」后跟字符变白
### 6.4 括号外规则（全局规则）
- 「」特殊处理：自身高亮为 hl-yellow；后紧跟的第一个字符强制高亮为 hl-white 且跳过常规处理；若为文本最后一个字符仅自身变黄。
- 特殊符号变黄：非「」的其他特殊符号集中的字符，高亮为 hl-yellow。
- 普通字符：无特殊规则的字符，默认高亮为 hl-white。
### 6.5 括号内规则（〖〗内内容）
- 规则 C（最高优先级）：匹配以 BP ( 开头、以 BP）（中文右括号）结尾的内容；高亮规则为 BP（hl-blue）、(（hl-purple）、中间内容（hl-pink）、BP（hl-blue）、）（hl-purple）。
- 规则 B：匹配长度 ≥ 2 且前两个字符是大写英文字母（A-Z）的内容；高亮规则为前两位大写字母（hl-blue）、剩余字符（hl-purple，优先级高于特殊符号变黄）。
- 规则 A：匹配以等号「=」开头的内容；高亮规则为整个内容高亮为 hl-purple。
- 规则 D（默认规则）：不满足 C、B、A 任何一条的内容；高亮规则为「」（自身变黄，后跟字符变白）、其他特殊符号（hl-yellow）、普通字符（hl-white）。
### 6.6 括号边界处理
- 查找右括号「〗」时，优先匹配最近的「〗」；
- 若无「〗」，则处理到行尾（\n）或文本末尾；
- 右括号存在则添加 hl-bracket 样式，不存在则直接结束括号内处理。
### 6.7 辅助函数 loadSc
```javascript
/**
 * 加载方正书版源代码并高亮显示（不加载XML）
 * @param {string} url - 书版文件URL（cdnqust/<年份>/<年级>/<学科>/<题号>/fbd/<题目>.txt）
 * @param {HTMLElement} el - 显示容器元素
 */
async function loadSc(url, el) {
  if (!url) {
    el.innerHTML = '<span class="hl-white">（无）</span>';
    return;
  }
  
  try {
    const response = await fetch(url, {
      headers: {
        'Authorization': `Bearer ${localStorage.getItem('token')}` // 携带HR系统token
      }
    });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const text = await response.text(); // 仅读取书版文本内容
    el.innerHTML = highlightCode(text); // 应用高亮规则到书版代码
  } catch (error) {
    el.innerHTML = `<span class="hl-white">加载失败：${error.message}</span>`;
  }
}

/**
 * 文本高亮核心函数（仅处理方正书版代码）
 * @param {string} text - 书版源代码文本
 * @returns {string} 带HTML样式类的高亮文本
 */
function highlightCode(text) {
  // 实现上述高亮规则的核心逻辑
  // 包含escapeHtml处理、括号内/外规则解析、样式类拼接
  let result = '';
  // ... 核心高亮逻辑实现
  return result;
}
```

## 七、文件存储与解析核心规范
### 7.1 存储目录规范
| 类型 | 存储路径 | 说明 |
|------|----------|------|
| XML 文件 | cdnqust/<年份>/<年级>/<学科>/<题目序列号>/docx/document.xml | 解析后的结构化题目内容，前端渲染与组卷使用 |
| 图片附件（docx） | cdnqust/<年份>/<年级>/<学科>/<题目序列号>/files/docx/img1.jpg | Word 中的图片，XML 中记录 URL |
| 方正书版文件 | cdnqust/<年份>/<年级>/<学科>/<题目序列号>/fbd/<题目>.txt | 书版源代码文件，由.fbd 转换而来，用于查看源代码功能 |
| 图片附件（fbd） | cdnqust/<年份>/<年级>/<学科>/<题目序列号>/files/fbd/<附件>.jpg|.eps|.tif | 书版 zip 中的附件 |
核心说明：书版代码和 XML 对应同一道题，仅格式不同；查看源代码功能仅展示书版代码，XML 仅用于渲染和组卷。
### 7.2 上传与解析流程
#### 7.2.1 题目管理员上传文件
- 前端通过 /api/questions/upload 上传 docx 文件（携带 HR token）
- 前端通过单独上传框上传方正书版文件（与该题目关联）
#### 7.2.2 后端文件处理
- 验证 token 有效性，无效则拒绝上传
- 保存原始 Word 文件到 CDN 备份路径
- 保存方正书版文件到 cdnqust/<年份>/<年级>/<学科>/<题号>/fbd/<题目>.txt
#### 7.2.3 解析 Word 生成 XML
- 后端使用 docx4j /python-docx/mammoth.js 提取题干文本、图片占位符与 URL、公式（MathML 格式）、选项、答案、分值、难度、知识点、源代码引用（指向书版文件路径）
- 保存 XML 到 cdnqust/<年份>/<年级>/<学科>/<题号>/docx/document.xml
#### 7.2.4 数据库元数据存储
题目表（questions）存储字段：
- title_text → 从 XML 提取的文本内容（方便搜索，全文索引）
- xml_url → XML 文件完整路径
- knowledge_points、difficulty、type、score → 从 XML 解析的元数据
- word_url → 原始 Word 文件路径（备份 / 导出用）
- fbd_dir → 方正书版文件目录路径
- source_code_url → 书版文件完整路径（用于查看源代码）
- version → XML 版本号（用于版本管理）
- uuid → 题目唯一标识，修改时生成新值
#### 7.2.5 前端渲染逻辑
- 使用自定义 Vue 组件解析 XML 节点生成 HTML：<title> 显示题干、<images> 加载 files/docx 下的图片 URL、<options> 显示选项卡片、<source_code> 引用 source_code_url，调用 loadSc 加载书版代码
- Word 文件不直接渲染，仅作为导入源或导出模板
### 7.3 导出试卷流程
- 系统生成试卷时，解析题目 XML 内容
- 将 XML 结构化内容渲染到 Word 模板 / PDF 模板
- 保持原始排版、公式样式（MathJax/KaTeX 渲染）
- 支持出版格式导出：调用方正书版文件生成 TXT/EPS/TIF
### 7.4 技术实现细节
#### 7.4.1 XML 解析与渲染
- 前端：自定义 Vue 组件解析 XML 节点 → 生成 HTML
- 公式：MathJax / KaTeX 渲染 XML 中的 MathML / LaTeX 内容
- 图片：直接引用 XML 中 <image src="URL"> 指向的 files/docx 路径
#### 7.4.2 高亮源代码
- XML 内 <source_code url="书版文件路径"> 节点
- 前端 fetch 书版文件内容（携带 token），调用 highlightCode (text) 应用高亮规则
- 仅处理书版代码，不处理 XML 内容
#### 7.4.3 搜索与统计
- 数据库 title_text 字段建立全文索引，支持快速检索
- 知识点、难度、题型等字段直接用于筛选和智能组卷规则匹配
#### 7.4.4 更新与版本管理
- 每次上传新 Word 文件 → 生成新 XML，版本号 +1，生成新 uuid
- 保留历史 XML 文件（按版本号区分）
- 支持回滚到历史 XML 版本，或基于旧版 XML 重新导出试卷
### 7.5 优势
- 结构化管理：XML 作为题目核心，题干、图片、公式、选项标准化，便于解析和渲染
- 模板统一：管理员按 docx 模板上传，系统自动生成标准化 XML
- 智能组卷友好：XML 可直接解析题型、知识点、难度、分值等元数据
- 前端渲染灵活：可按需展示题干、图片、书版源代码，高亮和公式统一处理
- 导出兼容：XML 可渲染回 Word / PDF / 出版格式，保持排版一致
- 便于统计与搜索：数据库索引文本字段，快速筛选题目，统计知识点覆盖率

## 八、HR 系统登录鉴权接口规范
### 8.1 接口列表
| 接口名称 | URL | 方法 | 功能描述 |
|----------|-----|------|----------|
| 验证 Token | /api/auth/verify | GET | 验证 HR 系统生成的 JWT token 是否有效 |
| 获取用户信息 | /api/auth/info | GET | 根据 HR 系统的 token 获取用户信息 |
| 登出 | /api/auth/logout | POST | 登出接口（清除本地 token） |
| 获取登录地址 | /api/auth/login-url | GET | 获取 HR 系统的登录地址（带回调参数） |
### 8.2 接口使用说明
#### 8.2.1 验证 Token 接口
- 请求参数: token (HR 系统生成的 JWT token)
- 请求头: Authorization: Bearer {token}
- 响应格式:
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "userId": "1001",
    "nickname": "张三",
    "role": "admin"
  }
}
```
#### 8.2.2 获取用户信息接口
- 请求参数: token (HR 系统生成的 JWT token)
- 请求头: Authorization: Bearer {token}
- 响应格式:
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "userId": "1001",
    "username": "zhangsan",
    "nickname": "张三",
    "role": "teacher",
    "deptCode": "01",
    "permissions": ["question:edit", "paper:export"]
  }
}
```
#### 8.2.3 登出接口
- 请求参数: 无（通过请求头 token 识别用户）
- 请求头: Authorization: Bearer {token}
- 响应格式:
```json
{
  "code": 200,
  "message": "登出成功",
  "data": null
}
```
#### 8.2.4 获取登录地址接口
- 请求参数: callback (可选，登录成功后的回调地址)
- 响应格式:
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "loginUrl": "http://hr-system.com/login?callback=http://题库系统域名/callback"
  }
}
```
### 8.3 集成流程
1. 前端页面加载时检查 localStorage 中的 token
2. 无 token → 调用/api/auth/login-url获取 HR 登录地址 → 重定向到 HR 登录页
3. HR 系统登录成功 → 重定向到回调地址并携带 token 参数
4. 前端获取 token → 调用/api/auth/verify验证有效性 → 调用/api/auth/info获取用户信息
5. 将 token 存储到 localStorage，完成登录
6. 所有后续接口请求自动在请求头携带 Authorization: Bearer {token}
7. 后端拦截所有请求，验证 token 有效性，无效则返回 401
### 8.4 技术实现
- JWT 密钥：ukc8BDbRigUDaY6pZFfWus2jSH（与 HR 系统保持一致）
- 跨域支持：配置 CORS，允许 HR 系统域名跨域请求
- 响应格式：所有接口返回统一 JSON 格式（code/message/data）
- token 有效期：与 HR 系统保持一致（默认 2 小时）
- 自动续期：前端监听 token 过期，自动刷新
### 8.5 示例代码
#### 8.5.1 前端登录核心代码
```javascript
// src/utils/auth.js
export default {
  // 获取token
  getToken() {
    return localStorage.getItem('token');
  },
  
  // 设置token
  setToken(token) {
    localStorage.setItem('token', token);
  },
  
  // 移除token
  removeToken() {
    localStorage.removeItem('token');
  },
  
  // 获取HR登录地址并跳转
  async redirectToHrLogin() {
    try {
      const callback = encodeURIComponent(window.location.origin + '/callback');
      const response = await fetch(`/api/auth/login-url?callback=${callback}`);
      const data = await response.json();
      if (data.code === 200) {
        window.location.href = data.data.loginUrl;
      }
    } catch (error) {
      console.error('获取登录地址失败:', error);
    }
  },
  
  // 验证token并获取用户信息
  async verifyToken(token) {
    try {
      const response = await fetch(`/api/auth/verify?token=${token}`);
      const data = await response.json();
      if (data.code === 200) {
        this.setToken(token);
        // 获取用户信息
        const userInfo = await this.getUserInfo(token);
        return userInfo;
      }
      return null;
    } catch (error) {
      console.error('验证token失败:', error);
      return null;
    }
  },
  
  // 获取用户信息
  async getUserInfo(token) {
    try {
      const response = await fetch(`/api/auth/info?token=${token}`, {
        headers: {
          'Authorization': `Bearer ${token}`
        }
      });
      const data = await response.json();
      return data.code === 200 ? data.data : null;
    } catch (error) {
      console.error('获取用户信息失败:', error);
      return null;
    }
  },
  
  // 登出
  async logout() {
    try {
      await fetch('/api/auth/logout', {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${this.getToken()}`
        }
      });
    } catch (error) {
      console.error('登出失败:', error);
    } finally {
      this.removeToken();
      window.location.href = '/';
    }
  }
};

// src/main.js
import auth from './utils/auth';
import axios from 'axios';

// 请求拦截器添加token
axios.interceptors.request.use(config => {
  const token = auth.getToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// 响应拦截器处理401
axios.interceptors.response.use(
  response => response,
  error => {
    if (error.response && error.response.status === 401) {
      auth.removeToken();
      auth.redirectToHrLogin();
    }
    return Promise.reject(error);
  }
);

// 页面加载时检查登录状态
if (!auth.getToken()) {
  auth.redirectToHrLogin();
} else {
  // 验证token有效性
  auth.verifyToken(auth.getToken()).then(userInfo => {
    if (!userInfo) {
      auth.redirectToHrLogin();
    }
  });
}
```
#### 8.5.2 后端 Token 验证核心代码
```java
// src/main/java/com/questionbank/interceptor/JwtInterceptor.java
@Component
public class JwtInterceptor implements HandlerInterceptor {
    // JWT密钥（与HR系统一致）
    private static final String JWT_SECRET = "ukc8BDbRigUDaY6pZFfWus2jSH";

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 排除登录地址接口
        String requestURI = request.getRequestURI();
        if (requestURI.contains("/api/auth/login-url")) {
            return true;
        }

        // 获取token
        String token = request.getHeader("Authorization");
        if (token == null || !token.startsWith("Bearer ")) {
            returnError(response, 401, "未授权");
            return false;
        }
        token = token.substring(7);

        try {
            // 验证token
            Jwts.parser().setSigningKey(JWT_SECRET).parseClaimsJws(token);
            return true;
        } catch (Exception e) {
            returnError(response, 401, "token无效或已过期");
            return false;
        }
    }

    // 返回错误信息
    private void returnError(HttpServletResponse response, int code, String message) throws IOException {
        response.setContentType("application/json;charset=UTF-8");
        response.setStatus(code);
        PrintWriter writer = response.getWriter();
        writer.write("{\"code\":" + code + ",\"message\":\"" + message + "\",\"data\":null}");
        writer.flush();
        writer.close();
    }
}

// src/main/java/com/questionbank/controller/AuthController.java
@RestController
@RequestMapping("/api/auth")
public class AuthController {
    // 获取HR登录地址
    @GetMapping("/login-url")
    public R getLoginUrl(@RequestParam(required = false) String callback) {
        String defaultCallback = "http://题库系统域名/callback";
        String finalCallback = callback != null ? callback : defaultCallback;
        String loginUrl = "http://hr-system.com/login?callback=" + finalCallback;
        return R.ok().data("loginUrl", loginUrl);
    }

    // 验证token
    @GetMapping("/verify")
    public R verifyToken(@RequestParam String token) {
        try {
            // 调用HR系统的验证接口
            RestTemplate restTemplate = new RestTemplate();
            String hrVerifyUrl = "http://hr-system.com/api/auth/verify?token=" + token;
            ResponseEntity<R> response = restTemplate.getForEntity(hrVerifyUrl, R.class);
            
            if (response.getBody().getCode() == 200) {
                return R.ok().data(response.getBody().getData());
            } else {
                return R.error().message("token无效");
            }
        } catch (Exception e) {
            return R.error().message("验证失败：" + e.getMessage());
        }
    }

    // 获取用户信息
    @GetMapping("/info")
    public R getUserInfo(@RequestParam String token) {
        try {
            RestTemplate restTemplate = new RestTemplate();
            String hrInfoUrl = "http://hr-system.com/api/auth/info?token=" + token;
            ResponseEntity<R> response = restTemplate.getForEntity(hrInfoUrl, R.class);
            
            if (response.getBody().getCode() == 200) {
                return R.ok().data(response.getBody().getData());
            } else {
                return R.error().message("获取用户信息失败");
            }
        } catch (Exception e) {
            return R.error().message("获取用户信息失败：" + e.getMessage());
        }
    }

    // 登出
    @PostMapping("/logout")
    public R logout() {
        // 可调用HR系统的登出接口，或仅前端清除token
        return R.ok().message("登出成功");
    }
}
```

## 九、前后端接口规划
| 功能 | API | 方法 | 请求参数 | 请求头 | 返回值 |
|------|-----|------|----------|--------|--------|
| 获取登录地址 | /api/auth/login-url | GET | callback (可选) | 无 | HR 系统登录地址 |
| 验证 Token | /api/auth/verify | GET | token | 无 | 用户 ID、昵称 |
| 获取用户信息 | /api/auth/info | GET | token | Authorization | 用户详细信息 |
| 登出 | /api/auth/logout | POST | 无 | Authorization | 登出结果 |
| 获取题库 | /api/questions | GET | 筛选条件，分页 | Authorization | 题目列表 + XML / 书版文件 URL |
| 上传 Word | /api/questions/upload | POST | file(docx), metadata | Authorization | question_id, xml_url, word_url |
| 上传书版文件 | /api/questions/upload-fbd | POST | file(txt), question_id | Authorization | fbd_dir, source_code_url |
| 获取源代码 | /api/questions/{id}/source | GET | 无 | Authorization | 书版文件内容（非 XML） |
| 获取 XML 文件 | /cdn/<路径> | GET | 无 | Authorization | XML 文件流 |
| 获取书版文件 | /cdn/<路径> | GET | 无 | Authorization | TXT 文件流 |
| 获取图片附件 | /cdn/<路径> | GET | 无 | Authorization | 图片文件流 |
| 获取试卷列表 | /api/papers | GET | 分页 / 筛选 | Authorization | 试卷信息 |
| 生成试卷 | /api/papers/generate | POST | 规则 | Authorization | 试卷 ID + 基于 XML 的题目列表 |
| 导出试卷 | /api/papers/{id}/export | GET | format=word/pdf/ 答题卡 | Authorization | 文件流（基于 XML 渲染） |
| 设置全局主题 | /api/settings/theme | PUT | primary, secondary, highlight, text | Authorization | 成功 / 失败 |
| 试题篮操作 | /api/question-basket | POST/DELETE/PUT | question_ids, action | Authorization | 试题篮内容 / 操作结果 |
| 试卷版本管理 | /api/papers/{id}/versions | GET | 无 | Authorization | 版本列表 / 差异对比 |
| 题目版本回滚 | /api/questions/{id}/rollback | PUT | version | Authorization | 回滚后的 XML URL |
| 学情分析 | /api/analysis/study | GET | user_id/paper_id | Authorization | 学情报告 / 错题分析 |
| 题目审核 | /api/questions/review | POST | question_id, status, remark | Authorization | 审核结果 |
| 批量审核 | /api/questions/batch-review | POST | question_ids, status | Authorization | 批量审核结果 |

## 十、部署说明
### 10.1 部署命令
- 后端部署：java -jar question-bank.jar --server.port=1071
- 前端部署：
  ```bash
  npm install && npm run build
  # 将 dist 目录部署到 Nginx，配置反向代理到后端接口
  ```
### 10.2 核心配置项
- JWT 密钥：ukc8BDbRigUDaY6pZFfWus2jSH
- HR 系统地址：配置在后端 AuthController 中
- 跨域配置：允许 HR 系统域名和题库系统域名跨域
- 文件存储：本地 / CDN，严格遵循 7.1 存储目录规范
- XML 版本管理：配置文件保留策略，默认保留最近 10 个版本的 XML 文件
### 10.3 运维要求
- 数据备份：定期备份数据库，保留题目 XML 历史版本，审核通过的题目目录永久保留
- 运维监控：监控 token 验证接口、CDN 目录写入成功率，重点关注.fbd 校验失败、附件解析失败等异常场景
- 存储清理：仅清理审核驳回且超过 30 天的题目目录
- 目录权限：CDN 目录仅系统后台进程可写入，前端 / 人工无写入权限

## 总结
1. **核心架构**：系统基于 Vue 3 + Spring Boot 3.x 构建，对接 HR 系统实现 JWT 鉴权，无本地登录模块，所有接口需携带 HR 生成的 token 验证；
2. **题目管理**：采用 15 位唯一序列号标识题目，Word 解析为 XML 用于渲染和组卷，书版文件仅用于源代码显示，附件按来源分层存储，通过两级审核流程保障题目质量，修改操作生成新 UUID 避免篡改；
3. **存储规范**：CDN 目录按「年份/年级/学科/题目序列号」分层，固定 docx/fbd/files 三级子目录，XML 存结构化内容、fbd 存书版文本、files 按来源存附件，版本通过数据库 UUID 追溯；
4. **核心能力**：覆盖组卷网 98% 功能 + 2% 校内自定义功能，支持单/批量上传、多模式组卷、精细化导出、学情分析等，文本高亮规则针对书版代码设计，保障源代码显示规范性。


补充：

### 一、Word模板上传与导出填充的核心实现逻辑
#### 1. 管理员上传Word模板的设计
管理员上传的Word模板是**标准化的试卷格式模板**（如含固定页眉页脚、题号占位符、题型标题、答题卡布局等），系统会对模板做以下处理：
- **模板解析**：后端通过 `docx4j`/`python-docx` 解析Word模板，提取模板中的**格式标记**（如 `${title}` 试卷标题、 `${question_1}` 第一题占位符、 `${score}` 分值占位符等），并将模板元数据（格式标记、排版样式、字体、页码规则）存入数据库的 `paper_templates` 表。
- **模板分类存储**：按学段/学科/试卷类型（如期中/期末/模拟卷）分类，模板文件存储路径遵循规范：`cdnqust/templates/<学段>/<学科>/<模板名称>/template.docx`，并生成唯一模板ID。
- **模板预览**：前端解析模板XML（提取文本和格式标记），渲染模板预览界面，管理员可确认格式是否符合要求。

#### 2. 导出组卷Word时自动填充格式的核心流程
当用户导出试卷为Word时，系统会根据选中的模板，自动将结构化的题目内容填充到模板对应位置，完整流程如下：
```mermaid
graph TD
    A[用户触发导出] --> B[选择模板/默认模板]
    B --> C[获取试卷题目列表（XML结构化数据）]
    C --> D[解析模板中的格式标记]
    D --> E[按标记匹配填充内容]
    E --> F[保留模板原有格式（字体/行距/页眉页脚）]
    F --> G[生成新的Word文件]
    G --> H[返回文件流供下载]
```

#### 3. 关键代码实现（后端+前端）
##### （1）后端：Word模板填充核心代码（Java + docx4j）
```java
// src/main/java/com/questionbank/service/PaperExportService.java
@Service
public class PaperExportService {
    // 填充Word模板并生成导出文件
    public byte[] exportPaperToWord(Long paperId, Long templateId) throws Exception {
        // 1. 获取试卷信息和题目列表
        Paper paper = paperRepository.findById(paperId).orElseThrow(() -> new RuntimeException("试卷不存在"));
        List<Question> questions = questionRepository.findAllById(paper.getQuestionIds());
        
        // 2. 获取模板文件
        PaperTemplate template = templateRepository.findById(templateId).orElseThrow(() -> new RuntimeException("模板不存在"));
        String templatePath = template.getTemplateUrl(); // 模板存储路径
        File templateFile = new File(templatePath);
        
        // 3. 加载Word模板
        WordprocessingMLPackage wordMLPackage = WordprocessingMLPackage.load(templateFile);
        MainDocumentPart mainDocumentPart = wordMLPackage.getMainDocumentPart();
        
        // 4. 定义格式标记与实际内容的映射
        Map<String, String> dataMap = new HashMap<>();
        dataMap.put("${paperTitle}", paper.getName()); // 填充试卷标题
        dataMap.put("${totalScore}", paper.getTotalScore().toString()); // 填充总分
        dataMap.put("${createTime}", LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyy-MM-dd"))); // 填充生成时间
        
        // 5. 填充题目内容（按模板标记逐题填充）
        StringBuilder questionsContent = new StringBuilder();
        for (int i = 0; i < questions.size(); i++) {
            Question question = questions.get(i);
            // 解析题目XML，提取纯文本题干（保留公式/图片占位符）
            String questionContent = parseXmlToText(question.getXmlUrl());
            // 拼接题号+题干+分值
            questionsContent.append((i+1)).append(". ")
                           .append(questionContent)
                           .append(" (").append(question.getScore()).append("分)")
                           .append("\n\n");
            // 填充单题标记（如${question_1}）
            dataMap.put("${question_" + (i+1) + "}", questionContent);
        }
        // 填充所有题目汇总标记
        dataMap.put("${allQuestions}", questionsContent.toString());
        
        // 6. 替换模板中的标记，保留原有格式
        replaceTemplateTags(mainDocumentPart, dataMap);
        
        // 7. 生成新的Word文件字节流
        ByteArrayOutputStream outputStream = new ByteArrayOutputStream();
        wordMLPackage.save(outputStream);
        return outputStream.toByteArray();
    }
    
    // 解析题目XML为纯文本（保留公式/图片占位符）
    private String parseXmlToText(String xmlUrl) throws Exception {
        // 读取XML文件，解析<title>节点内容，公式保留LaTeX格式，图片替换为[图片]占位符
        // 具体实现可使用DOM4J/JAXB解析XML
        File xmlFile = new File(xmlUrl);
        SAXReader reader = new SAXReader();
        Document document = reader.read(xmlFile);
        Element root = document.getRootElement();
        Element titleElement = root.element("title");
        return titleElement != null ? titleElement.getText() : "";
    }
    
    // 替换Word模板中的标记，保留格式
    private void replaceTemplateTags(MainDocumentPart mainDocumentPart, Map<String, String> dataMap) throws Exception {
        // 使用docx4j的变量替换功能，保留原有字体、行距等格式
        VariablePrepare.prepare(mainDocumentPart);
        mainDocumentPart.getVariableReplace().replace(mainDocumentPart, dataMap);
    }
}
```

##### （2）前端：触发导出并下载Word的代码
```javascript
// src/views/paper/ExportPaper.vue
import axios from 'axios';

export default {
  methods: {
    // 导出Word试卷
    async exportToWord() {
      try {
        // 1. 选择模板（模板ID）
        const templateId = this.selectedTemplateId;
        // 2. 调用后端导出接口
        const response = await axios({
          url: `/api/papers/${this.paperId}/export`,
          method: 'GET',
          params: {
            format: 'word',
            templateId: templateId
          },
          responseType: 'blob', // 关键：接收二进制文件流
          headers: {
            'Authorization': `Bearer ${localStorage.getItem('token')}`
          }
        });
        
        // 3. 生成下载链接并触发下载
        const blob = new Blob([response.data], { type: 'application/vnd.openxmlformats-officedocument.wordprocessingml.document' });
        const downloadUrl = window.URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = downloadUrl;
        a.download = `${this.paperName}.docx`; // 试卷名称作为文件名
        document.body.appendChild(a);
        a.click();
        // 释放URL对象
        window.URL.revokeObjectURL(downloadUrl);
        document.body.removeChild(a);
        
        this.$message.success('Word试卷导出成功！');
      } catch (error) {
        console.error('导出失败:', error);
        this.$message.error('导出失败，请重试！');
      }
    }
  }
};
```

#### 4. 格式兼容与特殊处理
- **公式保留**：XML中的公式（MathML格式）在填充时会转换为Word可识别的OMML格式（通过docx4j的MathML转换工具），确保公式排版与模板一致。
- **图片填充**：题目XML中的图片URL会替换为Word中的嵌入式图片，保留模板中图片占位符的大小/对齐方式。
- **格式容错**：若模板中缺少某类标记（如`${score}`），系统会跳过该标记，仅填充已有标记，避免导出失败。
- **批量导出**：支持按模板批量导出多套试卷，每套试卷自动替换标题、题号、题目内容，保留模板统一格式。

### 二、总结
1. **模板管理核心**：管理员上传的Word模板会被解析为带格式标记的结构化模板，存储在CDN并记录元数据，支持按学段/学科分类复用；
2. **导出填充逻辑**：导出时系统先获取试卷的XML结构化题目数据，再匹配模板中的格式标记（如试卷标题、题号、分值），自动填充内容并保留模板原有排版格式；
3. **格式兼容保障**：通过docx4j实现XML内容到Word格式的转换，公式、图片等特殊内容会适配Word格式，确保导出结果与模板样式一致。
