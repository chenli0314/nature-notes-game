# 🌿 自然笔记学习游戏 - GitHub Pages 部署指南

## 🚀 快速部署（5分钟完成）

### 第一步：创建 GitHub 仓库

1. 登录 GitHub，点击右上角 **+** → **New repository**

2. 填写仓库信息：
   - **Repository name**: `nature-notes-game`（或其他你喜欢的名字）
   - **Description**: `帮助学习自然笔记的网页游戏`
   - **Public**（必须选公开，私有仓库的 Pages 需要付费）
   - ✅ **Add a README file**（添加README）

3. 点击 **Create repository**

---

### 第二步：上传文件

#### 方法 A：网页上传（推荐新手）

1. 进入你刚创建的仓库

2. 点击 **Add file** → **Upload files**

3. 把文件夹 `自然笔记学习游戏` 里的文件拖进去：
   - `index.html`
   - `README.md`
   - `.gitignore`

4. 滑到页面底部，点击 **Commit changes**

#### 方法 B：Git 命令行

```bash
# 1. 克隆仓库到本地
git clone https://github.com/你的用户名/仓库名.git

# 2. 进入仓库文件夹
cd 仓库名

# 3. 把 index.html、README.md、.gitignore 复制进来
# （在文件管理器中复制粘贴即可）

# 4. 提交并推送
git add .
git commit -m "Add nature notes learning game"
git push origin main
```

---

### 第三步：启用 GitHub Pages

1. 进入仓库 → 点击 **Settings**（设置）

2. 左侧菜单找到 **Pages**

3. 配置 Source：
   - **Source**: 选择 **Deploy from a branch**
   - **Branch**: 选择 **main**，文件夹选 **/ (root)**
   - 点击 **Save**

4. 等待 1-2 分钟部署完成

---

### 第四步：访问你的网站

部署完成后，访问：
```
https://你的用户名.github.io/仓库名/
```

例如：`https://xiaobai.github.io/nature-notes-game/`

---

## 📱 访问设备

- ✅ 电脑浏览器
- ✅ 手机浏览器
- ✅ 平板浏览器

---

## 🔧 自定义域名（可选）

如果你有自己的域名：

1. 在 **Settings → Pages** 中添加自定义域名
2. 配置 DNS 记录指向 GitHub
3. 等待 SSL 证书自动配置

---

## ❓ 常见问题

### Q: 页面显示 404？
- 确认 index.html 在仓库根目录
- 确认 GitHub Pages 已启用
- 等待 2-5 分钟后再试

### Q: 样式/图片不显示？
- 检查文件是否都上传成功
- 清除浏览器缓存（Ctrl+Shift+R）

### Q: 数据不保存？
- GitHub Pages 是静态托管，localStorage 数据保存在用户本地
- 不同设备数据不互通（如需同步需要后端）

---

## 🎮 功能预览

部署成功后，你可以体验：

| 功能 | 说明 |
|------|------|
| 🌸 植物图鉴 | 14种植物，查看生长周期和养护知识 |
| 📝 自然笔记 | 记录观察、天气、植物状态 |
| ⚖️ 植物对比 | 多维度对比2-3种植物 |
| 🏆 成就系统 | 完成挑战解锁徽章 |
| 📊 进度追踪 | 查看学习进度 |

---

## 📝 后续更新

如果需要更新内容：

1. 修改本地文件
2. 重新上传覆盖
3. GitHub Pages 会自动更新

---

**祝你部署成功！🌱**
