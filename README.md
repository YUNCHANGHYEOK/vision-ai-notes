# 그림으로 읽는 Vision AI

픽셀에서 시작해 CNN과 Vision Transformer의 구조를 읽고, 논문의 수식과 성능표를 해석하는 12주 한국어 교재입니다.

[첫 강의 시작](01_Image_and_Tensor/README.md) · [12주 개념 지도](00_Roadmap/README.md) · [읽기 진도표](Progress.md) · [용어 사전](Glossary/README.md)

![한 픽셀의 RGB 성분](01_Image_and_Tensor/fig/concept-1.svg)

| 순서 | 핵심 질문 | 주요 개념 |
|---|---|---|
| [1주차 · 이미지에서 텐서까지](01_Image_and_Tensor/README.md) | 사진 한 장은 어떤 숫자 배열이 될까? | 픽셀, RGB, 채널, 텐서, 특징 맵 |
| [2주차 · 신경망의 구조와 동작 원리](02_Deep_Learning/README.md) | 오차를 어떻게 가중치의 변화로 바꿀까? | 뉴런, 선형층, 파라미터, 활성화 함수, MLP |
| [3주차 · 합성곱과 제로 패딩](03_Convolution/README.md) | 어디서 밝기가 달라졌을까? | 커널, 패딩, 보폭, 수용 영역 |
| [4주차 · 백본, 인코더와 모델 구조](04_Feature_and_Architecture/README.md) | 백본과 인코더는 언제 같은 모듈일까? | 표현, 스테이지, FPN, 디코더 |
| [5주차 · CNN 구조의 발전](05_CNN_Models/README.md) | 깊은 CNN은 정보를 어떻게 전달할까? | VGG, ResNet, DenseNet, MobileNet |
| [6주차 · 어텐션과 토큰의 관계](06_Attention/README.md) | 다른 위치에서 어떤 정보를 가져올까? | Q·K·V, softmax, 멀티헤드 |
| [7주차 · Transformer의 구조](07_Transformer/README.md) | 토큰 사이와 토큰 안에서 무엇이 바뀔까? | 위치, FFN, 정규화, 마스크 |
| [8주차 · 패치에서 ViT 토큰까지](08_Vision_Transformer/README.md) | 이미지 조각은 어떻게 토큰이 될까? | 패치 사영, CLS, ViT, Swin |
| [9주차 · 비전 과제와 출력 구조](09_Vision_Tasks/README.md) | 같은 장면을 어떤 모양으로 예측할까? | 분류, DETR, 분할, 복원 |
| [10주차 · 손실과 평가 지표](10_Loss_and_Metrics/README.md) | 학습이 좋아져도 정확도는 왜 그대로일까? | 교차엔트로피, F1, IoU, AP |
| [11주차 · 사전학습과 전이](11_Advanced_Vision/README.md) | 다른 데이터에서 배운 표현을 어떻게 쓸까? | 미세조정, LoRA, CLIP, MAE, SAM |
| [12주차 · 논문에서 주장과 근거 읽기](12_Paper_Analysis/README.md) | 논문의 결론은 어디까지 믿을 수 있을까? | 구조도, 수식, 기준 모델, 절제 실험 |

## 1주차에서 3주차로 이어지는 예시

빨간 화살표의 한 픽셀은 RGB 값이 (230, 45, 35)입니다. 각 성분을 255로 나누면 약 (0.902, 0.176, 0.137)이 됩니다. 이 값에 가중치 (1, 0, −1)과 편향 −0.3을 적용하면 뉴런의 출력은 약 0.465입니다.

이 뉴런 하나로 빨강과 파랑의 차이는 알 수 있지만 화살표의 방향까지 구별하기는 어렵습니다. 방향을 알려면 여러 위치의 관계가 필요합니다.

반올림을 마지막에 하면 아래와 같습니다. 2주차 본문에서는 곱셈 전에 입력을 소수 첫째 자리로 반올림해 0.5를 얻습니다.

```math
z=\frac{230-35}{255}-0.3\approx 0.465
```

## 추가 읽기

- [텐서와 전처리](01_Image_and_Tensor/more.md)
- [순전파, 역전파, 최적화와 일반화](02_Deep_Learning/more.md)

각 장에는 그림과 계산 예시, 관련 대학 강의와 원문 링크가 있습니다. 별도 설치 없이 위 목차에서 바로 읽을 수 있습니다.
