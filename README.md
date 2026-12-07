
# 游历（Youli）
各大主机平台游戏发售日历，Android 客户端

## 功能
- 统一时间线，聚合 Steam 等平台新游戏发售信息
- 游戏卡片、简介、实机截图、官方链接跳转
- 关注游戏、发售提醒
- 搜索游戏，快速筛选

## 下载
👉 [Release 下载页](https://github.com/你的用户名/youli-game-calendar/releases)

## 技术栈
- 前端：单页 Web 日历页面
- Android：WebView 壳 App
- 后端：腾讯云 SCF 云函数，对接 IGDB / Steam 接口，缓存数据
- 分发：GitHub Releases

## 说明
- 个人开发者项目，用于原型验证
- 图片、游戏信息来自公开 API，版权归原平台
- 非商用

## 构建
- 前端源码在 frontend
- Android 壳工程在 android-calendar
- 后端代码在 backend
