# 논문에서 헷갈리는 개념 비교

[12주 로드맵](../00_Roadmap/README.md) · [읽기 진도](../Progress.md)

첫 열의 숫자를 누르면 해당 개념을 설명한 장이 열린다. 저자마다 모듈의 경계를 다르게 잡을 수 있다.

| 주 | 함께 나오는 말 | 구분하는 기준 |
|---|---|---|
| [1](../01_Image_and_Tensor/README.md) | 픽셀 / 채널 | 위치 한 곳과 그곳에서 기록한 성분을 구분한다. RGB 한 픽셀에는 세 값이 있다. |
| [1](../01_Image_and_Tensor/README.md) | shape / dtype | 축별 길이와 값의 저장 형식이다. float32만 보고 값의 범위가 [0,1]이라고 판단할 수 없다. |
| [1](../01_Image_and_Tensor/README.md) | CHW / HWC | 채널 축을 놓는 위치가 다르다. N 또는 B는 흔히 배치 축이다. |
| [1](../01_Image_and_Tensor/README.md) | permute / reshape | 축의 대응을 바꾸는지, 원소 순서를 따라 모양을 다시 정하는지 본다. |
| [1](../01_Image_and_Tensor/README.md) | resize / crop / pad | 격자를 다시 계산하거나 일부를 선택하거나 외곽을 채운다. |
| [1](../01_Image_and_Tensor/README.md) | 스케일 변환 / 표준화 | 단위를 바꾸는 연산과 평균을 빼고 표준편차로 나누는 연산을 구분한다. |
| [2](../02_Deep_Learning/README.md) | 파라미터 / 하이퍼파라미터 | 학습으로 갱신되는 가중치와 학습자가 정하는 학습률이 예다. |
| [3](../03_Convolution/README.md) | stride / dilation | 필터 위치 사이의 이동 폭과 필터 내부에서 읽는 점 사이의 간격이다. |
| [3](../03_Convolution/README.md) | zero padding / receptive field | 외곽을 0으로 채우는 처리와 출력 한 위치에 영향을 줄 수 있는 입력 영역이다. |
| [4](../04_Feature_and_Architecture/README.md) | feature map / embedding | 공간별 특징 배열과 학습된 표현 벡터를 떠올린다. 특징 맵의 각 위치도 임베딩으로 볼 수 있다. |
| [4](../04_Feature_and_Architecture/README.md) | backbone / encoder | 주된 특징 추출망이라는 역할과 입력을 내부 표현으로 바꾸는 기능이다. ViT 하나가 둘 다 맡을 수 있다. |
| [4](../04_Feature_and_Architecture/README.md) | neck / head | 여러 단계의 특징을 가공·결합하는 부분과 태스크의 예측값을 내는 부분이다. FPN과 탐지 예측층이 예다. |
| [4](../04_Feature_and_Architecture/README.md) | encoder / decoder | 내부 표현을 만드는 쪽과 이를 활용해 목적 출력을 구성하는 쪽이다. 디코더가 항상 원본을 복원하지는 않는다. |
| [5](../05_CNN_Models/README.md) | addition / concatenation | 대응 위치를 더하는 잔차 연결과 축을 따라 나란히 붙이는 연산을 구별한다. |
| [6](../06_Attention/README.md) | self / cross attention | Q와 K,V가 같은 입력 시퀀스에서 왔는지 다른 입력에서 왔는지 본다. |
| [7](../07_Transformer/README.md) | LayerNorm / BatchNorm | 통계를 내는 축을 확인한다. 토큰별 특징 축과 CNN의 채널별 배치·공간 축이 대표적인 예다. |
| [8](../08_Vision_Transformer/README.md) | patch / patch token | 이미지의 작은 영역과 그 영역을 사영한 토큰을 구분한다. CLS처럼 이미지 조각이 없는 토큰도 있다. |
| [8](../08_Vision_Transformer/README.md) | 패치 수 / 토큰 차원 | 224 정사각형을 겹치지 않는 16 정사각형으로 나누면 196개다. 각 토큰의 길이는 모델이 정한다. |
| [9](../09_Vision_Tasks/README.md) | semantic / instance | 같은 클래스의 물체들을 개별 객체로 나누는지 확인한다. |
| [10](../10_Loss_and_Metrics/README.md) | loss / metric | 최적화에 쓰는 목적함수와 성능을 보고하는 기준이다. 일부는 양쪽에 쓰인다. |
| [11](../11_Advanced_Vision/README.md) | linear probing / fine-tuning | 보통 전자는 표현을 동결하고 선형층만 학습하며 후자는 기존 가중치 일부 또는 전체를 조정한다. |
| [12](../12_Paper_Analysis/README.md) | baseline / ablation | 비교의 기준이 되는 방법과 특정 요소의 기여를 분리하는 통제 실험이다. |

### 원문에서 용례 찾아보기

[CS231n 합성곱](https://cs231n.github.io/convolutional-networks/) · [FPN 그림 2](https://arxiv.org/abs/1612.03144) · [Transformer 3절](https://arxiv.org/abs/1706.03762) · [ViT 그림 1](https://arxiv.org/abs/2010.11929)
