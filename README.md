# shopify项目启动

参考链接：https://www.cnblogs.com/chenjiangyang/p/18615414

依赖库：https://shopify.dev/docs/api/shopify-cli

目前我的商店域名：https://5sygss-9a.myshopify.com/

使用shopfiy theme dev启动报错帖子:https://community.shopify.com/t/error-client-network-socket-disconnected-before-secure-tls-connection-was-established/282251?replies_to_post_number=21

## 环境准备

### 1. 安装依赖
```bash
# 全局安装Shopify CLI
yarn global add @shopify/cli@latest

# 或者使用npm
npm install -g @shopify/cli@latest
```

### 2. 检查安装状态
```bash
# 检查yarn全局安装的包
yarn global list

# 检查Node.js版本（建议使用LTS版本）
node --version
npm --version
```

## 项目启动流程

### 1. 登录Shopify账户
```bash
# 使用npx运行（推荐）
npx @shopify/cli@latest theme dev --store=5sygss-9a.myshopify.com

# 如果遇到权限问题，可以尝试
npx @shopify/cli@latest auth login
```

### 2. 启动开发环境
```bash
# 启动主题开发服务器
npx @shopify/cli@latest theme dev --store=5sygss-9a.myshopify.com
```

## 常见问题及解决方案

### 问题1：shopify命令无法识别
**错误信息：** `无法将"shopify"项识别为 cmdlet、函数、脚本文件或可运行程序的名称`

**解决方案：**
- 使用 `npx @shopify/cli@latest` 替代 `shopify`
- 重新安装依赖：`yarn global add @shopify/cli@latest`
- 重启终端

### 问题2：TLS连接失败
**错误信息：** `Client network socket disconnected before secure TLS connection was established`

**可能原因：**
- Node.js版本兼容性问题（当前使用v22.11.0）
- 网络环境限制（公司防火墙、代理等）
- 商店状态未完全激活

**解决方案：**
```bash
# 方案1：设置TLS环境变量（不推荐用于生产环境）
$env:NODE_TLS_REJECT_UNAUTHORIZED="0"; npx @shopify/cli@latest theme dev --store=5sygss-9a.myshopify.com

# 方案2：降级Node.js到LTS版本（推荐）
# 使用nvm安装Node.js v18.x或v20.x

# 方案3：检查网络环境
# 尝试切换网络（如手机热点）
# 检查防火墙和代理设置
```

### 问题3：商店连接失败
**错误信息：** `A store is required`

**解决方案：**
```bash
# 指定商店域名
npx @shopify/cli@latest theme dev --store=5sygss-9a.myshopify.com

# 或设置环境变量
$env:SHOPIFY_FLAG_STORE="5sygss-9a.myshopify.com"
```

## 其他有用命令

### 主题管理
```bash
# 列出商店中的主题
npx @shopify/cli@latest theme list --store=5sygss-9a.myshopify.com

# 验证主题文件
npx @shopify/cli@latest theme check

# 上传主题文件
npx @shopify/cli@latest theme push --store=5sygss-9a.myshopify.com

# 下载主题文件
npx @shopify/cli@latest theme pull --store=5sygss-9a.myshopify.com
```

### 获取帮助
```bash
# 查看所有可用命令
npx @shopify/cli@latest --help

# 查看主题相关命令
npx @shopify/cli@latest theme --help

# 查看认证相关命令
npx @shopify/cli@latest auth --help
```

## 注意事项

1. **Node.js版本兼容性**：建议使用Node.js LTS版本（v18.x或v20.x），避免使用过新的版本如v22.x
2. **网络环境**：确保网络环境允许访问Shopify API，避免在受限网络中使用
3. **商店状态**：确保Shopify商店已完全激活并有足够的API访问权限
4. **认证流程**：首次使用需要完成浏览器认证流程，按提示操作即可

## 开发流程

1. 启动开发环境：`npx @shopify/cli@latest theme dev --store=5sygss-9a.myshopify.com`
2. 在浏览器中完成认证
3. 编辑本地主题文件（templates/, sections/, snippets/, assets/等）
4. 更改会自动同步到开发主题
5. 测试完成后，可以发布主题或创建生产版本


## 项目引入

![y引入](./docs/QQ20250811-220606.png)



