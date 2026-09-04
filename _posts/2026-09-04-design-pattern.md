---
title: FString
description: FString 클래스
author: libra
date: 2026-09-04 14:00:00 +09:00
categories: [Unreal, part1]
tags: [FString]
math: true
mermaid: true
---

**FString의 구조와 활용**
- 다른 타입에서 FString으로의 변환
	- FString::Printf
	- FString::SanitizeFloat
	- FString::FromInt
- C런타임 수전에서 문자열을 처리하는 클래스 FCString
	- 예) 문자열을 찾는 strstr을 사용
- FString에서 다른 타입으로의 변환(안전하진 않음)
	- FCString::Atoi
	- FCString::Atof