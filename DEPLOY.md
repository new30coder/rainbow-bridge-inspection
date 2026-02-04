# Cloudflare Pages 快速部署指南

演示版已准备就绪！本版本包含完整界面和10张示例图片。

---

## 🚀 方式1: 直接拖拽上传（最快）

### 步骤：

1. **登录Cloudflare**
   - 访问：https://dash.cloudflare.com
   - 使用您的账号登录

2. **创建Pages项目**
   - 左侧菜单 → `Workers & Pages`
   - 点击 `Create application`
   - 选择 `Pages` 标签
   - 选择 `Upload assets`

3. **上传文件夹**
   - 将整个 `cloudflare-deploy` 文件夹拖拽到上传区域
   - 或点击 `Select from computer` 选择此文件夹
   - 项目名称：`rainbow-bridge-inspection`
   - 点击 `Deploy site`

4. **等待部署完成**
   - 部署时间：约30-60秒
   - 完成后获得默认URL：`rainbow-bridge-inspection.pages.dev`

5. **配置自定义域名**
   - 在项目页面 → `Custom domains`
   - 点击 `Set up a custom domain`
   - 输入：`rainbow.170210lqr.xyz`（或其他子域名）
   - Cloudflare会自动配置DNS
   - 等待5-10分钟生效

---

## 🎯 方式2: 通过Git仓库部署（专业）

### 步骤：

1. **初始化Git仓库**
   ```bash
   cd cloudflare-deploy
   git init
   git add .
   git commit -m "Initial: 彩虹大桥巡检系统演示版"
   git branch -M main
   ```

2. **推送到GitHub**
   ```bash
   # 先在GitHub创建新仓库: rainbow-bridge-inspection
   git remote add origin https://github.com/你的用户名/rainbow-bridge-inspection.git
   git push -u origin main
   ```

3. **连接到Cloudflare Pages**
   - Cloudflare Dashboard → Workers & Pages
   - Create application → Pages
   - Connect to Git
   - 授权并选择仓库 `rainbow-bridge-inspection`
   - 构建设置：
     ```
     构建命令: (留空)
     构建输出目录: /
     根目录: /
     ```
   - Save and Deploy

4. **配置自定义域名**
   - 同上述步骤5

---

## 📋 当前部署包含内容

✅ **已包含**
- ✅ index.html（完整功能界面）
- ✅ images-list.json（图片索引）
- ✅ README.md（说明文档）
- ✅ 10张示例巡检图片
- ✅ .gitignore（Git配置）

❌ **未包含（文件过大）**
- ❌ 完整358张巡检图片（~2.2GB）
- ❌ 3D点云模型（17.1MB）

---

## 🌐 推荐域名配置

您可以使用以下任一子域名：

| 子域名 | 完整URL | 推荐指数 |
|--------|---------|---------|
| rainbow | `https://rainbow.170210lqr.xyz` | ⭐⭐⭐⭐⭐ 简洁易记 |
| bridge | `https://bridge.170210lqr.xyz` | ⭐⭐⭐⭐⭐ 直观明了 |
| inspection | `https://inspection.170210lqr.xyz` | ⭐⭐⭐⭐ 专业规范 |
| monitor | `https://monitor.170210lqr.xyz` | ⭐⭐⭐⭐ 监测系统 |

---

## ✅ 部署后检查清单

部署完成后，请验证以下功能：

- [ ] 网站可以正常访问
- [ ] HTTPS已自动启用（绿色锁图标）
- [ ] 三个标签页可以切换（监测仪表板、3D模型、巡检图片）
- [ ] 仪表板数据正常显示
- [ ] 巡检图片可以查看（10张示例）
- [ ] 图片全屏查看功能正常
- [ ] 键盘导航正常（←/→/ESC）
- [ ] 移动端访问正常

---

## 🚨 注意事项

### 关于3D模型
- 演示版不包含3D模型文件
- 点击"3D桥梁模型"标签会显示加载失败提示
- 如需完整版，请参考 `Cloudflare部署指南.md` 配置R2存储

### 关于巡检图片
- 当前仅包含10张示例图片
- 图片筛选功能正常，但其他图片会显示"加载失败"
- 如需完整358张图片，请使用R2存储

---

## 💡 升级到完整版

如果您需要完整功能（所有图片和3D模型），请按以下步骤操作：

1. **安装Wrangler CLI**
   ```bash
   npm install -g wrangler
   ```

2. **创建R2存储桶**
   ```bash
   wrangler login
   wrangler r2 bucket create rainbow-bridge-assets
   ```

3. **上传完整资源**
   ```bash
   # 上传所有图片（需在原始目录执行）
   cd ../巡检图片
   for file in *.JPG; do
       wrangler r2 object put rainbow-bridge-assets/巡检图片/"$file" --file "$file"
   done

   # 上传3D模型
   cd ../桥梁模型
   wrangler r2 object put rainbow-bridge-assets/桥梁模型/Rainbow_bridge-Cloud.ply --file "Rainbow_bridge - Cloud.ply"
   ```

4. **配置R2公开访问**
   - Cloudflare Dashboard → R2 → rainbow-bridge-assets
   - Settings → Public access → Allow Access
   - 复制公开URL

5. **更新代码路径**
   - 编辑 `index.html`
   - 将图片和模型路径改为R2 URL
   - 重新部署

详细步骤请参考：`Cloudflare部署指南.md`

---

## 🎉 完成！

恭喜！您的演示版已准备就绪。

**下一步：**
1. 选择上述部署方式之一
2. 上传到Cloudflare Pages
3. 配置自定义域名
4. 分享您的网站链接

**预计上线时间：** 10-15分钟

**成本：** 完全免费 💰

---

需要帮助？请参考 `Cloudflare部署指南.md` 或查看Cloudflare文档。
