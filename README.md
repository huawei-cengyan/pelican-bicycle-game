# 鹈鹕骑单车 Pelican Bicycle Game

> A small browser game built with AI assistance: a pelican rides a bicycle along the coast, dodging obstacles and collecting fish. Single-file HTML5 Canvas game — just open `index.html` to play.

一款用 AI 协作开发的浏览器小游戏：鹈鹕骑着自行车沿海岸前进，躲避障碍、收集小鱼。纯前端单文件实现（HTML5 Canvas + JavaScript），无需构建，浏览器打开 `index.html` 即可游玩。

## 玩法

- 鹈鹕自动前进，玩家控制跳跃/移动躲避障碍
- 障碍物：螃蟹、路障锥、石头、水坑——撞到会掉羽毛并短暂无敌
- 收集小鱼加分：银鱼 +10，金鱼 +30
- 吃到鱼时在鱼的位置播放像素爆闪特效

## 技术点

- Canvas 2D 渲染，游戏世界随速度滚动
- 碰撞检测与受击反馈（羽毛飞散 + 特效）
- 精灵图帧动画：拾取特效来自开源像素特效库 [pixelfx](https://github.com/patch-gg/pixelfx)（MIT）的 `pickups/collect-burst`（42 帧），用其自带工具导出精灵图后嵌入

## 运行

本仓库的 `index.html` 已把精灵图以 data URI 内嵌，是完全自包含的单文件版本。直接用浏览器打开 `index.html`，或用任意静态服务器：

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000
```

## 说明

本项目是个人学习作品，由作者与 AI 结对完成：需求、调试与验收由作者负责，代码迭代由 AI 协助。特效素材版权归 pixelfx 项目所有（MIT License）。
