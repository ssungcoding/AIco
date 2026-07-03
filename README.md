# 2025-aico

## 프로젝트 개요

면접 연습과 분석을 위한 웹/에이전트 결합 프로젝트다. 현재 저장소는 React 프론트엔드, Express 백엔드, PDF 분석, 질문 생성, 얼굴 분석, 음성 분석을 담당하는 Python 에이전트 묶음으로 구성되어 있다.

## 현재 구조

- `front/`: React 기반 사용자 화면
- `back/`: Express + MySQL + 업로드/미디어 처리 서버
- `ai/`: LangGraph/OpenAI 기반 분석 파이프라인과 보조 모듈

프론트엔드 라우트 기준으로 메인, 로그인/회원가입, 홈, 면접 녹화, 질문 상세, 요약 화면이 존재한다.

## 실행 방법

웹 애플리케이션:

1. `cd back && npm install && npm start`
2. `cd front && npm install && npm start`

에이전트 계층:

- `ai/requirements.txt`와 각 하위 모듈의 `requirements.txt`를 기준으로 별도 Python 환경을 구성해야 한다.

## 비고

프로젝트 관리 문서는 이 루트 `README.md`만 유지한다.
