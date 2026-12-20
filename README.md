<p align="center">
  <a href="https://skill.urdeer.top/DeerPhotos"><img src="assets/icon.jpg" width="112" alt="鹿图DeerPhotos鹿头图标"></a>
</p>

<h1 align="center">鹿图DeerPhotos</h1>

<p align="center">用本名或昵称叫上鹿群的朋友，在Codex里为他们拍一张AI合照。</p>

<p align="center">
  <a href="https://github.com/Deer603/DeerPhotos/releases/latest"><img src="https://img.shields.io/github/v/release/Deer603/DeerPhotos?style=flat-square&amp;display_name=tag&amp;color=276749" alt="最新发行版"></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/Codex-Skill-333333?style=flat-square" alt="Codex技能"></a>
  <a href="#快速开始"><img src="https://img.shields.io/badge/tool-image__gen-555555?style=flat-square" alt="内置生图工具image_gen"></a>
  <a href="#角色参考"><img src="https://img.shields.io/badge/characters-14-276749?style=flat-square" alt="14位固定角色"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-333333?style=flat-square" alt="MIT许可证"></a>
  <a href="https://github.com/Deer603/DeerPhotos/stargazers"><img src="https://img.shields.io/github/stars/Deer603/DeerPhotos?style=flat-square&amp;color=555555" alt="GitHub Stars"></a>
</p>

<p align="center">
  <a href="https://skill.urdeer.top/DeerPhotos">鹿图官网</a> ·
  <a href="https://github.com/Deer603/DeerPhotos/releases/latest">下载鹿图</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#主要功能">主要功能</a> ·
  <a href="#场景示例">场景示例</a> ·
  <a href="#角色参考">角色参考</a> ·
  <a href="#维护人物档案">维护人物档案</a>
</p>

鹿图为[14位鹿群成员](#角色参考)准备了单人标准图和全身四视图，能识别99个别名。说一句“毛毛和企鹅去吃宵夜”，再接一句“还是他们，换到海边”，鹿图就会沿用两人的形象，换个地方再拍一张。

<p align="center"><img src="https://skill.urdeer.top/assets/deerphotos-campus.webp" width="920" alt="鹿群14位成员在湖南鹿业大学校门口合影"></p>

## 快速开始

鹿图需要能读取本地文件、查看参考图并调用生图工具的环境。它优先使用内置的`image_gen`。如果当前环境没有生图工具，鹿图会给出提示词和所需的参考图清单。

### 直接发给Codex

打开能访问GitHub并支持生图的Codex会话，复制下面这段提示词，就可以试拍上面的全员合照。

```text
使用GitHub上的Deer603/DeerPhotos skill画一张鹿群14位成员的横版合照。

大家在湖南农业大学校门口合影，把校门上的字改为“湖南鹿业大学”。前后排各7位，轩宝坐在前排中央的学步车里，钓鱼佬拿着钓竿，小蓝鱼咬着鱼钩悬在半空。每个人都要露出脸，校名要清晰完整。
```

想换个场景，保留开头的“使用GitHub上的Deer603/DeerPhotos skill画”，再写下人物、地点和动作。也可以接着说“保留这14位成员和校门，给大家戴上学士帽，别挡住鹿角”。

### 在Codex里安装

1. 打开[最新发行版](https://github.com/Deer603/DeerPhotos/releases/latest)，下载`Source code (zip)`并解压。也可以直接[下载main分支源码](https://github.com/Deer603/DeerPhotos/archive/refs/heads/main.zip)。
2. 找到直接包含`SKILL.md`的文件夹，改名为`DeerPhotos`，将整个文件夹放入`~/.codex/skills/`。如果已设置`CODEX_HOME`，则放入`$CODEX_HOME/skills/`。
3. 确认`DeerPhotos/`下的`SKILL.md`与`assets/`、`references/`在同一层。打开Codex新会话，输入`$deerphotos`调用鹿图。

安装后，直接输入`$deerphotos`并写下场景即可。例如“$deerphotos给鹿群全员拍一张海边日落合照”。

<details>
<summary>版本更新与本地备份</summary>

从[V4.0.1](https://github.com/Deer603/DeerPhotos/releases/tag/V4.0.1)起，鹿图从[Deer603/DeerPhotos](https://github.com/Deer603/DeerPhotos)检查并下载更新。如果旧版仍指向原仓库，请先备份本地修改，按上面的安装步骤手动更新一次，再打开新的Codex会话。

每次生成或修改照片前，鹿图会检查[main分支](https://github.com/Deer603/DeerPhotos/tree/main)的版本和提交。有更新时会尝试安装，并备份旧副本。联网检查或下载失败时，继续使用本地可用版本。Git工作区有未提交的改动时会跳过自动更新。

如果自行维护人物档案，请另存自定义内容。新版安装不会自动合并旧副本里的修改。详见[更新与恢复规则](references/updates.md)。

</details>

## 主要功能

- 用本名或昵称点名。同一人的多个称呼会合并为一位，动物和卡通角色保留各自的外形。
- 按动作选择参考角度。单人图提供面部与服饰细节，四视图帮助安排转身、侧身和背影。
- 安排多人合照时，结合参考身高、坐姿、地面高低和镜头远近调整比例。可以指定谁拿相机、谁站前排、谁不入镜。
- 在同一段对话里换背景、调整动作或增减人物。照片会附带场景记录，方便回看出场名单、参考图和提示词。可在请求中指定保存目录。

## 场景示例

从最初的湖边合照开始，试着在同一段对话里依次提出这3个要求。

| 继续说 | 画面变化 |
| --- | --- |
| 镜头移到钓别身后，其他不变 | 3人都在画面里，镜头从陈祖涵身后拍向湖面 |
| 让机器人拿手机给另外两人拍照，只要手机拍到的画面 | 邓宇航掌镜，陈祖涵和吴子轩入镜 |
| 还是这两人，换到傍晚的码头，保留小鱼和学步车 | 陈祖涵和吴子轩在码头入镜，保留咬钩的小鱼和学步车 |

单独描述新场景时，鹿图也会结合语境判断谁要出场。

| 独立请求 | 出场成员 |
| --- | --- |
| 叫上机器人、钓和xxbb去公园 | 邓宇航、陈祖涵、吴子轩 |
| 毛毛开着BYD去钓鱼 | 只有李彦臻。BYD指车，钓鱼是活动 |
| 轩宝盯着扫地机器人 | 只有吴子轩。扫地机器人是物件 |
| 毛毛、臻哥和企鹅一起吃宵夜 | 李彦臻和罗宇伦。前两个称呼指同一人 |
| 鹿子奇、鹿绍源和鹿去露营 | 魏子奇、詹绍源、涂腾辉 |
| 全员吃火锅，兔爷坐中间，狗别这次不来 | 涂腾辉居中，唐胤鑫不入镜，共13位 |

“全员”指档案里的14位成员。“我们”“他们”沿用最近确认的名单。更多说法见[指令变体与示例](references/instruction-variants.md)。

## 角色参考

点击本名可查看正方形白底无水印单人图。每张四视图从左到右依次展示正面、朝左侧面、朝右侧面和背面。下表列出常用称呼，英文别名不区分大小写。

| 本名 | 常用别名 | 参考身高 | 多角度参考 |
| --- | --- | --- | --- |
| [邓宇航](assets/characters/deng-yuhang/identity-square-v1.png) | 比样的、BYD、逼别、比样的机器人、机器人、BYD机器人 | 170cm | [四视图](assets/characters/deng-yuhang/turnaround-v1.png) |
| [陈祖涵](assets/characters/chen-zuhan/identity-square-v3.png) | 钓鱼佬、钓别、钓、狗鱼佬、勾鱼佬 | 165cm | [四视图](assets/characters/chen-zuhan/turnaround-v3.png) |
| [吴子轩](assets/characters/wu-zixuan/identity-square-v1.png) | 轩轩宝宝、xxbb、轩宝 | 不设身高 | [四视图](assets/characters/wu-zixuan/turnaround-v1.png) |
| [李彦臻](assets/characters/li-yanzhen/identity-square-v1.png) | 吉吉毛毛、毛毛、李彦毛、臻哥、蒸鸽、蒸哥、臭毛 | 175cm | [四视图](assets/characters/li-yanzhen/turnaround-v1.png) |
| [罗宇伦](assets/characters/luo-yulun/identity-square-v1.png) | 企鹅、扑克、朴客、撸一撸、录一录、臭扑克 | 175cm | [四视图](assets/characters/luo-yulun/turnaround-v1.png) |
| [彭鹏](assets/characters/peng-peng/identity-square-v1.png) | 彭鸟、鸟鸟、鸟别、臭鸟 | 175cm | [四视图](assets/characters/peng-peng/turnaround-v1.png) |
| [唐博釜](assets/characters/tang-bofu/identity-square-v1.png) | 唐伯虎、唐白虎、虎先锋、臭釜、臭虎 | 175cm | [四视图](assets/characters/tang-bofu/turnaround-v1.png) |
| [唐胤鑫](assets/characters/tang-yinxin/identity-square-v1.png) | 唐狗、tango、帅狗、狗别、臭狗 | 175cm | [四视图](assets/characters/tang-yinxin/turnaround-v1.png) |
| [涂腾辉](assets/characters/tu-tenghui/identity-square-v1.png) | 涂涂、鹿、鹿腾辉、兔爷、兔兔、涂爷、涂别、臭鹿 | 160cm | [四视图](assets/characters/tu-tenghui/turnaround-v2.png) |
| [魏子奇](assets/characters/wei-ziqi/identity-square-v1.png) | 拍别、魏别、维基吧、重庆别、青蛙、蛙别、鹿子奇、五子棋、臭蛙 | 180cm | [四视图](assets/characters/wei-ziqi/turnaround-v1.png) |
| [夏炜城](assets/characters/xia-weicheng/identity-square-v1.png) | 龟龟、龟炜城、夏别、龟别、龟头、臭龟 | 180cm | [四视图](assets/characters/xia-weicheng/turnaround-v1.png) |
| [詹绍源](assets/characters/zhan-shaoyuan/identity-square-v1.png) | 鹿绍源、困困、水豚、困别、战绩吧、詹味、展位、水豚噜噜 | 175cm | [四视图](assets/characters/zhan-shaoyuan/turnaround-v1.png) |
| [黎健毓](assets/characters/li-jianyu/identity-square-v1.png) | 寝委书记、书记、记记、记吧、黎书记、哆啦A梦、哆啦B梦、B梦、健叔、臭记 | 160cm | [四视图](assets/characters/li-jianyu/turnaround-v1.png) |
| [戴而](assets/characters/dai-er/identity-square-v1.png) | 戴尔、dell、臭而、臭鹅 | 185cm | [四视图](assets/characters/dai-er/turnaround-v1.png) |

身高用于合照构图，按站立时从脚底到头顶的距离计算，不含鹿角。吴子轩不设固定身高，按宝宝和学步车的相对大小安排。每张参考图独立构图，不能直接按图片里的像素高度比较身高。

<details>
<summary>展开对照14位成员的单人标准图和四视图</summary>

<table>
  <tr>
    <th>单人标准图</th>
    <th>全身四视图</th>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/deng-yuhang/identity-square-v1.png"><img src="assets/characters/deng-yuhang/identity-square-v1.png" width="154" alt="邓宇航的白底单人标准图"></a><br>邓宇航</td>
    <td align="center"><a href="assets/characters/deng-yuhang/turnaround-v1.png"><img src="assets/characters/deng-yuhang/turnaround-v1.png" width="416" alt="邓宇航的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/chen-zuhan/identity-square-v3.png"><img src="assets/characters/chen-zuhan/identity-square-v3.png" width="154" alt="陈祖涵的白底单人标准图"></a><br>陈祖涵</td>
    <td align="center"><a href="assets/characters/chen-zuhan/turnaround-v3.png"><img src="assets/characters/chen-zuhan/turnaround-v3.png" width="416" alt="陈祖涵的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/wu-zixuan/identity-square-v1.png"><img src="assets/characters/wu-zixuan/identity-square-v1.png" width="154" alt="吴子轩的白底单人标准图"></a><br>吴子轩</td>
    <td align="center"><a href="assets/characters/wu-zixuan/turnaround-v1.png"><img src="assets/characters/wu-zixuan/turnaround-v1.png" width="416" alt="吴子轩的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/li-yanzhen/identity-square-v1.png"><img src="assets/characters/li-yanzhen/identity-square-v1.png" width="154" alt="李彦臻，灰羽、中分黑发的鸽子"></a><br>李彦臻</td>
    <td align="center"><a href="assets/characters/li-yanzhen/turnaround-v1.png"><img src="assets/characters/li-yanzhen/turnaround-v1.png" width="416" alt="李彦臻的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/luo-yulun/identity-square-v1.png"><img src="assets/characters/luo-yulun/identity-square-v1.png" width="154" alt="罗宇伦，戴黑框眼镜的卷发企鹅"></a><br>罗宇伦</td>
    <td align="center"><a href="assets/characters/luo-yulun/turnaround-v1.png"><img src="assets/characters/luo-yulun/turnaround-v1.png" width="416" alt="罗宇伦的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/peng-peng/identity-square-v1.png"><img src="assets/characters/peng-peng/identity-square-v1.png" width="154" alt="彭鹏，灰白鸟头、橙色脸颊的拟人角色"></a><br>彭鹏</td>
    <td align="center"><a href="assets/characters/peng-peng/turnaround-v1.png"><img src="assets/characters/peng-peng/turnaround-v1.png" width="416" alt="彭鹏的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/tang-bofu/identity-square-v1.png"><img src="assets/characters/tang-bofu/identity-square-v1.png" width="154" alt="唐博釜，橙色黑条纹的老虎"></a><br>唐博釜</td>
    <td align="center"><a href="assets/characters/tang-bofu/turnaround-v1.png"><img src="assets/characters/tang-bofu/turnaround-v1.png" width="416" alt="唐博釜的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/tang-yinxin/identity-square-v1.png"><img src="assets/characters/tang-yinxin/identity-square-v1.png" width="154" alt="唐胤鑫，戴黑框眼镜的垂耳犬"></a><br>唐胤鑫</td>
    <td align="center"><a href="assets/characters/tang-yinxin/turnaround-v1.png"><img src="assets/characters/tang-yinxin/turnaround-v1.png" width="416" alt="唐胤鑫的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/tu-tenghui/identity-square-v1.png"><img src="assets/characters/tu-tenghui/identity-square-v1.png" width="154" alt="涂腾辉，穿西装、头顶分叉鹿角的雄鹿"></a><br>涂腾辉</td>
    <td align="center"><a href="assets/characters/tu-tenghui/turnaround-v2.png"><img src="assets/characters/tu-tenghui/turnaround-v2.png" width="416" alt="涂腾辉的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/wei-ziqi/identity-square-v1.png"><img src="assets/characters/wei-ziqi/identity-square-v1.png" width="154" alt="魏子奇，黑色中分短发的浅绿色青蛙"></a><br>魏子奇</td>
    <td align="center"><a href="assets/characters/wei-ziqi/turnaround-v1.png"><img src="assets/characters/wei-ziqi/turnaround-v1.png" width="416" alt="魏子奇的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/xia-weicheng/identity-square-v1.png"><img src="assets/characters/xia-weicheng/identity-square-v1.png" width="154" alt="夏炜城，背着橄榄色龟壳的乌龟"></a><br>夏炜城</td>
    <td align="center"><a href="assets/characters/xia-weicheng/turnaround-v1.png"><img src="assets/characters/xia-weicheng/turnaround-v1.png" width="416" alt="夏炜城的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/zhan-shaoyuan/identity-square-v1.png"><img src="assets/characters/zhan-shaoyuan/identity-square-v1.png" width="154" alt="詹绍源，暖棕色毛发、小圆耳的水豚"></a><br>詹绍源</td>
    <td align="center"><a href="assets/characters/zhan-shaoyuan/turnaround-v1.png"><img src="assets/characters/zhan-shaoyuan/turnaround-v1.png" width="416" alt="詹绍源的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/li-jianyu/identity-square-v1.png"><img src="assets/characters/li-jianyu/identity-square-v1.png" width="154" alt="黎健毓，黑发、戴眼镜的蓝白机器猫"></a><br>黎健毓</td>
    <td align="center"><a href="assets/characters/li-jianyu/turnaround-v1.png"><img src="assets/characters/li-jianyu/turnaround-v1.png" width="416" alt="黎健毓的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/characters/dai-er/identity-square-v1.png"><img src="assets/characters/dai-er/identity-square-v1.png" width="154" alt="戴而，戴波浪发箍、手持书册的白鹅"></a><br>戴而</td>
    <td align="center"><a href="assets/characters/dai-er/turnaround-v1.png"><img src="assets/characters/dai-er/turnaround-v1.png" width="416" alt="戴而的正面、左向侧面、右向侧面和背面"></a></td>
  </tr>
</table>

</details>

[V4.0.0](https://github.com/Deer603/DeerPhotos/releases/tag/V4.0.0)新增邓宇航、陈祖涵和吴子轩。原图未展示的侧面和背面由AI补全。部分角色的默认造型会随设定更新。例如，陈祖涵的原图是坐姿，当前标准图中他站着持竿，左胸口袋绣着小鱼。原图、四视图和提示词见[多角度参考与身高](references/standardized-views.md)。

## 维护人物档案

只改一张照片时，直接在请求里描述换装、姿势或道具。需要长期沿用的新设定，写入[人物档案](references/characters.json)。

| 要修改的内容 | 在档案中怎么改 |
| --- | --- |
| 昵称 | 加入`aliases`，用`readme_aliases`限定README展示的称呼 |
| 新成员 | 指明本名、别名和对应参考图，建立独立的`id`，将图片放入`assets/characters/<id>/` |
| 默认造型 | 保留原图，更新外观描述，并让`preferred_identity_reference`和`preferred_full_body_reference`分别指向当前单人图和四视图 |
| 多人比例 | 用`reference_height_cm`记录参考身高，单位为厘米。不设身高时填`null` |

生成照片时，场景描述和所选参考图会交给当前环境的生图工具。工具的使用规则、费用和额度取决于所用服务及账户。

## 许可

鹿图DeerPhotos采用[MIT许可证](LICENSE)，版权所有©2026 [urdeer.top](https://urdeer.top/)。
