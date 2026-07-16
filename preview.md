# Software Development Life Cycle (SDLC, 소프트웨어 개발 생명주기)

약어는 모두 풀네임으로 표기했습니다.

## 단계별 프로세스

| 단계 | 목적 | 주요 업무 | 대표 산출물 |
|------|------|----------|-----------|
| Project Initiation (프로젝트 착수) | 프로젝트 시작 및 범위 정의 | 목표, 이해관계자, 일정, 예산, Work Breakdown Structure(WBS) 수립 | 프로젝트 계획서 |
| Current State Analysis (AS-IS Analysis, 현행 시스템 분석) | 기존 시스템 이해 | 업무, Database(DB), Application Programming Interface(API) 분석 | 현행 시스템 분석서 |
| Requirement Elicitation (요구사항 수집) | 요구 파악 | 인터뷰, 회의, 질의응답 | 요구사항 목록 |
| Requirement Analysis (요구사항 분석) | 요구사항 정제 | 기능/비기능 분류, 우선순위, 범위 조정 | 요구사항 분석서 |
| Software Requirements Specification (SRS, 요구사항 명세) | 명세화 | 상세 요구사항 작성, 예외 정의 | SRS 문서 |
| Business Process Model and Notation (BPMN) / Future State Design (TO-BE) | 업무 흐름 설계 | 업무 프로세스 및 시나리오 정의 | 업무 흐름도 |
| Wireframe / User Interface (UI) 설계 | 화면 구조 설계 | 메뉴, 화면 흐름 | 와이어프레임 |
| Mockup & Prototype | 디자인 및 기능 검증 | 목업, 프로토타입 제작 | 프로토타입 |
| User Interface(UI) / User Experience(UX) Design | 최종 디자인 | 디자인 시스템, 반응형 | 디자인 시안 |
| Technical Architecture Design | 시스템 구조 설계 | Architecture, Security, Cache, Message Queue | 아키텍처 설계서 |
| Technical Design | 상세 설계 | Entity Relationship Diagram(ERD), API, Database(DB), 권한, 연계 | ERD, API 명세서 |
| Development Environment Setup | 개발 준비 | Git, Continuous Integration(CI), Continuous Deployment(CD), Docker | 환경 구축 문서 |
| Implementation (개발) | 기능 구현 | Front-end, Back-end, Database, API 구현 | 소스코드 |
| Unit Test | 단위 검증 | 테스트 코드 작성 및 실행 | 단위 테스트 결과 |
| Static Code Analysis | 품질 확보 | Lint, SonarQube 등 | 품질 보고서 |
| Code Review | 교차 검증 | 설계/요구사항 준수 여부 확인 | 리뷰 결과 |
| Integration Test | 연계 검증 | 시스템 간 연동 테스트 | 통합 테스트 결과 |
| Performance Test | 성능 검증 | Transactions Per Second(TPS), 응답속도 | 성능 보고서 |
| Security Assessment | 보안 검증 | 취약점 진단 | 보안 점검 결과 |
| Quality Assurance (QA) | 품질 보증 | 시스템 테스트, 회귀 테스트 | QA 결과서 |
| User Acceptance Test (UAT) | 사용자 승인 | 실사용자 검증 | UAT 승인서 |
| Release Preparation & Deployment | 운영 반영 | 배포, Rollback 계획 | 릴리즈 노트 |
| Operation & Maintenance | 운영 및 유지보수 | 모니터링, 장애 대응, 변경관리 | 운영 매뉴얼 |

## Glossary

- SDLC - Software Development Life Cycle
- SRS - Software Requirements Specification
- API - Application Programming Interface
- DB - Database
- ERD - Entity Relationship Diagram
- UI - User Interface
- UX - User Experience
- QA - Quality Assurance
- UAT - User Acceptance Test
- CI - Continuous Integration
- CD - Continuous Deployment / Continuous Delivery
- WBS - Work Breakdown Structure
- BPMN - Business Process Model and Notation
- MVP - Minimum Viable Product
- ADR - Architecture Decision Record
- TPS - Transactions Per Second
