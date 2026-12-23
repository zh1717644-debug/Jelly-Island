# 果冻岛 · Jelly Island

[![白天的果冻岛全景，点击开始游玩 • Play Jelly Island](docs/island.webp)](https://jelly-island-4op2a7.aquafern8192.chatgpt.site/)

### [▶ 上岛逛逛 · Play in your browser](https://jelly-island-4op2a7.aquafern8192.chatgpt.site/)

转一转这块果冻，挑间喜欢的小屋，点一下就能飞过去。想慢慢走的话，切到漫游模式，戴上草帽沿着木栈桥去海边。码头停着快艇和水上飞机，天黑后记得回头看看灯塔。

Spin the jelly cube and pick a cabin to fly to. Or switch to Explore, put on your straw hat and take the boardwalk down to the beach. There’s a speedboat and a seaplane at the dock. After dark, look back for the lighthouse.

| 沿栈桥上岸 · Boardwalk | 推门进屋 · Cabin | 夜幕降临 · Nightfall |
| :---: | :---: | :---: |
| ![戴草帽的果冻团子走向沙滩](docs/walk.webp) | ![可以看海的卧室](docs/room.webp) | ![星空下亮起的灯塔](docs/night.webp) |

## 操作 · Controls

**手机**　横屏游玩。左手摇杆移动，右手滑动转视角。摇杆推满加速，继续向上滑再松手就能自动奔跑。

**Mobile**　Turn your phone sideways. Move with your left thumb and swipe with your right to look around. Push the joystick to the edge to sprint. Slide farther up and release to keep running.

| 键鼠 · Desktop | 动作 · Action |
| --- | --- |
| `1` / `2` | 沙盘 / 漫游 · Sandbox / Explore |
| `W A S D` + `Shift` | 移动，按住 Shift 加速 · Move, hold Shift to sprint |
| `Space` | 跳跃 · Jump |
| `E` | 互动 · Interact |
| `V` | 切换第一、第三人称 · Switch between first and third person |
| `H` | 查看帮助 · Show help |

<details>
<summary>本地运行 · Run locally</summary>

下载并解压仓库，在项目目录运行以下命令。  
Download and extract the repository, then run this command in the project folder.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

用支持 WebGL 的浏览器打开 [http://127.0.0.1:8000/](http://127.0.0.1:8000/)。  
Open the link above in a browser with WebGL support.

</details>

Built with Three.js r160 · [Three.js 许可 / License](THREE-LICENSE.txt)
