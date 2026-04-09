# Awesome CTF Challenges

[中文](#中文) | [English](#english)

---

<a name="中文"></a>

## 中文

本仓库是我在 B 站频道 [小G趣编程](https://space.bilibili.com/3632315074873635) 讲解 CTF 题目时的配套资源，包含题目环境搭建文件和解题脚本。

每个挑战目录下都有完整的 Docker 环境和分步骤的解题演示脚本，方便你边看视频边动手实践。

### 题目列表

| 题目 | 来源 | 考察方向 | 视频链接 |
|------|------|----------|----------|
| [HITCON CTF 2018 - One Line PHP Challenge](hitcon-ctf-2018-one-line-php-challenge/) | [HITCON CTF 2018](https://github.com/orangetw/My-CTF-Web-Challenges/tree/master/hitcon-ctf-2018/one-line-php-challenge) | LFI、PHP Session Upload Progress、PHP Filter Chain | [B站](https://space.bilibili.com/3632315074873635) |

### 快速开始

以 HITCON One Line PHP 为例：

```bash
# 1. 构建镜像
cd hitcon-ctf-2018-one-line-php-challenge/题目环境
docker build -t onelinephp .

# 2. 启动容器
docker run --rm -it -p 4000:80 onelinephp

# 3. 访问题目
# http://localhost:4000
```

### 仓库结构

```
hitcon-ctf-2018-one-line-php-challenge/
├── 题目环境/                          # Dockerfile + 题目源码
│   ├── Dockerfile
│   └── index.php
├── 临时文件上传LFI验证/                # 临时文件上传 LFI 攻击验证
│   ├── upload.php
│   └── upload_test.py
├── 正常的session机制测试脚本/           # PHP Session 机制演示
│   └── session_test.php
├── session.upload_progress测试/        # Session Upload Progress 利用脚本
│   └── session_upload.py
├── filter演示示例/                     # PHP Filter/Wrapper 演示
│   └── show.php
└── 启动命令.md                         # Docker 启动命令
```

### 免责声明

本仓库仅供安全学习和 CTF 竞赛练习使用，请勿将相关技术用于未授权的渗透测试。

---

<a name="english"></a>

## English

This repository contains challenge environments and solve scripts that accompany my CTF walkthrough videos on Bilibili: [小G趣编程](https://space.bilibili.com/3632315074873635).

Each challenge directory includes a ready-to-run Docker environment and step-by-step exploit scripts so you can follow along with the videos.

### Challenge List

| Challenge | Source | Topics | Video |
|-----------|--------|--------|-------|
| [HITCON CTF 2018 - One Line PHP Challenge](hitcon-ctf-2018-one-line-php-challenge/) | [HITCON CTF 2018](https://github.com/orangetw/My-CTF-Web-Challenges/tree/master/hitcon-ctf-2018/one-line-php-challenge) | LFI, PHP Session Upload Progress, PHP Filter Chain | [Bilibili](https://space.bilibili.com/3632315074873635) |

### Quick Start

Using HITCON One Line PHP as an example:

```bash
# 1. Build the image
cd hitcon-ctf-2018-one-line-php-challenge/题目环境
docker build -t onelinephp .

# 2. Start the container
docker run --rm -it -p 4000:80 onelinephp

# 3. Visit the challenge
# http://localhost:4000
```

### Repository Structure

```
hitcon-ctf-2018-one-line-php-challenge/
├── 题目环境/                          # Dockerfile + challenge source
│   ├── Dockerfile
│   └── index.php
├── 临时文件上传LFI验证/                # Temp file upload LFI verification
│   ├── upload.php
│   └── upload_test.py
├── 正常的session机制测试脚本/           # PHP session mechanism demo
│   └── session_test.php
├── session.upload_progress测试/        # Session Upload Progress exploit script
│   └── session_upload.py
├── filter演示示例/                     # PHP filter/wrapper demo
│   └── show.php
└── 启动命令.md                         # Docker startup commands
```

### Disclaimer

This repository is intended for security learning and CTF practice only. Do not use the techniques demonstrated here for unauthorized penetration testing.
