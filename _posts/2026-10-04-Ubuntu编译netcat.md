---
layout: post
title: "Ubuntu编译netcat"
date: "2026-10-04"
categories: ["计算机语言", "c"]
math: true
---

```bash
apt source netcat
tar -xjf netcat_1.10.orig.tar.bz2
cd netcat-1.10.orig
xz -dc netcat_1.10-48.debian.tar.xz | patch -N -p1
vim netcat.c
echo 注释到// res_init();
make linux

```
