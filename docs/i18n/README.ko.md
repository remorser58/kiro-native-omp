# Kiro Native for OMP — 한국어

[English](../../README.md) · [日本語](README.ja.md) · **한국어** · [简体中文](README.zh-CN.md)

Kiro Native for OMP는 Kiro의 스트리밍 API를 Oh My Pi에 연결하는 TypeScript 프로바이더 확장입니다. AWS Builder ID 기기 로그인과 모델 목록 조회를 지원합니다.

> 이 문서는 개요와 시작 안내이며 README 전체 번역은 아닙니다. 자세한 절차와 최신 제약은 원문을 확인하세요.

이 저장소는 [dbc-hbin/kiro-native-omp](https://github.com/dbc-hbin/kiro-native-omp) 의 포크입니다. 원작자·기여자·라이선스 표기는 원문을 따릅니다.

## 주요 기능

- index.ts가 OMP에 kiro-native 프로바이더를 등록합니다.
- AWS eventstream의 GenerateAssistantResponse를 이용해 응답을 스트리밍합니다.
- 내장 모델 목록과 로그인 후 조회·캐시하는 모델 목록을 사용합니다.

## 시작 방법

1. OMP를 사용할 수 있는 환경에서 저장소를 내려받고 [설치 안내](../../README.md#install)를 확인합니다.
2. README의 `bun install`과 확장 디렉터리 등록 절차를 따르거나 `omp -e "$PWD/index.ts"`로 확장을 지정합니다.
3. `omp login kiro-native`로 로그인한 뒤 `omp models refresh kiro-native`로 사용 가능한 모델 목록을 갱신합니다.

## 환경과 제약

독립적인 코딩 에이전트가 아니라 OMP의 확장 기능이 필요합니다. 인증과 모델 사용 범위는 Kiro 계정에 따라 달라집니다.

Kiro는 크레딧을 보고하지만 출력 토큰은 로컬에서 추정합니다. 입력·캐시 토큰은 0으로 남으므로 정확한 캐시 적중률 지표로 사용할 수 없습니다. 현재 스냅샷에는 LICENSE 파일이 없습니다.

## 자주 묻는 질문

### 다른 코어 저장소도 내려받아야 하나요?

README는 확장이 자체적으로 구성되어 있고 index.ts가 프로바이더를 등록한다고 설명합니다. 실행 호스트인 OMP는 필요합니다.

### 사용량의 토큰 수가 정확한 실측값인가요?

아니요. 출력 토큰은 OMP 토크나이저로 추정하며 입력·캐시 토큰은 보고하지 않습니다.

## 참고 자료

- [영문 설치·인증 안내](../../README.md)
- [프로바이더 등록 코드](../../index.ts)
- [개발 의존성](../../package.json)
