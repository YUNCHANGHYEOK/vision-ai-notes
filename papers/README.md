# 논문 읽기 · 새 범주를 어떻게 다룰까?

| 질문 | 입력 단서 | 출력 |
|---|---|---|
| [Generalized Category Discovery](gcd.md) | 일부 이미지에만 범주 라벨이 있음 | 기존 범주와 새 범주가 섞인 이미지의 그룹 |
| [Few-shot segmentation과 PANet](few-shot.md) | 소수의 예시 이미지와 마스크 | 질의 이미지의 대상 픽셀 |
| [Attention Is All You Need](../03_Attention_and_ViT/README.md) | 토큰의 내용과 위치 | 문맥을 반영한 토큰 표현 |

논문을 읽을 때는 모델이 평가 시점에 받는 정보와 연구자가 채점에만 사용하는 정보를 먼저 구분합니다. 예시 마스크, 새 범주의 수, 정답 마스크 중 어느 것이 입력인지에 따라 같은 점수도 의미가 달라집니다.
