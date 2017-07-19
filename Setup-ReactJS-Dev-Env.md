暂时考虑用TypeScript
1. 安装Node.js (含npm) https://nodejs.org/en/ 
1. 安装TypeScript: npm install -g typescript
1. 安装Sublime
1. 安装TypeScript插件: Sublime > preference > Package Control ? 输入Install Package > 输入 TypeScript > 点击安装
1. 安装tsd:  npm install tsd -g
1. 命令行下载react的ts头文件： <br/>
`tsd install react-global --save`
1. 进入前端工程目录 cd ui
1. 创建了tsconfig.json配置文件  tsc --init
1. 打开tsconfig.json
增加"jsx": "react",  就是自动把tsx变成最终的js, 而不是jsx把"outDir": "built", 这行去掉,这样编译的文件就会在当前目录输出 "target": "es5", 这里es3改成es5, "watch": true  是否监听文件修改
1. bower install --save react
部分参考：https://www.zhihu.com/question/38838053

