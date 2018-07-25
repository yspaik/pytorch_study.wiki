1. Introduction

- 배경
* Attention 모델은 시계열 모델에 대해 잘 사용되고 있지만, 이미지 인식 등의 feedforward network에는 잘 사용되지 않음
* 최근 이미지 인식 기술 향상으로 ResNet을 이용하여 층을 깊게 할 수 있음
→ ResNet을 이용한 `깊은`CNN 대해 attention을 적용 하고 정밀도 향상을 도모

- 모델 구조와 성과

*1. Stacked network structure*
* 여러 Attention Module을 쌓아 만든 모델 구조. Attention Module은 다른 종류로도 연결될 수 있음

*2. Attention Residual Learning*
* 단순히 Attention Module을 연결하는 것만으로는 정확도가 떨어짐.
* Residual Network를 고려하여 hundreds of layers의 네트워크를 연결

*3. Bottom-up top-down feedforward attention*
* Bottom-up (배경의 차이 등) attention 하는 방법
* Top-down (사전 지식 등) attention 하는 방법

   → 안정 층을 늘리고 정확도 향상, End-to-End 깊은 네트워크에 쉽게 적용, 효율적인 계산
![예제 이미지 : Attention Mask에 따른 다른 Feature를 보여줌](http://blog.paralleldots.com/wp-content/uploads/2017/08/Image-Classification-AttentionNetworks.png)

2. Related Work

3. Residual Attention Network - 제안 모델

![](https://image.slidesharecdn.com/residualattentionnetworkforimageclassification-170907072057/95/dl-residual-attention-network-for-image-classification-8-638.jpg?cb=1507096406)

3.1. Attention Residual Learning

