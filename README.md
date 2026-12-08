# 学术会议网站模板（Jekyll + GitHub Pages）

这是一个可直接部署的学术会议网站模板。整体采用简洁、典雅的学术会议风格，包含首页、报告人、日程、摘要、参会者、组织委员会和会场信息页面。网站为静态站点，不需要购买服务器或维护数据库。

## 1. 先修改会议基本信息

主要修改 `_data/site.yml`：

```yaml
name: "International Conference on Geometry and Topology"
short_name: "ICGT 2027"
subtitle: "New perspectives in geometry, topology and their interactions"
dates: "July 10–12, 2027"
venue: "Department of Mathematics, Example University"
city: "Example City, Country"
email: "conference@example.edu"
registration_url: "https://example.com/registration"
abstract_deadline: "May 15, 2027"
registration_deadline: "June 15, 2027"
```

请将示例文字、日期、邮箱和网址替换成真实信息。

## 2. 修改报告人、日程和组织者

这些文件都是普通 YAML 文本文件，不需要编程：

- `_data/speakers.yml`：报告人姓名、单位、报告题目、个人主页、照片。
- `_data/schedule.yml`：按日期维护会议日程。
- `_data/organizers.yml`：学术委员会和组织委员会。
- `_data/participants.yml`：参会人员名单。
- `_data/navigation.yml`：顶部导航栏名称和链接。

照片建议放入 `assets/images/`，然后在 `speakers.yml` 中填写相对网站根目录的路径，例如 `/assets/images/speaker-a.jpg`。若使用 GitHub Pages 项目站点，页面中的图片路径应按项目路径调整；也可以把照片放到外部可公开访问的图片地址。

## 3. 在 GitHub 上发布

### 推荐：GitHub Pages

1. 登录 https://github.com/ ，新建一个公开仓库，例如 `icgt-2027`。
2. 将本压缩包解压，把其中所有文件和文件夹上传到仓库根目录（不要把最外层 `academic-conference-site` 文件夹再套一层）。
3. 打开仓库 **Settings → Pages**。
4. 在 Build and deployment 中选择 **Deploy from a branch**，Branch 选择 `main`，目录选择 `/ (root)`，保存。
5. 等待构建完成。网站地址通常是 `https://你的用户名.github.io/icgt-2027/`。

如果仓库名是 `你的用户名.github.io`，网站地址通常是 `https://你的用户名.github.io/`。

### 项目站点的 baseurl 设置

若使用 `https://用户名.github.io/icgt-2027/` 这种项目站点，请在 `_config.yml` 中设置：

```yaml
url: "https://用户名.github.io"
baseurl: "/icgt-2027"
```

若使用用户/组织站点 `https://用户名.github.io/`，则设置：

```yaml
url: "https://用户名.github.io"
baseurl: ""
```

本模板页面内的导航和 CSS 已使用 Jekyll 的 `relative_url`，可兼容上述两种部署方式。

## 4. 以后如何更新

最简单的办法：

1. 打开 GitHub 仓库。
2. 找到需要修改的文件，例如 `_data/speakers.yml`。
3. 点击铅笔图标（Edit this file）。
4. 修改文字，点击 **Commit changes**。
5. GitHub Pages 会自动重新发布，通常等待一两分钟即可看到更新。

不建议直接修改 `_layouts/default.html` 或 `assets/css/style.css`，除非你想调整整体布局或颜色。

## 5. 本地预览（可选）

如果希望在电脑上发布前预览，需要安装 Ruby 和 Bundler，然后在网站目录运行：

```bash
gem install bundler jekyll
jekyll serve
```

浏览器访问 `http://127.0.0.1:4000`。

## 6. 正式上线前检查

- 替换所有 Example / Sample / Demo 示例内容。
- 核对日期、时区、地点、邮箱及报名链接。
- 确认报告人照片和个人信息已获允许公开。
- 参会者名单应在取得本人同意后发布。
- 填入准确的交通、住宿和地图链接。
- 在手机和电脑上分别检查页面。
- 如需中文页面，可复制页面并建立 `/zh/` 路径，再增加语言切换导航。

## 文件结构

```text
academic-conference-site/
├── _config.yml
├── _data/
│   ├── site.yml
│   ├── navigation.yml
│   ├── speakers.yml
│   ├── schedule.yml
│   ├── organizers.yml
│   └── participants.yml
├── _layouts/default.html
├── assets/
│   ├── css/style.css
│   └── images/
├── index.md
├── speakers.md
├── schedule.md
├── abstracts.md
├── participants.md
├── organizers.md
└── venue.md
```
