# 日志安全审计工具

![GitHub release](https://img.shields.io/badge/version-1.0-blue.svg)
![Platform](https://img.shields.io/badge/platform-windows-green.svg)

这是一个功能强大的Windows日志安全审计工具，以可执行文件形式提供，用于自动检测Web服务器日志中的各种安全威胁，支持生成详细的HTML和JSON格式报告，帮助安全人员快速识别潜在的安全风险。

## 🚀 功能特点

### 支持检测的威胁类型

- **SQL注入攻击**：检测常见的SQL注入尝试模式，包括联合查询、基于错误的注入等
- **跨站脚本(XSS)**：检测反射型、存储型XSS攻击特征和JavaScript执行尝试
- **目录遍历**：检测路径遍历攻击，如`../`和各种编码变体
- **文件读取**：检测敏感系统文件读取尝试，如`/etc/passwd`、`.htaccess`等
- **文件上传**：检测恶意文件上传尝试，特别是可执行脚本文件
- **文件下载**：检测可疑的文件下载请求，尤其是敏感配置文件
- **命令注入**：检测系统命令执行尝试，包括各种命令连接符和编码绕过
- **服务器端请求伪造(SSRF)**：检测内网访问和端口扫描尝试
- **跨站请求伪造(CSRF)**：检测缺乏Token保护的敏感操作请求

### 高级功能

- 自动生成美观详细的HTML格式审计报告，包含数据可视化
- 支持JSON格式报告输出，便于集成到其他安全系统
- 提供多级别威胁严重性评估和统计分析
- 支持按威胁类型精确过滤检测
- 详细的日志匹配信息和行号精确定位
- 高性能多线程处理，支持大型日志文件快速分析
- 内置示例日志文件生成功能，方便测试和演示
- 命令行参数灵活配置，满足不同场景需求

## 📋 使用方法

### 基本用法

```bash
# Windows命令行下直接运行
Log-auditing.exe -f 日志文件路径
```

### 完整参数

```bash
Log-auditing.exe -f 日志文件路径 [选项]
```

选项说明：

- `-f, --file`：要审计的日志文件路径（必需）
- `-o, --output`：输出结果文件路径
  - 支持HTML格式（使用.html扩展名或无扩展名时默认为HTML）
  - 支持JSON格式（使用.json扩展名）
  - 默认输出为当前目录下的audit_result.html
- `-v, --verbose`：显示详细信息，包括每个可疑日志的匹配详情
- `-t, --threat`：指定要检测的威胁类型，可选值包括：
  - `all`（默认，检测所有威胁）
  - `sql_injection`（SQL注入）
  - `xss`（跨站脚本）
  - `directory_traversal`（目录遍历）
  - `file_read`（文件读取）
  - `file_upload`（文件上传）
  - `file_download`（文件下载）
  - `command_injection`（命令注入）
  - `ssrf`（服务器端请求伪造）
  - `csrf`（跨站请求伪造）
- `--threads`：指定处理线程数，加速大型文件处理（默认自动）

### 实用示例

```bash
# 1. 使用默认设置审计日志文件，生成HTML报告
Log-auditing.exe -f access.log

# 2. 显示详细信息并将结果保存为指定的HTML文件
Log-auditing.exe -f access.log -v -o security_audit.html

# 3. 不带扩展名时自动生成HTML格式报告
Log-auditing.exe -f access.log -o 安全分析报告

# 4. 生成JSON格式报告
Log-auditing.exe -f access.log -o 分析结果.json

# 5. 只检测SQL注入和XSS攻击
Log-auditing.exe -f access.log -t sql_injection
Log-auditing.exe -f access.log -t xss

# 6. 高并发处理大型日志文件
Log-auditing.exe -f large_log.log --threads 8 -v

# 7. 生成并使用示例日志进行测试
Log-auditing.exe  # 生成示例日志
Log-auditing.exe -f sample_web_log.txt -v  # 使用生成的示例日志

# 8. 处理相对路径的日志文件
Log-auditing.exe -f logs\access.log -o results\audit.html

# 9. 处理绝对路径的日志文件
Log-auditing.exe -f "C:\logs\www_access.log" -o "D:\reports\安全报告.html"

# 10. 批量处理多个日志文件（使用批处理脚本）
# 创建一个批处理文件process_logs.bat，内容如下：
@echo off
for %%f in (logs\*.log) do (
    echo 处理 %%f...
    Log-auditing.exe -f "%%f" -o "reports\%%~nf.html"
)
echo 全部处理完成！
```

## 📊 报告格式

### HTML报告

HTML报告是工具的默认输出格式，包含以下特点：

- 美观直观的响应式设计，支持各种设备查看
- 详细的安全扫描摘要和统计信息
- 交互式威胁分布图表和时间序列分析
- 可排序的可疑日志条目表格
- 每个威胁的详细信息和修复建议
- 自动生成的风险评分和安全建议

### JSON报告

JSON报告提供结构化数据，适合进一步处理或集成：

```json
{
  "scan_summary": {
    "timestamp": "2023-01-01 12:34:56",
    "total_lines_scanned": 10000,
    "suspicious_lines_found": 42,
    "threat_breakdown": {
      "sql_injection": 15,
      "xss": 8,
      "directory_traversal": 5,
      ...
    }
  },
  "suspicious_entries": [
    {
      "line_number": 123,
      "threat_type": "sql_injection",
      "severity": "high",
      "matched_pattern": "' OR '1'='1",
      "log_content": "GET /login.php?username=' OR '1'='1 HTTP/1.1"
    },
    ...
  ],
  "severity_assessment": {
    "level": "high",
    "high_severity_count": 15,
    "medium_severity_count": 20,
    "low_severity_count": 7
  }
}
```

## 🔧 系统要求

- Windows 7/8/10/11 32位或64位系统
- 无需安装额外依赖，绿色便携版可直接运行
- 建议至少2GB内存以处理大型日志文件
- 支持Windows命令提示符(CMD)和PowerShell环境运行

## 💡 安全提示

1. **误报处理**：此工具使用正则表达式进行模式匹配，可能会产生误报，请结合上下文分析
2. **综合分析**：建议结合其他安全工具和人工分析来确认发现的威胁
3. **定期审计**：设置定期运行计划，建立安全基线，及时发现异常活动
4. **优先级处理**：对高严重性威胁应立即采取措施处理，中低优先级威胁可分批修复
5. **防御加固**：根据审计结果，加强相应的安全防护措施和监控规则

## 📦 部署与分发

- **绿色便携**：Log-auditing.exe是一个独立的可执行文件，无需安装即可使用
- **分发方式**：可直接复制到任意位置使用，也可添加到系统环境变量Path中以便全局调用
- **权限要求**：正常运行不需要管理员权限，但处理系统保护目录下的日志文件可能需要管理员权限

## 🔄 命令行参数说明（完整列表）

```bash
Log-auditing.exe -f <日志文件路径> [选项]
```

**必需参数**：

- `-f, --file`：要审计的日志文件路径（支持相对路径和绝对路径）

**可选参数**：

- `-o, --output`：输出结果文件路径（默认为当前目录下的audit_result.html）
- `-v, --verbose`：显示详细信息，包括每个可疑日志的匹配详情
- `-t, --threat`：指定要检测的威胁类型（默认all，检测所有威胁）
- `--threads`：指定处理线程数，默认为CPU核心数的一半

**威胁类型选项**：

- `all`：检测所有威胁类型
- `sql_injection`：SQL注入攻击
- `xss`：跨站脚本攻击
- `directory_traversal`：目录遍历攻击
- `file_read`：文件读取尝试
- `file_upload`：文件上传尝试
- `file_download`：可疑文件下载
- `command_injection`：命令注入攻击
- `ssrf`：服务器端请求伪造
- `csrf`：跨站请求伪造

## ⚠️ 注意事项

- 对于大型日志文件（>1GB），建议使用`--threads`参数加速处理
- 过于复杂的正则表达式可能会影响性能，建议保持规则简洁有效
- 此工具仅用于检测和分析，不会自动修复发现的安全问题
- 处理生产环境日志时，请确保遵循数据保护和隐私法规

## 📝 版本更新

### v1.0（当前版本）

- 支持HTML和JSON两种报告格式自动生成
- 无扩展名输出时默认生成HTML报告
- 优化报告内容和视觉呈现
- 修复报告生成相关的bug
- 改进命令行参数处理逻辑
- 提供Windows独立可执行文件，无需安装依赖

## 💾 批处理自动化示例

以下是一些批处理脚本示例，可用于自动化日志审计流程：

### 1. 每天自动审计最新日志

```batch
@echo off
set LOG_DIR=C:\logs\web
set REPORT_DIR=C:\reports\daily
set LOG_FILE=%LOG_DIR%\access_%date:~0,4%-%date:~5,2%-%date:~8,2%.log
set REPORT_FILE=%REPORT_DIR%\审计报告_%date:~0,4%-%date:~5,2%-%date:~8,2%.html

if not exist %LOG_FILE% (
    echo 今日日志文件不存在: %LOG_FILE%
    exit /b 1
)

mkdir %REPORT_DIR% 2>nul
Log-auditing.exe -f %LOG_FILE% -o %REPORT_FILE% -v

echo 审计完成，报告已保存至: %REPORT_FILE%
```

### 2. 监控多个网站日志

```batch
@echo off
set SITES=("site1" "site2" "site3")
set BASE_DIR=C:\www
set REPORT_DIR=C:\security_reports

mkdir %REPORT_DIR% 2>nul

for %%s in %SITES% do (
    echo 正在审计网站 %%s...
    set LOG_FILE=%BASE_DIR%\%%s\logs\access.log
    set REPORT_FILE=%REPORT_DIR%\%%s_audit.html
    Log-auditing.exe -f "%LOG_FILE%" -o "%REPORT_FILE%"
)

echo 所有网站日志审计完成！
```
