<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>System Design</span></h1><h2><span>1. System Overview</span></h2><p><span>본 시스템은 자연어 명령 해석, 비전 인식, 좌표 변환, 작업 검증, 로봇 모션 플래닝을 연결하는 ROS 2 기반 모듈형 시스템으로 설계한다.</span></p><h2><span>2. Processing Pipeline</span></h2><ol start="1"><li><p><span>사용자가 웹 UI에 자연어 명령을 입력한다.</span></p></li><li><p><span>LLM이 명령에서 대상 물체, 목적지 및 공간 관계를 추출한다.</span></p></li><li><p><span>로봇팔이 정해진 관측 자세로 이동해 카메라 영상을 획득한다.</span></p></li><li><p><span>YOLO 기반 모델로 물체를 탐지하고 색상·크기 등을 분석한다.</span></p></li><li><p><span>필요한 경우 미학습 물체 탐지 모델을 추가로 활용한다.</span></p></li><li><p><span>카메라 보정 정보와 물체 높이를 이용해 로봇 좌표를 추정한다.</span></p></li><li><p><span>대상 존재 여부, 작업 영역 및 도달 가능성을 검증한다.</span></p></li><li><p><span>검증을 통과하면 MoveIt 2를 통해 로봇 동작을 계획하고 실행한다.</span></p></li><li><p><span>실행 후 다시 관측해 작업 성공 여부를 확인하고, 실패 시 재시도를 수행한다.</span></p></li></ol><h2><span>3. Main Components</span></h2>
구성 요소 | 역할
-- | --
LLM Parser | 자연어 명령을 구조화된 작업 명세로 변환
Vision Module | 물체 탐지 및 필요한 속성 분석
Coordinate Transform | 카메라 좌표와 로봇 좌표 간 변환
Task Manager | 명령과 인식 결과 확인, 실행 전 검증
Motion Planning | 로봇의 이동 경로 및 동작 계획
Web UI | 명령 입력 및 사용자 확인 요청
Monitoring | 실행 결과 확인 및 재시도 처리

<h2><span>4. Development Environment</span></h2><ul><li><p><span>Robot: ROBOTIS OMX-AI</span></p></li><li><p><span>Middleware: ROS 2 Jazzy</span></p></li><li><p><span>Motion Planning: MoveIt 2</span></p></li><li><p><span>Vision: YOLO 계열 모델 및 OpenCV</span></p></li><li><p><span>Additional Models: Grounding DINO 또는 OWLv2, SAM 2 활용 검토</span></p></li><li><p><span>Version Control: Git 및 GitHub</span></p></li></ul><p><span>※ 실제 개발 환경에서 설치 가능 여부와 하드웨어 호환성을 확인한 뒤 최종 기술 구성을 확정한다.</span></p><h2><span>5. Main Technical Risks</span></h2><ul><li><p><span>RGB 카메라 기반 위치 추정의 오차</span></p></li><li><p><span>물체 높이 및 기준점 정보의 불확실성</span></p></li><li><p><span>로봇의 작업 영역과 가반하중 제한</span></p></li><li><p><span>미학습 물체 인식의 정확도</span></p></li><li><p><span>모듈 통합 과정에서 발생할 수 있는 인터페이스 오류</span></p></li></ul><h2><span>6. Risk Mitigation</span></h2><p><span>핵심 기능부터 단계적으로 구현하고, 좌표 변환 오차와 로봇 작업 범위를 먼저 측정한다. 미학습 물체 인식 등 추가 기능은 기본 Pick &amp; Place가 안정적으로 동작한 이후 확장한다.</span></p></body></html><!--EndFragment-->
</body>
</html>