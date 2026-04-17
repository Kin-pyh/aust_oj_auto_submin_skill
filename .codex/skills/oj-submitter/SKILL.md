---
name: "oj-submitter"
description: "Automatically submits code to HUSTOJ-based online judges. Invoke when users need to submit code to OJ systems, especially for contests or programming assignments."
---

# Online Judge 自动提交助手

当需要自动提交代码到 HUSTOJ 类在线评测系统时使用此流程。

## 推荐工具

**优先使用 curl**，Python requests 库在某些 OJ 上提交会返回 200 但实际未成功。curl 能直接看到完整的 HTTP 响应，便于调试。

## 完整提交流程

### 1. 登录并获取 Session

```bash
# 创建新 session 并获取 CSRF token
curl -s -c /tmp/oj_cookies.txt --connect-timeout 10 "http://TARGET_URL/loginpage.php" > /dev/null
CSRF=$(curl -s -b /tmp/oj_cookies.txt --connect-timeout 10 "http://TARGET_URL/csrf.php" | grep -o 'value="[^"]*"' | cut -d'"' -f2)

# 登录（密码需要 MD5 加密，123456 的 MD5 是 e10adc3949ba59abbe56e057f20f883e）
curl -s -b /tmp/oj_cookies.txt -c /tmp/oj_cookies.txt --connect-timeout 10 \
  "http://TARGET_URL/login.php" \
  -d "user_id=USERNAME&password=PASSWORD_MD5&submit=Login&csrf=$CSRF" > /dev/null

# 验证登录
curl -s -b /tmp/oj_cookies.txt --connect-timeout 10 "http://TARGET_URL/template/bs3/profile.php?123" | grep -o 'innerHTML="[^"]*"'
# 输出包含 "USERNAME" 说明登录成功
```

### 2. 下载并识别验证码

```bash
# 下载验证码图片（先获取csrf保持session）
curl -s -b /tmp/oj_cookies.txt --connect-timeout 10 "http://TARGET_URL/csrf.php" > /dev/null
curl -s -b /tmp/oj_cookies.txt --connect-timeout 10 "http://TARGET_URL/vcode.php" -o /tmp/vcode.png
```

使用 `mcp__MiniMax__understand_image` 工具识别验证码：
或者调用其它图片识别MCP工具，也可使用python OCR解析
- prompt: `请读取这张验证码图片中的4位数字或字母，只输出验证码内容。`
- image_source: `/tmp/vcode.png`

### 3. 提交代码（关键步骤）

**⚠️ CSRF 和验证码必须快速连续获取和使用，中间不要有延迟！**

```bash
# 先获取新的 CSRF
CSRF=$(curl -s -b /tmp/oj_cookies.txt --connect-timeout 10 "http://TARGET_URL/csrf.php" | grep -o 'value="[^"]*"' | cut -d'"' -f2)

# 立即提交（使用 --data 格式，添加 Referer header）
curl -v -b /tmp/oj_cookies.txt --connect-timeout 30 \
  -H "Referer: http://TARGET_URL/submitpage.php?cid=CONTEST_ID&pid=PROBLEM_ID" \
  "http://TARGET_URL/submit.php" \
  --data "cid=CONTEST_ID&pid=PROBLEM_ID&language=语言ID&vcode=验证码" \
  --data-urlencode "source=$(cat CODE_FILE.cpp)" 2>&1 | grep -E "HTTP|Location"
```

**成功判断标准：返回 `302 Found` 且包含 `Location: status.php`**

- language ID: C=0, C++=1, Python=6（需确认具体 OJ 的映射）
- 返回 `500 Internal Server Error` 或 `200` 但无 Location：检查csrf和验证码是否正确

## 本 OJ 配置

- URL: `http://114.55.147.180`
- Contest ID: 1739（实验5）、1740（实验6）
- Problem A pid: 0
- Problem B pid: 1
- Problem C pid: 2
- 语言: C=0, C++=1, Python=6

## 注意事项

1. **语言选择错误是常见失败原因**：C 代码用 C++ 编译器会 CE，反之亦然
2. **验证码是一次性的**：每次提交都要重新获取验证码
3. **CSRF 时效性**：CSRF token 有效期较短，操作间隙太长需要重新获取
4. **Session 会过期**：长时间操作后需要重新登录
5. **使用 --data 而不是 -F**：部分 OJ 对 -F 格式支持有问题
6. **添加 Referer header**：必须添加，否则提交可能被拦截
7. **curl 比 Python requests 更可靠**：某些 OJ 对 Python 库支持不完善

## 验证登录状态

```bash
curl -s -b /tmp/oj_cookies.txt --connect-timeout 10 "http://TARGET_URL/template/bs3/profile.php?123"
# 输出包含 "USERNAME" 说明已登录
```

## 检查提交结果

```bash
# 查看用户的提交记录
curl -s -b /tmp/oj_cookies.txt "http://TARGET_URL/status.php?cid=CONTEST_ID&user_id=USERNAME"

# 解析结果（grep Accepted/Wrong Answer 等关键词）
curl -s -b /tmp/oj_cookies.txt "http://TARGET_URL/status.php?cid=CONTEST_ID&user_id=USERNAME" | grep -oP '<td[^>]*>.*?</td>' | head -40
```

## 常见问题排查

| 现象 | 可能原因 | 解决方案 |
|------|----------|----------|
| 返回 500 | CSRF 或验证码错误/过期 | 重新获取 CSRF 和验证码 |
| 返回 200 无 redirect | 提交参数有问题 | 检查 --data 参数是否正确 |
| 一直 WA | 输出格式不符 | 检查题目要求（长度+字符串 vs 仅字符串） |
| Python requests 失败 | OJ 对库支持不好 | 切换到 curl |
