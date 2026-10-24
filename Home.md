# 자연어 명령과 비전 인식 기반 소형 로봇 매니퓰레이터 Pick & Place 시스템 개발

## Project Overview

본 프로젝트는 사용자의 자연어 명령을 해석하고, 비전 인식을 통해 물체의 위치를 파악한 뒤, 소형 로봇팔이 해당 물체를 집어 지정된 위치로 옮기는 Pick & Place 시스템을 개발하는 것을 목표로 한다.

LLM, 객체 인식 모델, 좌표 변환, 로봇 모션 플래닝을 연계하여 사용자가 직접 로봇의 좌표를 지정하지 않아도 자연어로 작업을 지시할 수 있는 시스템을 구현하고자 한다.

## Project Goals

- 자연어 명령을 구조화된 작업 명세로 변환
- 비전 기반 물체 인식 및 위치 추정
- 로봇 좌표계와 카메라 좌표계 간 변환
- 실행 전 작업 가능 여부 검증 및 실패 시 재시도
- ROS 2 기반의 모듈형 Pick & Place 시스템 구현

## Team Information

- 팀명: 일론머스크의 왼팔
- 분반 및 조: 3분반 2조
- 과제 연계 기관: KETI 지능로보틱스연구센터

## Wiki Navigation

- [[Proposal](app://-/Proposal)](Proposal): 과제 배경, 목표 및 차별성
- [[Team-Roles](app://-/Team-Roles)](Team-Roles): 팀원별 역할과 담당 업무
- [[Schedule-Progress](app://-/Schedule-Progress)](Schedule-Progress): 개발 일정 및 진행 상황
- [[System-Design](app://-/System-Design)](System-Design): 시스템 구조 및 핵심 기술
- [[Evaluation-Plan](app://-/Evaluation-Plan)](Evaluation-Plan): 정량적 목표와 평가 방법
- [[Meeting-Notes](app://-/Meeting-Notes)](Meeting-Notes): 회의록과 주요 결정 사항

## Development Status

현재 단계: 사전발표 및 개발 계획 수립

※ 진행 상황은 실제 개발 결과에 따라 업데이트한다.
