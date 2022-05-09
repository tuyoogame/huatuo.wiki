# huatuo

参考资料

- [huatuo_trial 示例项目](https://github.com/focus-creative-games/huatuo_trial)
- 感谢 **[抓狂的喜羊羊](https://space.bilibili.com/338716556)** 制作的 [huatuo尝鲜视频教程](https://www.bilibili.com/video/BV13a411a7SQ)
- 感谢 **[海浪](https://www.zhihu.com/people/li-dong-ri)** 制作的 [Huatuo热更框架之手把手部署](https://zhuanlan.zhihu.com/p/507361015)

## 注意事项

- 热更新dll不能直接从 Library/ScriptAssemblies 复制，因为它没有正确使用相应平台的编译开关。正确的实现请参考 huatuo_trail 项目的 [HuatuoEditorHelper](https://github.com/focus-creative-games/huatuo_trial/blob/main/Assets/Editor/HuaTuo/HuaTuoEditorHelper.cs)中的CompileDll函数
