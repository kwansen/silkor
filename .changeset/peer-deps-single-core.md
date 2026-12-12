---
"@silkor/core": patch
"@silkor/plugin-clipboard": patch
"@silkor/plugin-command": patch
"@silkor/plugin-exporter": patch
"@silkor/plugin-history": patch
"@silkor/plugin-interaction": patch
"@silkor/plugin-selection": patch
"@silkor/plugin-text-editor": patch
"@silkor/plugin-viewport": patch
"@silkor/preset": patch
---

fix: 隐藏节点（visible=false）不再参与命中测试，与渲染可见性对齐——修复折叠后残留原位的隐藏节点截获点击、导致可见节点点击无激活样式的问题；同时将官方插件与 preset 对 @silkor/core（preset 亦含各插件包）的依赖改为 peerDependencies，保证消费方共享同一份包实例，消除双实例导致的类型/运行时冲突
