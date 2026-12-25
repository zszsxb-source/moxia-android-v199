# 墨匣 (Moxia) · 全能写作 · 导图 · 参考书架工作台 (Android v199)

## v199 补回误删辅助函数 & 彻底修复 Kotlin 编译版
1. **恢复 `MainActivity.kt` 中被误删的 `findComicPageFile` 与 `decodeHtmlEntities` 两个辅助函数**：经与 v193 逐函数全量比对，确认所有函数定义 0 缺失、大括号 100% 闭合，彻底消除 `Unresolved reference` 编译报错。
2. **完整保留 v184–v198 固定签名证书（免卸载覆盖安装）、AZW3/MOBI 真磁盘流式无乱码解析、TXT 边界编码修复与 120Hz 流畅度优化**。
