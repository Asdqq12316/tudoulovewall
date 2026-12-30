**简体中文** · [English](README.en.md)

# 一片土豆田

个人主页和一组自制 HTML 小页面的合集。全部是静态页面，没有构建步骤，也不依赖框架。

## 页面

| 路径 | 页面 | 说明 |
| --- | --- | --- |
| `index.html` | 一片土豆田 | 主页，各页面的入口 |
| `tudoumade/` | 土豆作品 | `index1.html` 作品列表；`fenshu.html` 答题卡；`v6` / `v7` / `v8` 等子目录 |
| `tudouziyuanku/` | 土豆资源分享 | 资源列表页面与 `shuju.txt` 数据 |
| `happybrithdayhyh/` | 生日页面 | 带背景音乐的 HTML 页面 |
| `photos/` | 图片 | 页面用到的照片 |
| `all-new_html.zip` | 早期页面打包 | 存档 |
| `app.py` | 本地服务器 | 带根路径跳转的静态服务器 |

## 本地预览

```bash
python app.py
# 浏览器打开 http://localhost:12345
```

也可以直接双击 `index.html` 打开。`app.py` 只使用 Python 标准库（Python 3）。

## 说明

- 这是个人项目，不是通用工具，没有安装包和版本发布。
- 页面中的照片、文字和音乐只用于个人展示，未附带开源许可，请不要直接搬运其中内容。

## 关键词

个人主页、静态网页、HTML 页面合集、Python 静态服务器

## 许可

未声明开源许可证；代码可供参考，页面内容请勿转载。
