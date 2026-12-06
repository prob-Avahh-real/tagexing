# 踏歌行

踏歌行游戏化。Canvas 物理引擎 + 手绘赛道 + 节奏同步。

## 平台

| 平台 | 方式 |
|------|------|
| iOS / Android | Capacitor |
| 手表 | 窄屏 CSS |
| 智能戒指 | 倾斜切歌 / 大幅倾斜撤销 |
| 智能手杖 | 轻点播放暂停 / 摆动清空 |

## 技术

- Canvas 2D 绘制 + 物理碰撞
- Web Audio 节奏同步
- Capacitor 原生包装
- DeviceOrientation / DeviceMotion

## 构建

```bash
npm install
npm run build          # 同步 www/
npx cap sync
```
