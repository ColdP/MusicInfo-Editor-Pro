# MusicInfo-Editor-Pro 项目

## 技术栈
- 前端：单页HTML应用，使用jsmediatags库读取音频元数据
- 桌面应用：Electron，主进程main.js，渲染进程Web/index.html
- 项目结构：Web/目录包含网页源码，Electron/目录包含Electron封装

## 主要功能
- LRC歌词编辑
- 音乐标签编辑（标题、艺术家、专辑、年份、流派、评论、封面）
- 音频播放和元数据读取

## 开发历史
- 2026-05-07：从LRC Editor Pro升级为MusicInfo Editor Pro，添加音乐标签编辑功能，并封装为Electron应用。