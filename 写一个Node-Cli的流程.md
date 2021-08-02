## 写一个Node Cli的流程
node command-cli package 其本质是**用node执行可执行的JS文件**。

***

首先，需要安装node。

其次，如何将一个JS文件变成可执行的JS文件呢？

- 在JS文件顶部添加：`#!/usr/bin/env node`

    > Similar as other shell script, we want to **make our JavaScript file executable by the locally installed node program**. We do that **adding a shebang character sequence** at the very top of our JavaScript file.

这个时候可以通过文件地址的形式执行：

```bash
./cli.js
./cli.js xxx
```

- 遇到 `bash: ./cli.js: Permission denied`  ⇒ 需要增加一下权限 `chmod +x cli.js`

***
每次都需要以文件地址的形式去执行，就会很麻烦。

npm 提供了 `package.json#bin` 的配置 以方便全局可用：

[package.json | npm Docs](https://docs.npmjs.com/cli/v7/configuring-npm/package-json#bin)

当设置了 `{'自定义命令名字':'执行文件地址'}` ，会建立Map Name和可执行文件的对应关系，当package被全局安装的时候，这些自定义命令名字会添加到 `{prefix}/bin/{name}` 

---

在开发过程想要测试cli怎么办？发布之后，修改再发布？不需要！

`npm link`

[npm-link | npm Docs](https://docs.npmjs.com/cli/v7/commands/npm-link)

> This is handy for installing your own stuff, so that you can work on it and test iteratively without having to continually rebuild.

```bash
cd ~/projects/node-redis    # go into the package directory
npm link                    # creates global link
cd ~/projects/node-bloggy   # go into some other package directory.
npm link redis              # link-install the package
```

在写cli的时候只需要跑一下 `npm link` ，类似于全局安装后使用。

cli会在对应node版本文件夹添加：

![node_npm_link](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4385a9d3-b5e0-468e-90a1-04b425077fe9/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210802%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210802T081319Z&X-Amz-Expires=86400&X-Amz-Signature=f8eb52df40d04bb37a9c0336f81911fa97842d55e6995948443970f6d65b1290&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

---

npm工具包：

- npm周下载量：chalk > commander > yargs > meow
- 包大小：yargs > commander > chalk > meow