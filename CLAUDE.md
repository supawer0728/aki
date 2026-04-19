# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

반려묘 아키(Aki)에 관한 정보를 기록·관리하는 문서 저장소다.
- 입양일: 2025-10-20
- 나이: 3세 추정
- 주요 이력: 허피스

## 언어

Claude Code와의 모든 소통은 **한국어**로 한다.

## 디렉토리 구조

```
diary/          일상 일지 — 연도별 파일 (2025.md, 2026.md)
health/         건강 기록 — 연도별 파일 (2025.md, 2026.md)
food/
  plan/         식이 계획 — 날짜별 파일 (diet-YYYY-MM-DD.md)
  product/      제품 정보 — {브랜드}/{형태}/{제품명}.md
```

## 파일별 작성 규칙

### diary/, health/ (연도별 기록)

- 항목은 **최신 날짜가 위**에 오도록 역순 정렬한다.
- 날짜 헤더 형식: `## YYYY-MM-DD (요일)`
- health는 진료 주제를 헤더에 포함한다: `## YYYY-MM-DD (요일) — 주제`
- 항목 구분은 `---`로 한다.

### food/plan/ (식이 계획)

- 파일명 형식: `diet-YYYY-MM-DD.md`
- 포함 항목: 아키 현재 상태, 급여 스케쥴, 건식/습식 제품 정보, 칼로리 요약, 평가
- 칼로리 계산 시 RER(= 70 × 체중^0.75) 및 활동계수를 명시한다.
- 제품은 `food/product/` 하위 파일에 대한 상대 경로 링크로 참조한다.

### food/product/ (제품 정보)

- 경로 구조: `{브랜드}/{형태(dry|wet|snack)}/{제품명}.md`
- 포함 항목: 제품명(영문), 제조사, 형태, 대상, 용량, 주요 특징, 주요 성분, 영양 성분(건물중 기준), 급여량

## 주요 파일

- `DICTIONARY.md` — 용어 정의 관리
