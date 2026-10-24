<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Evaluation Plan</span></h1><h2><span>1. Quantitative Goals</span></h2>
평가 항목 | 목표

자연어 명령 해석 정확도 | 90% 이상

객체 인식 성능 | mAP@0.5 0.90 이상

물체 위치 추정 오차 | 높이 0~8cm에서 1cm 이내

단일 물체 Pick & Place 최종 성공률 | 85% 이상

다중 물체 및 관계 지시 작업 최종 성공률 | 75% 이상

명령 입력부터 배치까지 평균 시간 | 30초 이내

<p><span>※ 위 수치는 개발 완료 결과가 아니라 프로젝트에서 달성하고자 하는 목표다.</span></p><h2><span>2. Evaluation Methods</span></h2><ul><li><p><span>명령 해석: 평가용 자연어 명령 200개를 대상으로 정답과 결과 비교</span></p></li><li><p><span>객체 인식: 별도로 분리한 실제 이미지 300장을 활용해 성능 평가</span></p></li><li><p><span>좌표 변환: 물체 높이 0cm, 4cm, 8cm 조건에서 위치 오차 측정</span></p></li><li><p><span>Pick &amp; Place: 첫 시도 성공률과 재시도 포함 최종 성공률을 구분해 측정</span></p></li><li><p><span>실행 시간: 명령 입력부터 물체 배치까지 걸린 시간 측정</span></p></li></ul><h2><span>3. Comparison Baselines</span></h2><ul><li><p><span>명령 해석: 키워드 기반 규칙 파서</span></p></li><li><p><span>좌표 변환: 물체 높이 보정이 없는 평면 변환 방식</span></p></li><li><p><span>물체 인식: 미세조정 전 모델 및 YOLO 단독 방식</span></p></li><li><p><span>전체 작업: 고정 좌표 티칭 방식</span></p></li></ul><h2><span>4. Experimental Scenarios</span></h2><ul><li><p><span>L1: 단일 물체 작업</span></p></li><li><p><span>L2: 색상 또는 크기 속성을 이용한 작업</span></p></li><li><p><span>L3: 물체 간 공간 관계를 이용한 작업</span></p></li><li><p><span>L4-A: 정보를 등록한 미학습 물체 작업</span></p></li></ul><p><span>각 시나리오를 반복 수행하고, 모호한 명령 및 실행 불가능한 지시에 대한 대응도 별도로 평가한다.</span></p><h2><span>5. Data Leakage Prevention</span></h2><p><span>실제 촬영 이미지 중 평가용 데이터를 먼저 분리하고, 해당 이미지를 학습 및 합성 데이터 생성에 사용하지 않는다. 최종 평가는 실제 이미지와 실제 로봇 작업 결과를 중심으로 수행한다.</span></p><h2><span>6. Result Recording</span></h2><p><span>평가가 끝나면 다음 항목을 기록한다.</span></p><ul><li><p><span>실험 날짜 및 조건</span></p></li><li><p><span>사용한 모델과 설정</span></p></li><li><p><span>평가 데이터 수</span></p></li><li><p><span>측정 결과 및 목표 달성 여부</span></p></li><li><p><span>실패 사례와 원인 분석</span></p></li><li><p><span>후속 개선 계획</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>