# @silkor/preset

## 1.0.0

### Major Changes

- [`e0fa133`](https://github.com/kwansen/silkor/commit/e0fa1337a00102340e7d06f83ccd06e1f1fde36c) Thanks [@NEXINEW](https://github.com/NEXINEW)! - fix: 隐藏节点（visible=false）不再参与命中测试，与渲染可见性对齐——修复折叠后残留原位的隐藏节点截获点击、导致可见节点点击无激活样式的问题；同时将官方插件与 preset 对 @silkor/core（preset 亦含各插件包）的依赖改为 peerDependencies，保证消费方共享同一份包实例，消除双实例导致的类型/运行时冲突

### Patch Changes

- Updated dependencies [[`e0fa133`](https://github.com/kwansen/silkor/commit/e0fa1337a00102340e7d06f83ccd06e1f1fde36c)]:
  - @silkor/core@1.0.0
  - @silkor/plugin-clipboard@1.0.0
  - @silkor/plugin-command@1.0.0
  - @silkor/plugin-exporter@1.0.0
  - @silkor/plugin-history@1.0.0
  - @silkor/plugin-interaction@1.0.0
  - @silkor/plugin-selection@1.0.0
  - @silkor/plugin-text-editor@1.0.0
  - @silkor/plugin-viewport@1.0.0

## 0.1.2

### Patch Changes

- Updated dependencies [[`fbe1525`](https://github.com/kwansen/silkor/commit/fbe15252244c8022e5d6c71a9f67501a587bdfd6)]:
  - @silkor/core@0.1.2
  - @silkor/plugin-clipboard@0.1.2
  - @silkor/plugin-command@0.1.2
  - @silkor/plugin-exporter@0.1.2
  - @silkor/plugin-history@0.1.2
  - @silkor/plugin-interaction@0.1.2
  - @silkor/plugin-selection@0.1.2
  - @silkor/plugin-text-editor@0.1.2
  - @silkor/plugin-viewport@0.1.2

## 0.1.1

### Patch Changes

- [`051ed7a`](https://github.com/kwansen/silkor/commit/051ed7ab6924e5db1ddd0aa39c131e57d40899fe) Thanks [@NEXINEW](https://github.com/NEXINEW)! - 改动了开源协议
- Updated dependencies [[`051ed7a`](https://github.com/kwansen/silkor/commit/051ed7ab6924e5db1ddd0aa39c131e57d40899fe)]:
  - @silkor/core@0.1.1
  - @silkor/plugin-clipboard@0.1.1
  - @silkor/plugin-command@0.1.1
  - @silkor/plugin-exporter@0.1.1
  - @silkor/plugin-history@0.1.1
  - @silkor/plugin-interaction@0.1.1
  - @silkor/plugin-selection@0.1.1
  - @silkor/plugin-text-editor@0.1.1
  - @silkor/plugin-viewport@0.1.1
