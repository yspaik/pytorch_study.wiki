* 논문 제목: Attention U-Net: Learning Where to Look for the Pancreas 
* 논문 링크: https://arxiv.org/abs/1804.03999
* 소스코드: https://github.com/ozan-oktay/Attention-Gated-Networks

1. Introduction
* attention 개념을 UNet에 적용

2. Structure

* 같은 stage → feature의 크기가 같은 u-net 구조
* Attention Gateway를 지나는 부분이 일반 u-net과의 차별점
![](https://www.researchgate.net/publication/324472010/figure/fig1/AS:614439988494349@1523505317982/A-block-diagram-of-the-proposed-Attention-U-Net-segmentation-model-Input-image-is.png)

3. Attention Gate
* input은 두가지 : g, x
* x는 encoder로부터 오는 feature
* g는 decoder부분의 아래로부터 들어오는 gating signal


![](https://camo.githubusercontent.com/68bd005ca4e37916718791dfea6e76dca58aac91/68747470733a2f2f7777772e646f632e69632e61632e756b2f7e6f6f323131332f696d672f617474656e74696f6e5f676174652e706e67)

![](pytorch_study/Attention-Unet.jpg)