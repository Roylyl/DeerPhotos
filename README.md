<p align="center">
  <img src="assets/icon.jpg" width="128" alt="鹿图DeerPhotos鹿头图标">
</p>

<h1 align="center">鹿图DeerPhotos</h1>

<p align="center">说出朋友的昵称和想拍的场景，生成一张属于你们的AI合照。</p>

<p align="center">
  <a href="VERSION"><img src="https://img.shields.io/badge/version-4.0.0-276749?style=flat-square" alt="版本4.0.0"></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/type-Agent_Skill-333333?style=flat-square" alt="Agent Skill"></a>
  <a href="#快速开始"><img src="https://img.shields.io/badge/tool-image__gen-555555?style=flat-square" alt="内置生图工具image_gen"></a>
  <a href="#角色参考"><img src="https://img.shields.io/badge/characters-14-276749?style=flat-square" alt="14位固定角色"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-333333?style=flat-square" alt="MIT许可证"></a>
  <a href="https://github.com/Roylyl/DeerPhotos/stargazers"><img src="https://img.shields.io/github/stars/Roylyl/DeerPhotos?style=flat-square&amp;color=555555" alt="GitHub Stars"></a>
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#主要功能">主要功能</a> ·
  <a href="#场景示例">场景示例</a> ·
  <a href="#角色参考">角色参考</a> ·
  <a href="#维护人物档案">维护人物档案</a> ·
  <a href="https://github.com/Roylyl/DeerPhotos/releases">发行版本</a>
</p>

鹿图是适用于Codex等Agent环境的生图技能。每位朋友都有固定形象，叫本名或昵称都可以。先说“毛毛和企鹅去吃宵夜”，再说“还是他们，换到海边”，就能让同一对角色出现在两个场景里。

[4.0.0](VERSION)新增邓宇航、陈祖涵和吴子轩，共收录[14位成员、99个别名](#角色参考)。每位成员都配有白底单人标准图和全身四视图。

<table align="center">
  <tr>
    <td align="center"><a href="assets/characters/deng-yuhang/identity-square-v1.png"><img src="assets/characters/deng-yuhang/identity-square-v1.png" width="236" alt="邓宇航，戴大框眼镜的银黑色机器人"></a><br>邓宇航·170cm<br><a href="assets/characters/deng-yuhang/turnaround-v1.png">查看四视图</a></td>
    <td align="center"><a href="assets/characters/chen-zuhan/identity-square-v3.png"><img src="assets/characters/chen-zuhan/identity-square-v3.png" width="236" alt="陈祖涵，穿小鱼刺绣外套，手持钓竿，小蓝鱼咬钩悬空"></a><br>陈祖涵·165cm<br><a href="assets/characters/chen-zuhan/turnaround-v3.png">查看四视图</a></td>
    <td align="center"><a href="assets/characters/wu-zixuan/identity-square-v1.png"><img src="assets/characters/wu-zixuan/identity-square-v1.png" width="236" alt="吴子轩，戴黑框圆眼镜、含着奶嘴坐在学步车里的卷发宝宝"></a><br>吴子轩·不设身高<br><a href="assets/characters/wu-zixuan/turnaround-v1.png">查看四视图</a></td>
  </tr>
</table>

## 快速开始

以下以Codex为例。运行鹿图需要Agent能读取本地文件、查看图片并调用生图工具。鹿图优先使用内置`image_gen`。

1. 从[发行页](https://github.com/Roylyl/DeerPhotos/releases)下载所需版本的源码压缩包，或[下载main分支源码](https://github.com/Roylyl/DeerPhotos/archive/refs/heads/main.zip)。
2. 解压后，将包含`SKILL.md`的整个文件夹改名为`DeerPhotos`，放入`~/.codex/skills/`。如果设置了`CODEX_HOME`，则放入`$CODEX_HOME/skills/`。
3. 确认`DeerPhotos/`下能直接看到`SKILL.md`、`assets/`和`references/`。在Codex会话中输入以下内容。

```text
$deerphotos
傍晚的湖边，BYD和轩宝看着钓鱼佬收竿，三个人都要入镜。
小蓝鱼咬住鱼钩，轩宝坐在学步车里。横着拍，像朋友用手机随手拍的。
```

这张合照里，邓宇航和吴子轩在看陈祖涵收竿。鹿图会随照片保存场景记录，方便回看出场名单、参考图和提示词。要把照片存到指定文件夹，可以在请求里写明路径。

临时使用时，也可以直接把解压后的[SKILL.md](SKILL.md)路径交给Agent，并保留完整目录。环境缺少生图工具时，鹿图会给出提示词和参考图清单。

<details>
<summary>版本检查与本地备份</summary>

每次生成或修改照片前，鹿图都会检查[main分支](https://github.com/Roylyl/DeerPhotos/tree/main)的版本和提交。有更新时会尝试安装，并备份旧副本。联网检查或下载失败时，继续使用本地可用版本。Git工作区有未提交的改动时会跳过自动更新。

如果自行维护人物档案，请另存自定义内容。新版安装不会自动合并旧副本里的修改。详见[更新与恢复规则](references/updates.md)。

</details>

## 主要功能

- 用本名或昵称指定角色。同一人的多个称呼合并为一位，动物和卡通角色保留各自的外形。
- 按动作选择参考角度。单人图提供面部与服饰细节，四视图帮助安排转身、侧身和背影。
- 安排多人合照时，结合参考身高、坐姿、地面高低和镜头远近调整比例。
- 分清谁在镜头里、谁在拍照、谁被排除。说“只换背景”时，沿用已确认的人物和动作。

## 场景示例

接着上面的湖边合照，可以在同一会话里逐条修改。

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

点击本名可查看1:1白底无水印单人图。每张四视图从左到右依次展示正面、朝左侧面、朝右侧面和背面。下表列出常用称呼，英文别名不区分大小写。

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

原图未展示的侧面和背面由AI补全。部分角色的默认造型会随设定更新。例如，陈祖涵的原图是坐姿，当前标准图中他站着持竿，左胸口袋绣着小鱼。原图、四视图和提示词见[多角度参考与身高](references/standardized-views.md)。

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

鹿图DeerPhotos采用[MIT许可证](LICENSE)，版权所有©2026 Roylyl。
