# pocket-ledger
Personal finance tracker with automatic expense categorization

## 小账本 · Pocket Ledger

适合手机浏览器的个人收支工具。输入「午饭18，地铁4」，核对自动分类后保存。也支持数字键盘、分类记忆、月度预算和 CSV 导入。

## 运行
在项目根目录执行 `python -m http.server 8000`，访问 http://localhost:8000 。无需安装依赖。

## 数据迁移
在原设备原入口点「完整备份」，再在新网址点「恢复备份」选择 JSON 文件。恢复会覆盖目标账本，请先备份目标数据。CSV 导入只处理部分消费，同日同金额会去重，不适合完整迁移。

## 隐私
数据存在浏览器 localStorage 中，未加密，不跨设备或域名同步。不要提交账单和备份。GitHub Pages 同一域名下的其他应用可以访问同源存储，请确保同域应用可信。
