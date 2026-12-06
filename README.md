# sg-primary-chinese-worksheet
可复用的 Markdown 模板与 A4 华文生字习字练习表（含上方四线三格拼音、下方田字格、示范/描红/独立书写格、笔画与偏旁部首、拼音、例词及英文释义），基于新加坡小学《欢乐伙伴》华文教材整理。| Replicable Markdown templates and printable hanzi practice sheets for Singapore Primary Chinese (Huanle Huoban).

<img width="1617" height="322" alt="image" src="https://github.com/user-attachments/assets/68928461-912e-4eb1-8245-25c6f2e271f0" />


## Today's Work Summary (2026-12-06)

Today, we built a replicable Markdown template system and generated printable Chinese character handwriting practice sheets (with upper `0.8 cm` four-line pinyin grids and lower `1.2 cm` *tianzi ge* grids, featuring a model character, trace grid, and 5 independent writing grids) based on Singapore Primary Chinese (*Huanle Huoban* / 《欢乐伙伴》) materials:

- **Replicable Markdown Template**: Defined fixed A4 layout specifications, per-lesson structure (stroke names and radical/component names with examples where applicable), data table schema (`序`, `生字`, `常用词语`, `汉语拼音`, `英文释义`), blank templates, and reusable prompts.
- **Textbook Per-Lesson Worksheets**: Generated practice sheets for **P1B (小一B, Lessons 11–19, 188 characters)**, **P3B (小三B, Lessons 10–17, deduplicated per lesson)**, **P5A (小五A, Lessons 1–8)**, **P6A (小六A, Lessons 1–6, 154 characters)**, and **P6B (小六B, Lessons 7–10, 115 characters)**—combining recognized and writing characters without separate labels.
- **Master Word List Worksheets (Alphabetical Parts)**: Generated practice sheets for the **Recognized Characters Master List (识读字总表, Part 3: R–Z)** and **Writing Characters Master List (识写字总表, Part 2: H–Q & Part 3: R–Z)** following the same grid and entry format.
```[cite: 1, 2, 3, 4]

## 今日工作摘要（2026-12-06）

围绕新加坡小学华文《欢乐伙伴》教材，完成了可复用 Markdown 模板规范与多份可打印生字习字练习表（统一采用上方 `0.8 cm` 四线三格拼音格、下方 `1.2 cm` 田字格，每字包含示范、描红与 5 次独立书写格，并配有常用词语、汉语拼音与英文释义）：

- **可复用模板与规范**：整理了 A4 版面规格、分课结构（含笔画名称与偏旁部首名称及例字）、标准数据列（序号、生字、常用词语、汉语拼音、英文释义）、空白填写模板及快捷复用提示词。
- **分课习字练习表**：完成了**小一B（第 11–19 课，共 188 字）**、**小三B（第 10–17 课，单课去重）**、**小五A（第 1–8 课）**、**小六A（第 1–6 课，共 154 字）**及**小六B（第 7–10 课，共 115 字）**的生字习字表（整合识读与识写字，不另加区分标签）。
- **总表字母分段练习表**：完成了**识读字总表（第三部分：R–Z）**以及**识写字总表（第二部分：H–Q、第三部分：R–Z）**的习字练习表输出。
```[cite: 1, 2, 3, 4]

---
# 小学华文生字习字练习表 · 通用复制模板 (Replicable Template)

本模板可用于新加坡小学华文（《欢乐伙伴》或其他教材）各年级、各课次的生字习字表制作。您只需按照下方的数据结构整理新课本的生字、笔画与偏旁部首，交给我（或任何支持 HTML/PDF 生成的工具），即可一键生成标准 A4 排版（上方 0.8 cm 四线三格拼音 + 下方 1.2 cm 田字格，含示范、描红与 5 次独立书写格）。

---

## 一、 版面规格说明（固定样式参数）

* **纸张尺寸**：A4 (`210mm × 297mm`)，上下左右边距约 `12mm - 15mm`
* **页眉信息栏**：标题、姓名、班级、日期、家长签名
* **练习说明**：每行第 1 格为**示范字**，第 2 格为**描红**，后面为 **5 次独立书写格**（共 7 列）
* **单格尺寸**：
  * 单元格总宽：`13mm`
  * 上方拼音格：高 `8mm` (`0.8 cm`)，内含四线三格参考线
  * 下方汉字格：高 `12mm` (`1.2 cm`)，内含田字格十字虚线

---

## 二、 课次内容填写模板（复制以下区块替换内容即可）

### 模板结构示例（以某课为例）

```markdown
## [年级与教材名称，如：小二普通华文（欢乐伙伴）]

### 第 X 课：[课文标题（可选）]
* **【笔画名称】**：[笔画符号] [笔画名称]（[例字]） ｜ [笔画符号] [笔画名称]（[例字]）
* **【偏旁部首】**：[偏旁符号] [偏旁名称]（[例字]） ｜ [偏旁符号] [偏旁名称]（[例字]）

| 序 | 生字 | 常用词语 | 汉语拼音 | 英文释义 |
| :-: | :-: | :--- | :--- | :--- |
| 1 | 字 | （词语） | pīnyīn | English meaning |
| 2 | 字 | （词语） | pīnyīn | English meaning |
```

---

## 三、 空白填写区（可直接复制给其他课本使用）

```markdown
## [填写年级与教材，例如：小一华文（下册） / 小二华文（欢乐伙伴）]

### 第一课
* **【笔画名称】**：（若本课无新笔画可删去此行）
* **【偏旁部首】**：（若本课无新偏旁可删去此行）

| 序 | 生字 | 常用词语 | 汉语拼音 | 英文释义 |
| :-: | :-: | :--- | :--- | :--- |
| 1 |  | （） |  |  |
| 2 |  | （） |  |  |
| 3 |  | （） |  |  |
| 4 |  | （） |  |  |
| 5 |  | （） |  |  |

### 第二课
* **【笔画名称】**：
* **【偏旁部首】**：

| 序 | 生字 | 常用词语 | 汉语拼音 | 英文释义 |
| :-: | :-: | :--- | :--- | :--- |
| 6 |  | （） |  |  |
| 7 |  | （） |  |  |
| 8 |  | （） |  |  |
| 9 |  | （） |  |  |
| 10 |  | （） |  |  |
```

---

## 四、 快捷复用提示词 (Prompt)

当您收集好新课本的生字表图片或文字后，只需复制以下指令发给我即可：

> **请根据我提供的【新课本生字/笔画/偏旁内容】，严格沿用之前《小一华文欢乐伙伴_第一至十课生字_笔画与偏旁部首习字练习表》的 HTML/PDF 排版样式（上方 0.8cm 四线三格拼音 + 下方 1.2cm 田字格，示范 + 描红 + 5次独立书写，分课列出笔画名称与偏旁部首，不标明识读/识写），为我生成新的生字习字练习表。**


---
