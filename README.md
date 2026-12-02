# 同窗带宽试用与原工装遥测保护

虚拟时隙含离散 budget。adopted 才切换，partial 仍占预算。raw 的 seq 与 modeEpoch 同时区分。

资料目录 inputs 包含 case.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。
