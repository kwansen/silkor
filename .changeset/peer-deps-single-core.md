---
"@silkor/core": patch
"@silkor/plugin-clipboard": major
"@silkor/plugin-command": major
"@silkor/plugin-exporter": major
"@silkor/plugin-history": major
"@silkor/plugin-interaction": major
"@silkor/plugin-selection": major
"@silkor/plugin-text-editor": major
"@silkor/plugin-viewport": major
"@silkor/preset": major
---

fix: 隐藏节点（visible=false）不再参与命中测试，与渲染可见性对齐——修复折叠后残留原位的隐藏节点截获点击、导致可见节点点击无激活样式的问题；同时将官方插件与 preset 对 @silkor/core（preset 亦含各插件包）的依赖改为 peerDependencies，保证消费方共享同一份包实例，消除双实例导致的类型/运行时冲突
