# rime-thai · Rime 泰语输入法（泰语拉丁字母输入法 / 泰语英文字母拼音输入法 & 泰语标准键盘）
**Thai Phonetic (Romanization) & Kedmanee Input Method for Rime / แป้นพิมพ์ภาษาไทยสำหรับ Rime**

<p align="center">
  <a href="#简体中文"><b>简体中文</b></a> ·
  <a href="#english"><b>English</b></a> ·
  <a href="#ภาษาไทย"><b>ภาษาไทย</b></a>
  <br/>
  <sub>Standalone files: <a href="./README.md">简体中文 (README.md)</a> | <a href="./README.en.md">English (README.en.md)</a> | <a href="./README.th.md">ภาษาไทย (README.th.md)</a></sub>
</p>

---

<a id="简体中文"></a>

## 🇨🇳 简体中文说明（Rime 泰语拉丁字母 / 英文字母输入方案）

**`rime-thai`** 是一套适用于 **[Rime 输入法引擎](https://rime.im/)**（Windows **小狼毫 Weasel** / macOS **鼠须管 Squirrel** / Linux **中州韵 ibus-rime & fcitx5-rime** / Android **同文 Trime**）的开源**泰语输入法（Rime 泰语输入方案）**。支持直接用**英文字母 / 拉丁字母拼写打泰语**（泰语拼音 / 罗马音转写输入法）以及**泰国标准物理键盘盲打**。架构设计参考 Rime 官方 [rime-cantonese (粤拼)](https://github.com/CanCLID/rime-cantonese) 与 [rime-ipa](https://github.com/rime/rime-ipa)。

安装后可在 Rime 输入法菜单中自由勾选启用以下**三套独立泰语输入方案**：

| 方案 ID | 显示名称 | 适用场景 | 核心特性 |
| :--- | :--- | :--- | :--- |
| **`thai_roman`** | **泰语拼音**<br>*(泰语拉丁字母/英文字母输入法)* | 使用**英文字母 / 拉丁字母拼音**（RTGS / Paiboon 罗马音）输入泰语 | 内置 **23,800+ 条**高频词汇；默认支持**忽略声调盲打**、长短元音容错、首字母简拼、44 辅音及元音部件拆字输入、候选词发音提示开关 (`spelling_hints`) |
| **`thai_roman_fuzzy`** | **（推荐）泰语拼音·模糊音**<br>*(泰语拼音模糊音容错版)* | **（推荐）**适用于中文母语者等难以区分或者不习惯使用泰语**送气 / 清浊 / 尾辅音**拼写方法的用户 | 在 `thai_roman` 基础上增加模糊音容错：送气漏 h（`kh→k`、`ph→p`、`th→t`）、清浊不分（`b↔p`、`d↔t`）与尾辅音（`p/t/k→b/d/g`），注音始终准确 |
| **`thai_kedmanee`** | **泰语键盘**<br>*(泰语标准键盘 Kedmanee)* | 熟悉泰国标准物理键盘盲打的用户 | 完整对应泰国国家标准 **TIS 820-2538 (Kedmanee)** 键位，无需切换 Windows / macOS 系统语言栏，在 Rime 中一键切换、按键即上屏 |

### 一、安装方法

首先安装[Rime 输入法引擎](https://rime.im/)，关于Rime的具体配置方法参考Rime官方文档（也没什么需要配置的。）。

#### 方法 1：通过小狼毫（Weasel）图形界面一键获取（推荐）
1. 右键点击 Windows 任务栏小狼毫图标 → 选择 **“输入法设定 (I)”**。
2. 点击设定窗口左下角的 **“获取更多输入方案…”**。
3. 在弹出的命令行窗口中输入本仓库路径并按回车（Enter）：
   ```text
   flexlpf/rime-thai
   ```
4. 自动下载完成后，在弹出的方案勾选窗口中勾选 **“泰語拼音”**、**“泰語拼音·模糊音”** 与 **“泰語鍵盤”**，点击确定完成重新部署即可使用，使用`Ctrl`+`grave`（`grave`键位于Tab键上面、数字1左边）切换当前输入法。

#### 方法 2：通过东风破（`plum` / `rime-install`）命令行安装
```bash
bash rime-install flexlpf/rime-thai
```

#### 方法 3：Git 克隆或手动复制到用户文件夹
将本仓库内的 `*.yaml` 文件复制到你的 Rime **用户文件夹**（Windows 默认为 `%APPDATA%\Rime`，macOS 为 `~/Library/Rime`，Linux 为 `~/.config/ibus/rime` 或 `~/.local/share/fcitx5/rime`），并在 `default.custom.yaml` 的 `schema_list` 下添加：
```yaml
patch:
  schema_list:
    - {schema: thai_roman}        # 泰语拼音（拉丁转写，精确版）
    - {schema: thai_roman_fuzzy}  # 泰语拼音·模糊音（含送气/清浊容错）
    - {schema: thai_kedmanee}     # 泰语标准键盘（Kedmanee）
```
保存后执行 **“重新部署 (Deploy)”**。

---

### 二、使用方法

#### （一）方案一：`thai_roman`（泰语拼音）

##### 1. 整词与短语输入（默认支持忽略声调盲打）
词库底层采用 **RTGS（泰国皇家学会转写）+ 长短元音区分 + 1~5 声调数字** 编码，并通过 Rime `speller/algebra` 拼写运算自动派生**无声调盲打**、**长短音简拼**、**首字母简拼**及 **Paiboon 拼写容错**（如 `bp/p`, `dt/t`, `g/k`, `j/ch`, `eu/ue`, `er/oe`, `or/oo`）：

| 目标泰文 | 释义 | 无声调盲打（最常用） | 长音/容错拼法 | 带声调精确输入 | 首字母简拼 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **สวัสดี** | 你好 | `sawatdi` | `sawatdii` | `sa2wat2dii1` | `swd` |
| **ขอบคุณ** | 谢谢 | `khopkhun` | `khorpkhun` / `khoopkhun` | `khoop2khun1` | `kk` / `khkh` |
| **ไม่เป็นไร** | 没关系 | `maipenrai` | `maibpenrai` | `mai3pen1rai1` | `mpr` |
| **ภาษาไทย** | 泰语 | `phasathai` | `phaasaathai` | `phaa1saa5thai1` | `pst` / `phsth` |
| **กรุงเทพฯ** | 曼谷 | `krungthep` | `grungtheep` | `krung1theep3` | `kt` / `krth` |
| **ใบเสนอราคา** | 报价单 | `baisanoerakha` | `baisanerrakha` | `bai1sa2noee5raa1khaa1` | `bsnrk` |

##### 2. 声调过滤（`1`–`5`）与候选选词键（`6`–`0`）
日常输入无需打声调；若同音词较多，可在音节末尾输入数字 `1`–`5` 精确筛选（已移除旧版字母声调快捷键，避免与 `er` 等拼写冲突）。候选栏每页显示 **5 项**，使用数字 **`6`–`0`** 选择第 1–5 个候选词（空格键仍可上屏第 1 个候选词；`-`/`=` 或 `,`/`.` 翻页）：

| 声调数字 | 泰语声调名称 | IPA 调值 | 输入示例 |
| :---: | :--- | :---: | :--- |
| **`1`** | สามัญ (中平调 Mid) | `˧` (33) | `maa1` → มา |
| **`2`** | เอก (低平调 Low) | `˨˩` (21) | `mai2` → ใหม่ |
| **`3`** | โท (降调 Falling) | `˥˩` (51) | `mai3` → ไม่ / ม่าย |
| **`4`** | ตรี (高平调 High) | `˦˥` (45) | `maa4` → ม้า, `naam4` → น้ำ |
| **`5`** | จัตวา (升调 Rising) | `˩˩˦` (114) | `maa5` → หมา, `mai5` → ไหม |

##### 3. 单字拆字输入（44 辅音、元音部件、声调符号、泰文数字）
遇到词库未收录的人名、地名或生僻字时，支持逐字拆字输入：

- **44 个泰语辅音（支持两种打法）**：
  1. **直接打辅音发音码**：如输入 `k` 出 `ก`；输入 `kh` 按常用频率列出 `ค ข ฆ ฃ ฅ`；输入 `ch` 列出 `จ ช ฉ ฌ`；输入 `s` 列出 `ส ซ ศ ษ`；输入 `th` 列出 `ท ถ ธ ฐ ฑ ฒ`。
  2. **打传统代表词全称（唯一精确定位）**：
     - 中辅音：`kokai` (`ก`), `chochan` (`จ`), `dochada` (`ฎ`), `topatak` (`ฏ`), `dodek` (`ด`), `totao` (`ต`), `bobaimai` (`บ`), `popla` (`ป`), `oang` (`อ`)
     - 高辅音：`khokhai` (`ข`), `khokhuat` (`ฃ`), `choching` (`ฉ`), `thothan` (`ฐ`), `thothung` (`ถ`), `phophueng` (`ผ`), `fofa` (`ฝ`), `sosala` (`ศ`), `soruesi` (`ษ`), `sosuea` (`ส`), `hohip` (`ห`)
     - 低辅音：`khokhwai` (`ค`), `khokhon` (`ฅ`), `khorakhang` (`ฆ`), `ngongu` (`ง`), `chochang` (`ช`), `soso` (`ซ`), `chochoe` (`ฌ`), `yoying` (`ญ`), `montho` (`ฑ`), `thophuthao` (`ฒ`), `nonen` (`ณ`), `thothahan` (`ท`), `thothong` (`ธ`), `nonu` (`น`), `phophan` (`พ`), `fofan` (`ฟ`), `phosamphao` (`ภ`), `moma` (`ม`), `yoyak` (`ย`), `roruea` (`ร`), `loling` (`ล`), `wowaen` (`ว`), `lochula` (`ฬ`), `honokhuk` (`ฮ`)
- **元音符号部件**：
  - `saraa` (`ะ`), `saraaa` / `aa` (`า`), `maihanakat` / `hanakat` (`ั`), `saraam` (`ำ`), `sarai` (`ิ`), `saraii` (`ี`), `saraue` (`ึ`), `sarauee` (`ื`), `sarau` (`ุ`), `sarauu` (`ู`), `sarae` (`เ`), `saraae` (`แ`), `sarao` (`โ`), `maimuan` (`ใ`), `maimalai` (`ไ`), `rue` (`ฤ`), `lue` (`ฦ`)。
- **声调与控制符号**：
  - `maiek` / `tone2` (`่`)、`maitho` / `tone3` (`้`)、`maitri` / `tone4` (`๊`)、`maichattawa` / `tone5` (`๋`)、`maitaikhu` (`็`)、`karan` (`์`)、`maiyamok` (`ๆ`)、`paiyannoi` (`ฯ`)、`paiyanyai` (`ฯลฯ`)、`baht` (`฿`)。
- **半角标点与泰语专用符号**（`thai_roman` / `thai_roman_fuzzy`）：
  - 半角状态下所有常规标点均直接输出半角 ASCII 符号（不会输出中文全角标点，包括 `%`、`*`、`/` 等）。
  - 按 **`$`** 弹出货币符号菜单（首项 **`฿`**，以及 `$`、`€`、`£`、`¥`）。
  - 按 **`\`** 弹出泰语专用符号菜单（`฿`、`ฯ`、`ๆ`、`ฯลฯ`、`๏`、`๚`、`๛`、`\`）。
- **泰文数字 (`๐`~`๙`)**：
  - `sun` (`๐`), `nueng` (`๑`), `song` (`๒`), `sam` (`๓`), `si` (`๔`), `ha` (`๕`), `hok` (`๖`), `chet` (`๗`), `paet` (`๘`), `kao` (`๙`)。

##### 4. 泰语发音提示开关（`spelling_hints`）
默认候选词右侧会显示泰语罗马音与声调提示（如 `สวัสดี [sa2 wat2 dii1]`）。
- 如需关闭提示，可将 `thai_roman.schema.yaml`（或 `thai_roman_fuzzy.schema.yaml`）中的 `spelling_hints: 8` 改为 `0`，或在用户文件夹新建 `thai_roman.custom.yaml` / `thai_roman_fuzzy.custom.yaml`：
  ```yaml
  patch:
    translator/spelling_hints: 0
  ```

#### （二）方案二：`thai_roman_fuzzy`（泰语拼音·模糊音）
对于中文母语者和习惯使用汉语拼音输入的群体来说，泰语存在**送气 / 不送气**（如 `k`-`kh`、`p`-`ph`、`t`-`th`）与**清音 / 浊音**（`b`-`p`、`d`-`t`）的声母对立，以及**尾辅音**（`p`/`t`/`k`）的听辨难点和键入习惯差异，中文母语者常难以适应。模糊音版通过 `speller/algebra` 规则在 `thai_roman` 词库之上派生容错拼写（词库仍保留准确编码，故候选注音**始终准确**）：

| 模糊方向 | 说明 | 输入示例 | 命中 |
| :--- | :--- | :--- | :--- |
| `kh → k` | 送气漏 h | `kopkun` | **ขอบคุณ** |
| `ph → p` | 送气漏 h | `pom` | **ผม** |
| `th → t` | 送气漏 h | `tam` / `tii` | **ทำ** / **ที่** |
| `b ↔ p` | 清浊不分 | `paan` | **บ้าน** |
| `d ↔ t` | 清浊不分 | `tii` / `dong` | **ดี** / **ต้อง** |
| 尾 `p/t/k → b/d/g` | 尾辅音容错 | `krab` | **ครับ** |

> 说明：为降低重码率：
>1.模糊音仅单向作用于「送气漏 h」（`kh→k`、`ph→p`、`th→t`），反向（`k→kh`、`p→ph`、`t→th`）不启用；
>2.清浊（`b↔p`、`d↔t`）为双向；尾辅音（`p→b`、`t→d`、`k→g`）为单向容错（输入 `b/d/g` 命中准确拼写的 `p/t/k`）。
>3.刻意**不**做 `b↔ph` 这类跨度大的组合（绝大多数使用者可区分）。
>所有模糊匹配的候选注音均为**准确罗马音**（如输入 `krab` 得到 **ครับ**，注音显示 `khrap4` 而非 `krab`）。
>若无需模糊音，直接使用 `thai_roman` 精确版即可，两个方案可同时勾选、按需切换。

#### （三）方案三：`thai_kedmanee`（泰语标准键盘）
切换至“泰语键盘”后，按键映射完全遵循泰国工业标准 **TIS 820-2538 (Kedmanee)**，按键直接上屏。


### 三、引用来源与鸣谢

#### 引用来源（References & Data Sources）
1. **转写与音韵规范**：泰国皇家学会转写系统 (RTGS, Royal Society of Thailand, 1999) 及 Paiboon 实用音标系统。
2. **键盘布局国家标准**：泰国工业标准学会 TIS 820-2538 (*Standard for Thai Character Keys on Computer Keyboards - Kedmanee Layout*, 1995)。
3. **词汇与词频语料库**：朱拉隆功大学语言学系泰国国家语料库 (Thai National Corpus, TNC)，词频表引自 `pythainlp/corpus/tnc_freq.txt` (CC0-1.0 Public Domain)。
4. **审校发音词典**：Charin Polpanumas & AWS Labs, `fastthaig2p_ipa.json` ([FastThaiG2P](https://github.com/awslabs/FastThaiG2P), Apache License 2.0)。

#### 数据来源与许可证（Data Sources & Licenses）
- **自有内容**：本项目方案配置（`*.schema.yaml`）、配方（`thai.recipe.yaml`）、构建脚本（`tools/build_dicts.py`）、单字/键位表（`thai_roman.chars.dict.yaml`、`thai_kedmanee.dict.yaml`）及文档采用 **[MIT License](./LICENSE)**。
- **衍生词库 `thai_roman.words.dict.yaml`** 基于下列第三方开源数据构建，完整署名、改动说明与 **Apache License 2.0** 许可证全文见 **[THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)**：
  - `fastthaig2p_ipa.json`（FastThaiG2P，Charin Polpanumas & AWS Labs）：**Apache License 2.0**（经 `tools/build_dicts.py` 转换为拉丁拼音 + `1`–`5` 声调编码，过滤非泰文与超 6 音节词，生成简拼，并手动补充 26 条短语和地名）。
  - `tnc_freq.txt`（朱拉隆功大学 TNC 词频表，引自 PyThaiNLP）：PyThaiNLP `corpus_license.md` 标注为 **CC0-1.0**（仅取词频作候选排序权重，不含语料原文；原始 TNC 语料版权口径存在未尽明确之处，下游商业或大规模分发请核验上游最新声明）。
  - PyThaiNLP 语料分发仓库：**Apache License 2.0**（仅作数据获取来源，未捆绑其源代码）。

#### 鸣谢（Acknowledgements）
- **[Rime Input Method Engine (中州韵输入法引擎)](https://rime.im/)**：感谢佛振（@lotem）及 Rime 开源社区。
- **[PyThaiNLP Project](https://github.com/PyThaiNLP/pythainlp)**：感谢 Wannaphong Phatthiyaphaibun 及 PyThaiNLP 社区。
- **[FastThaiG2P](https://github.com/awslabs/FastThaiG2P) & [TLTK](https://github.com/attapol/tltk)**：感谢 Charin Polpanumas 与朱拉隆功大学语言技术团队。
- **[rime-cantonese (粤拼)](https://github.com/CanCLID/rime-cantonese) & [rime-ipa](https://github.com/rime/rime-ipa)**：架构与拼写运算设计参考。

---

<a id="english"></a>

## 🇬🇧 English Documentation

An open-source **Thai input method** package for the **[Rime Input Method Engine](https://rime.im/)** (Weasel on Windows, Squirrel on macOS, ibus-rime / fcitx5-rime on Linux, Trime on Android). Architecturally inspired by [rime-cantonese](https://github.com/CanCLID/rime-cantonese) (Jyutping) and [rime-ipa](https://github.com/rime/rime-ipa).

Once installed, three independent Thai input schemas are available:

| Schema ID | Display Name | Use Case | Key Features |
| :--- | :--- | :--- | :--- |
| **`thai_roman`** | **泰語拼音** (Thai Romanization) | Type Thai phonetically using Latin letters (RTGS / Paiboon) | **23,800+ core words** ranked by corpus frequency; **tone-free typing** by default, vowel-length tolerance, initial-letter abbreviations, single-character lookup for all 44 consonants & vowel marks, and configurable pronunciation hints (`spelling_hints`) |
| **`thai_roman_fuzzy`** | **(Recommended)泰語拼音·模糊音** (Thai Romanization + Fuzzy) | **(Recommended)** For Chinese native speakers and others who find it hard to distinguish or are unaccustomed to using Thai **aspiration / voicing / final-consonant** spellings | Same as `thai_roman`, plus fuzzy tolerance: dropped-aspiration (`kh→k`, `ph→p`, `th→t`), voicing confusion (`b↔p`, `d↔t`) and final-consonant (`p/t/k→b/d/g`), with always-accurate hints |
| **`thai_kedmanee`** | **泰語鍵盤** (Thai Kedmanee) | Touch-typing with the standard Thai keyboard layout | Full **TIS 820-2538 (Kedmanee)** national standard layout inside Rime without switching OS language bars; direct single-key commit |

### 1. Installation

First install the [Rime Input Method Engine](https://rime.im/); for Rime configuration details refer to the official Rime documentation (there is hardly anything to configure).

#### Option A: Via Weasel GUI on Windows (Recommended)
1. Right-click the Weasel tray icon → select **"Input Method Settings (輸入法設定)"**.
2. Click **"Get more input schemas... (獲取更多輸入方案…)"** at the bottom-left corner.
3. Type the repository name in the console window and press Enter:
   ```text
   flexlpf/rime-thai
   ```
4. Check **"泰語拼音"**, **"泰語拼音·模糊音"** and/or **"泰語鍵盤"** in the pop-up dialog and confirm to deploy. Use `Ctrl` + `grave` (the `grave` key is above Tab, to the left of the `1` key) to switch the active input method.

#### Option B: Via `plum` (`rime-install`) CLI
```bash
bash rime-install flexlpf/rime-thai
```

#### Option C: Manual / Git Clone
Copy all `*.yaml` files into your Rime **User Data Directory** (`%APPDATA%\Rime` on Windows, `~/Library/Rime` on macOS, `~/.config/ibus/rime` or `~/.local/share/fcitx5/rime` on Linux), and enable the schemas in `default.custom.yaml`:
```yaml
patch:
  schema_list:
    - {schema: thai_roman}        # Thai Romanization (precise)
    - {schema: thai_roman_fuzzy}  # Thai Romanization + fuzzy (aspiration/voicing tolerance)
    - {schema: thai_kedmanee}     # Thai Kedmanee Keyboard
```
Then run **Deploy (重新部署)**.

### 2. Usage Guide (`thai_roman`)

#### Word & Phrase Input (Tone-Free by Default)
You do **not** need to type tone marks for daily typing. Speller algebra automatically handles tone-free input, short/long vowel tolerance (`aa/a`, `ii/i`, `uu/u`, `ee/e`, `oo/o`), Paiboon variants (`bp/p`, `dt/t`, `g/k`, `j/ch`, `eu/ue`, `er/oe`, `or/oo`), and syllable initials:

| Thai | Meaning | Tone-Free Input (Default) | Variant / Long Vowel | With Tone Numbers (1-5) | Initials Abbrev |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **สวัสดี** | Hello | `sawatdi` | `sawatdii` | `sa2wat2dii1` | `swd` |
| **ขอบคุณ** | Thank you | `khopkhun` | `khorpkhun` / `khoopkhun` | `khoop2khun1` | `kk` / `khkh` |
| **ไม่เป็นไร** | No problem | `maipenrai` | `maibpenrai` | `mai3pen1rai1` | `mpr` |
| **ภาษาไทย** | Thai language | `phasathai` | `phaasaathai` | `phaa1saa5thai1` | `pst` / `phsth` |
| **กรุงเทพฯ** | Bangkok | `krungthep` | `grungtheep` | `krung1theep3` | `kt` / `krth` |
| **ใบเสนอราคา** | Quotation | `baisanoerakha` | `baisanerrakha` | `bai1sa2noee5raa1khaa1` | `bsnrk` |

#### Tone Filtering (`1`–`5`) & Candidate Selection (`6`–`0`)
To narrow down homophones, append a tone digit `1`–`5` at the end of a syllable (legacy letter shortcuts have been removed to avoid conflicts with spellings such as `er`). Each page shows **5 candidates**, selected with **`6`–`0`** (Space still commits the 1st candidate; `-`/`=` or `,`/`.` pages through candidates):
- **`1`**: Mid tone (สามัญ, `˧`) — e.g., `maa1` → มา
- **`2`**: Low tone (เอก, `˨˩`) — e.g., `mai2` → ใหม่
- **`3`**: Falling tone (โท, `˥˩`) — e.g., `mai3` → ไม่
- **`4`**: High tone (ตรี, `˦˥`) — e.g., `maa4` → ม้า, `naam4` → น้ำ
- **`5`**: Rising tone (จัตวา, `˩˩˦`) — e.g., `maa5` → หมา, `mai5` → ไหม

#### Single-Character & Component Input
- **44 Consonants**: Type either the consonant sound (`k`, `kh`, `ch`, `s`, `th`, `ph`, etc.) or its traditional acrophonic name (`kokai` → `ก`, `khokhai` → `ข`, `khokhwai` → `ค`, `ngongu` → `ง`, `chochan` → `จ`, `sosuea` → `ส`, `thothahan` → `ท`, `popla` → `ป`, `phophan` → `พ`, `moma` → `ม`, `roruea` → `ร`, `loling` → `ล`, `wowaen` → `ว`, `oang` → `อ`, `hohip` → `ห`, etc.).
- **Vowels & Diacritics**: `saraa` (`ะ`), `saraaa` (`า`), `maihanakat` (`ั`), `saraam` (`ำ`), `sarai` (`ิ`), `saraii` (`ี`), `saraue` (`ึ`), `sarauee` (`ื`), `sarau` (`ุ`), `sarauu` (`ู`), `sarae` (`เ`), `saraae` (`แ`), `sarao` (`โ`), `maimuan` (`ใ`), `maimalai` (`ไ`), `maiek` (`่`), `maitho` (`้`), `maitri` (`๊`), `maichattawa` (`๋`), `maitaikhu` (`็`), `karan` (`์`), `maiyamok` (`ๆ`), `paiyannoi` (`ฯ`), `baht` (`฿`).
- **Half-Shape Punctuation & Thai Symbols**: In half-shape mode, standard punctuation keys (including `%`, `*`, `/`) commit direct ASCII half-width characters (no Chinese full-width punctuation). Press **`$`** for currency symbols starting with **`฿`** (`฿`, `$`, `€`, `£`, `¥`), and **`\`** for Thai special symbols (`฿`, `ฯ`, `ๆ`, `ฯลฯ`, `๏`, `๚`, `๛`, `\`).
- **Thai Numerals (`๐`–`๙`)**: `sun` (`๐`), `nueng` (`๑`), `song` (`๒`), `sam` (`๓`), `si` (`๔`), `ha` (`๕`), `hok` (`๖`), `chet` (`๗`), `paet` (`๘`), `kao` (`๙`).

#### Pronunciation Hints Toggle (`spelling_hints`)
By default, romanized pronunciation hints are shown next to candidates (`spelling_hints: 8`). To disable them, set `translator/spelling_hints: 0` in `thai_roman.custom.yaml` (and/or `thai_roman_fuzzy.custom.yaml`).

#### Fuzzy Schema (`thai_roman_fuzzy`)
For Chinese native speakers and those accustomed to Chinese pinyin input, Thai distinguishes **aspirated vs. unaspirated** onsets (`k`–`kh`, `p`–`ph`, `t`–`th`), **voiced vs. voiceless** onsets (`b`–`p`, `d`–`t`), and **final consonants** (`p`/`t`/`k`) — contrasts that are hard to hear and involve different typing habits, so Chinese speakers often find them hard to adapt to. The fuzzy schema derives tolerant spellings via `speller/algebra` on top of the `thai_roman` lexicon (which keeps accurate codes, so candidate hints are **always accurate**):

| Fuzzy Direction | Meaning | Type | Example | Matches |
| :--- | :--- | :--- | :--- | :--- |
| `kh → k` | dropped aspiration | unidirectional | `kopkun` | **ขอบคุณ** |
| `ph → p` | dropped aspiration | unidirectional | `pom` | **ผม** |
| `th → t` | dropped aspiration | unidirectional | `tam` / `tii` | **ทำ** / **ที่** |
| `b ↔ p` | voicing confusion | bidirectional | `paan` | **บ้าน** |
| `d ↔ t` | voicing confusion | bidirectional | `tii` / `dong` | **ดี** / **ต้อง** |
| final `p/t/k → b/d/g` | final-consonant tolerance | unidirectional | `krab` | **ครับ** |

> To reduce duplicate candidates:
> 1. Dropped-aspiration rules are **unidirectional** — typing the unaspirated form (`k` / `p` / `t`) surfaces aspirated candidates (`kh` / `ph` / `th`), but typing `kh` / `ph` / `th` does **not** surface unaspirated candidates;
> 2. Voicing rules (`b↔p`, `d↔t`) are bidirectional; final-consonant rules are unidirectional (`p→b`, `t→d`, `k→g`; typing `b` / `d` / `g` matches the accurate `p` / `t` / `k`);
> 3. `b↔ph` is deliberately **not** provided (most users can distinguish it).
> All fuzzy-matched candidates show the **accurate** romanization (e.g. typing `krab` yields **ครับ**; the hint shows `khrap4`, not `krab`).
> If you don't need fuzzy input, just use the precise `thai_roman`; both schemas can be enabled and switched on demand.

---

### 3. References & Acknowledgements

#### References & Data Sources
1. **Romanization Standard**: Royal Society of Thailand, *Principles of Romanization for Thai Script by Transcription Method (RTGS)*, 1999; and the Paiboon practical phonetic system.
2. **Keyboard Standard**: Thai Industrial Standards Institute, **TIS 820-2538** (*Standard for Thai Character Keys on Computer Keyboards - Kedmanee Layout*), 1995.
3. **Word Frequency Corpus**: **Thai National Corpus (TNC)**, Department of Linguistics, Faculty of Arts, Chulalongkorn University (`pythainlp/corpus/tnc_freq.txt`, CC0-1.0 Public Domain).
4. **IPA Pronunciation Lexicon**: Charin Polpanumas & AWS Labs, `fastthaig2p_ipa.json` ([FastThaiG2P](https://github.com/awslabs/FastThaiG2P), Apache License 2.0).

#### Data Sources & Licenses
- **First-party code, schemas, scripts, char/keyboard tables, and docs**: **[MIT License](./LICENSE)**.
- **Derived lexicon (`thai_roman.words.dict.yaml`)**: Built from FastThaiG2P (`fastthaig2p_ipa.json`, **Apache-2.0**, converted to Latin romanization + tone digits `1`–`5` with abbreviations and 26 curated entries including place names), TNC word frequencies (`tnc_freq.txt`, listed as **CC0-1.0** in PyThaiNLP `corpus_license.md`, used for ranking weights only; downstream redistributors should verify upstream TNC terms), and distributed via PyThaiNLP (**Apache-2.0**). See **[THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)** for full notices, modification disclosures, and the complete Apache-2.0 license text.

#### Acknowledgements
- **[Rime Input Method Engine (中州韻)](https://rime.im/)**: thanks to GONG Chen (@lotem) and the Rime open-source community.
- **[PyThaiNLP Project](https://github.com/PyThaiNLP/pythainlp)**: thanks to Wannaphong Phatthiyaphaibun and the PyThaiNLP community.
- **[FastThaiG2P](https://github.com/awslabs/FastThaiG2P) & [TLTK](https://github.com/attapol/tltk)**: thanks to Charin Polpanumas and the Chulalongkorn University language-technology team.
- **[rime-cantonese (Jyutping)](https://github.com/CanCLID/rime-cantonese) & [rime-ipa](https://github.com/rime/rime-ipa)**: architecture and speller-algebra design reference.

---

<a id="ภาษาไทย"></a>

## 🇹🇭 คำอธิบายภาษาไทย (Thai Documentation)

**`rime-thai`** คือชุดแป้นพิมพ์ภาษาไทยแบบโอเพนซอร์สสำหรับ **[Rime Input Method Engine](https://rime.im/)** (รองรับทั้ง Weasel บน Windows, Squirrel บน macOS, ibus-rime / fcitx5-rime บน Linux และ Trime บน Android) ออกแบบโครงสร้างโดยอ้างอิงจาก [rime-cantonese](https://github.com/CanCLID/rime-cantonese) และ [rime-ipa](https://github.com/rime/rime-ipa)

ประกอบด้วยผังการพิมพ์ **3 รูปแบบ** ที่เลือกเปิดใช้งานได้พร้อมกัน:

| รหัสผัง (Schema ID) | ชื่อที่แสดง | ลักษณะการใช้งาน | จุดเด่น |
| :--- | :--- | :--- | :--- |
| **`thai_roman`** | **泰語拼音** (พินอินภาษาไทย / คาราโอเกะ) | พิมพ์ภาษาไทยด้วยอักษรโรมันตามเสียงอ่าน (RTGS / Paiboon) | คลังคำศัพท์ความถี่สูงกว่า **23,800+ คำ**; พิมพ์ได้ทันที**โดยไม่ต้องใส่วรรณยุกต์**, รองรับการย่อเสียงสระสั้น-ยาว, พิมพ์ตัวย่อพยัญชนะต้น, พิมพ์พยัญชนะไทยครบทั้ง 44 ตัว และมีสวิตช์เปิด/ปิดคำใบ้การออกเสียง (`spelling_hints`) |
| **`thai_roman_fuzzy`** | **泰語拼音·模糊音** (พินอินภาษาไทยแบบผ่อนปรน) | **(แนะนำ)**สำหรับผู้พูดภาษาจีนเป็นภาษาแม่และผู้ที่แยกแยะได้ยากหรือไม่คุ้นเคยกับการสะกดเสียง**ธนิต / โฆษะ / ตัวสะกด**ในภาษาไทย | เหมือน `thai_roman` ทุกประการ แต่เพิ่มการผ่อนปรนเสียงพยัญชนะ: ตกหล่นเสียงธนิต (`kh→k`, `ph→p`, `th→t`), สับสนเสียงโฆษะ-อโฆษะ (`b↔p`, `d↔t`) และตัวสะกด (`p/t/k→b/d/g`) พร้อมคำใบ้ที่แม่นยำเสมอ |
| **`thai_kedmanee`** | **泰語鍵盤** (แป้นพิมพ์เกษมณี) | พิมพ์สัมผัสตามผังแป้นพิมพ์ภาษาไทยมาตรฐาน | ตรงตามมาตรฐานผลิตภัณฑ์อุตสาหกรรม **มอก. 820-2538 (Kedmanee)** ทุกปุ่ม สลับภาษาภายใน Rime ได้ทันทีโดยไม่ต้องเปลี่ยนภาษาของระบบปฏิบัติการ |

### 1. วิธีการติดตั้ง (Installation)

ก่อนอื่นให้ติดตั้ง [Rime Input Method Engine](https://rime.im/) สำหรับวิธีตั้งค่า Rime โปรดดูเอกสารอย่างเป็นทางการของ Rime (แทบไม่มีอะไรต้องตั้งค่าเพิ่มเติม)

#### วิธีที่ 1: ติดตั้งผ่านหน้าต่างตั้งค่าของ Weasel บน Windows (แนะนำ)
1. คลิกขวาที่ไอคอน Weasel บนแถบงาน (Taskbar) → เลือก **"ตั้งค่าแป้นพิมพ์ (輸入法設定)"**
2. คลิกปุ่ม **"รับผังแป้นพิมพ์เพิ่มเติม... (獲取更多輸入方案…)"** ที่มุมซ้ายล่าง
3. พิมพ์ชื่อคลังโค้ดด้านล่างลงในหน้าต่างคำสั่งแล้วกด Enter:
   ```text
   flexlpf/rime-thai
   ```
4. เมื่อดาวน์โหลดเสร็จสิ้น ให้ติ๊กเลือก **"泰語拼音"**, **"泰語拼音·模糊音"** และ/หรือ **"泰語鍵盤"** แล้วกดยืนยันเพื่อประมวลผล (Deploy) สลับแป้นพิมพ์ปัจจุบันด้วยปุ่ม `Ctrl` + `grave` (ปุ่ม `grave` อยู่เหนือปุ่ม Tab ด้านซ้ายของปุ่มเลข `1`)

#### วิธีที่ 2: ติดตั้งผ่านบรรทัดคำสั่ง `plum` (`rime-install`)
```bash
bash rime-install flexlpf/rime-thai
```

#### วิธีที่ 3: คัดลอกไฟล์ด้วยตนเอง (Manual Installation)
คัดลอกไฟล์ `*.yaml` ทั้งหมดไปยังโฟลเดอร์ข้อมูลผู้ใช้ของ Rime (`%APPDATA%\Rime` บน Windows หรือ `~/Library/Rime` บน macOS) จากนั้นเพิ่มรายการในไฟล์ `default.custom.yaml`:
```yaml
patch:
  schema_list:
    - {schema: thai_roman}        # พิมพ์ภาษาไทยด้วยอักษรโรมัน (แม่นยำ)
    - {schema: thai_roman_fuzzy}  # พินอินภาษาไทยแบบผ่อนปรน (ธนิต/โฆษะ)
    - {schema: thai_kedmanee}     # แป้นพิมพ์เกษมณีมาตรฐาน
```
บันทึกไฟล์แล้วสั่ง **Deploy (重新部署)**

### 2. วิธีใช้งาน `thai_roman` (การพิมพ์ด้วยอักษรโรมัน)

- **พิมพ์คำศัพท์โดยไม่ต้องใส่วรรณยุกต์**:
  - พิมพ์ `sawatdi` หรือ `sawatdii` หรือตัวย่อ `swd` → **สวัสดี**
  - พิมพ์ `khopkhun` หรือ `kk` → **ขอบคุณ**
  - พิมพ์ `maipenrai` หรือ `mpr` → **ไม่เป็นไร**
  - พิมพ์ `phasathai` → **ภาษาไทย**
  - พิมพ์ `krungthep` → **กรุงเทพฯ**
  - พิมพ์ `baisanoerakha` → **ใบเสนอราคา**
- **การระบุเสียงวรรณยุกต์ (`1`–`5`) และปุ่มเลือกคำ (`6`–`0`)** (นำปุ่มลัดตัวอักษรเดิมออกเพื่อไม่ให้ชนกับการสะกดอย่าง `er`; แสดงหน้าละ **5 ตัวเลือก** กด **`6`–`0`** เลือกคำ, Space เลือกคำแรก, `-`/`=` หรือ `,`/`.` เปลี่ยนหน้า):
  - `1` = เสียงสามัญ (เช่น `maa1` → มา)
  - `2` = เสียงเอก (เช่น `mai2` → ใหม่)
  - `3` = เสียงโท (เช่น `mai3` → ไม่)
  - `4` = เสียงตรี (เช่น `maa4` → ม้า, `naam4` → น้ำ)
  - `5` = เสียงจัตวา (เช่น `maa5` → หมา, `mai5` → ไหม)
- **การพิมพ์พยัญชนะเดี่ยวทั้ง 44 ตัว สระ วรรณยุกต์ และตัวเลขไทย**:
  - พิมพ์ชื่อพยัญชนะโดยตรง เช่น `kokai` (`ก`), `khokhai` (`ข`), `khokhwai` (`ค`), `ngongu` (`ง`), `chochan` (`จ`), `sosuea` (`ส`), `thothahan` (`ท`), `popla` (`ป`), `phophan` (`พ`), `moma` (`ม`), `roruea` (`ร`), `loling` (`ล`), `wowaen` (`ว`), `oang` (`อ`), `hohip` (`ห`)
  - พิมพ์สระและวรรณยุกต์ เช่น `saraa` (`ะ`), `saraaa` (`า`), `sarai` (`ิ`), `saraii` (`ี`), `maiek` (`่`), `maitho` (`้`), `maitri` (`๊`), `maichattawa` (`๋`), `karan` (`์`), `maiyamok` (`ๆ`), `baht` (`฿`)
  - **เครื่องหมายวรรคตอนแบบครึ่งความกว้างและสัญลักษณ์ไทย**: ปุ่มเครื่องหมายมาตรฐาน (รวม `%`, `*`, `/`) ส่งออกอักขระ ASCII ครึ่งความกว้างโดยตรง (ไม่มีเครื่องหมายเต็มความกว้างแบบจีน); กด **`$`** เพื่อเลือกสกุลเงินโดยมี **`฿`** เป็นตัวแรก และกด **`\`** เพื่อเลือกสัญลักษณ์ไทย (`฿`, `ฯ`, `ๆ`, `ฯลฯ`, `๏`, `๚`, `๛`, `\`)
  - พิมพ์ตัวเลขไทย (`๐`–`๙`) ด้วยคำอ่าน: `sun` (`๐`), `nueng` (`๑`), `song` (`๒`), `sam` (`๓`), `si` (`๔`), `ha` (`๕`), `hok` (`๖`), `chet` (`๗`), `paet` (`๘`), `kao` (`๙`)
- **การเปิด/ปิดคำใบ้การออกเสียง (`spelling_hints`)**:
  - หากต้องการซ่อนคำใบ้เสียงอ่านภาษาอังกฤษท้ายคำตัวเลือก ให้แก้ไขค่า `spelling_hints: 0` ในไฟล์ `thai_roman.schema.yaml` / `thai_roman_fuzzy.schema.yaml` หรือกำหนดใน `thai_roman.custom.yaml` / `thai_roman_fuzzy.custom.yaml`
- **ผังผ่อนปรน (`thai_roman_fuzzy`)**: สำหรับผู้พูดภาษาจีนเป็นภาษาแม่และผู้ที่คุ้นเคยกับการพิมพ์พินอินจีน ภาษาไทยมีความแตกต่างระหว่างเสียง**ธนิต / สิถิล** (`k`–`kh`, `p`–`ph`, `t`–`th`), **โฆษะ / อโฆษะ** (`b`–`p`, `d`–`t`) และ**ตัวสะกด** (`p`/`t`/`k`) ซึ่งเป็นจุดที่ฟังยากและมีความเคยชินในการพิมพ์ที่แตกต่าง จนผู้พูดภาษาจีนมักปรับตัวได้ยาก ผังนี้เพิ่มรหัสผ่อนปรนผ่าน `speller/algebra` (คลังคำเก็บรหัสแม่นยำ ทำให้คำใบ้การออกเสียง**แม่นยำเสมอ**): ตกหล่นเสียงธนิต `kh→k`, `ph→p`, `th→t` (ทางเดียว), สับสนเสียงโฆษะ-อโฆษะ `b↔p`, `d↔t` (สองทาง) และตัวสะกด `p→b`, `t→d`, `k→g` (พิมพ์ `b`/`d`/`g` ได้คำสะกดแม่นยำ `p`/`t`/`k`) โดยจงใจ**ไม่**ทำ `b↔ph` (คนส่วนใหญ่แยกได้) คำใบ้การออกเสียงของทุกคำที่ตรงด้วยการผ่อนปรนจะแสดง**อักษรโรมันที่แม่นยำ**เสมอ (เช่น พิมพ์ `krab` ได้ **ครับ** คำใบ้แสดง `khrap4` ไม่ใช่ `krab`) หากไม่ต้องการใช้ ให้เลือก `thai_roman` ตามปกติ ทั้งสองผังเปิดพร้อมกันและสลับใช้ได้ทันที

### 3. แหล่งอ้างอิงและกิตติกรรมประกาศ (References & Acknowledgements)

#### แหล่งอ้างอิง (References & Data Sources)
1. **หลักเกณฑ์การถอดอักษรไทยเป็นอักษรโรมันแบบถ่ายเสียง (RTGS)** โดยสำนักงานราชบัณฑิตยสภา (1999) และระบบสัทอักษรแบบ Paiboon
2. **มาตรฐานผลิตภัณฑ์อุตสาหกรรม มอก. 820-2538 (TIS 820-2538)** ผังแป้นพิมพ์ภาษาไทยแบบเกษมณี โดยสำนักงานมาตรฐานผลิตภัณฑ์อุตสาหกรรม (1995)
3. **คลังข้อมูลภาษาไทยแห่งชาติ (Thai National Corpus - TNC)** ภาควิชาภาษาศาสตร์ คณะอักษรศาสตร์ จุฬาลงกรณ์มหาวิทยาลัย (`pythainlp/corpus/tnc_freq.txt`, CC0-1.0 Public Domain)
4. **พจนานุกรมคำอ่านสัทอักษรสากล FastThaiG2P** โดย Charin Polpanumas และ AWS Labs, `fastthaig2p_ipa.json` ([FastThaiG2P](https://github.com/awslabs/FastThaiG2P), Apache License 2.0)

#### แหล่งข้อมูลและสัญญาอนุญาต (Data Sources & Licenses)
- **ไฟล์ต้นฉบับของโครงการ** (ผังแป้นพิมพ์ สคริปต์ ตารางอักขระ/แป้นพิมพ์ และเอกสาร): เผยแพร่ภายใต้ **[MIT License](./LICENSE)**
- **คลังคำศัพท์ `thai_roman.words.dict.yaml`**: สร้างจาก FastThaiG2P (`fastthaig2p_ipa.json`, **Apache-2.0**, แปลงเป็นอักษรโรมัน + วรรณยุกต์ `1`–`5` พร้อมตัวย่อและวลีที่คัดสรร 25 รายการ), ตารางความถี่คำ TNC (`tnc_freq.txt`, ระบุเป็น **CC0-1.0** ใน `corpus_license.md` ของ PyThaiNLP ใช้เป็นน้ำหนักจัดอันดับเท่านั้น ผู้แจกจ่ายต่อควรตรวจสอบเงื่อนไข TNC ต้นทางล่าสุด) และจัดหาผ่าน PyThaiNLP (**Apache-2.0**) ดูรายละเอียดการแก้ไขและข้อความสัญญาอนุญาต Apache-2.0 ฉบับเต็มได้ที่ **[THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)**

#### กิตติกรรมประกาศ (Acknowledgements)
- **[Rime Input Method Engine (中州韻)](https://rime.im/)**: ขอขอบคุณ GONG Chen (@lotem) และชุมชนโอเพนซอร์สของ Rime
- **[PyThaiNLP Project](https://github.com/PyThaiNLP/pythainlp)**: ขอขอบคุณ Wannaphong Phatthiyaphaibun และชุมชน PyThaiNLP
- **[FastThaiG2P](https://github.com/awslabs/FastThaiG2P) & [TLTK](https://github.com/attapol/tltk)**: ขอขอบคุณ Charin Polpanumas และทีมเทคโนโลยีภาษา จุฬาลงกรณ์มหาวิทยาลัย
- **[rime-cantonese (Jyutping)](https://github.com/CanCLID/rime-cantonese) & [rime-ipa](https://github.com/rime/rime-ipa)**: แหล่งอ้างอิงด้านสถาปัตยกรรมและการออกแบบ speller/algebra

---

## 📜 License

First-party code, schemas, scripts, character/keyboard tables, and documentation are released under the **[MIT License](./LICENSE)**. Third-party datasets used to build `thai_roman.words.dict.yaml` (including modification disclosures, TNC upstream caveats, and the full Apache License 2.0 text) are documented in **[THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)**.

---

### 🔍 常见问题与检索索引 (FAQ & Search Keywords)

- **Q: 如何用英文字母 / 拉丁字母在电脑上打泰语？（泰语拉丁字母输入法 / 泰语英文字母输入法）**
  - A: 安装本仓库的 `thai_roman`（泰语拼音）方案后，无需背诵复杂的泰文物理键盘分布，直接用键盘上的 26 个英文字母输入泰语发音（如打 `sawatdi` 出 `สวัสดี`，打 `khopkhun` 出 `ขอบคุณ`），支持忽略声调盲打与首字母简拼。
- **Q: 小狼毫（Weasel）/ 鼠须管（Squirrel）/ Rime 怎么添加泰语输入法？**
  - A: 在小狼毫「输入法设定」→「获取更多输入方案…」中输入 `flexlpf/rime-thai`，即可一键添加「泰語拼音」「泰語拼音·模糊音」与「泰語鍵盤（Kedmanee）」三套方案。

> **Keywords / 关键词**：Rime 泰语输入法、Rime 泰语输入方案、小狼毫泰语、鼠须管泰语、中州韵泰语、同文泰语、泰语拉丁字母输入法、泰语英文字母输入法、用英文字母打泰语、泰语拼音输入法、泰语罗马音输入法、泰文音标输入法、泰语模糊音、泰语标准键盘、Thai Input Method for Rime, Thai Phonetic Input Method, Thai Romanization IME, RTGS, Paiboon, Thai Kedmanee Keyboard, พิมพ์ภาษาไทยด้วยอักษรโรมัน, แป้นพิมพ์ภาษาไทย Rime, พินอินภาษาไทย.
