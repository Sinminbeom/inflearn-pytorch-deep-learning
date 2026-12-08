# PyTorch 딥러닝 학습 기록

인프런 강의 **[[파이토치] 실전 인공지능으로 이어지는 딥러닝 - 기초부터 논문 구현까지](https://www.inflearn.com/course/%ED%8C%8C%EC%9D%B4%ED%86%A0%EC%B9%98-%EB%94%A5%EB%9F%AC%EB%8B%9D)** (강사: 딥러닝호형)를 수강하며 실습한 코드를 개인 학습 기록용으로 정리한 저장소입니다.

개념 정리는 velog **[딥러닝 시리즈](https://velog.io/@minbeom/series/딥러닝)** 에 따로 작성하고 있습니다. 강의 범위를 넘어서는 [트랜스포머](https://velog.io/@minbeom/트랜스포머)와 [디퓨전 모델](https://velog.io/@minbeom/Diffusion-Model)도 이 시리즈에서 함께 정리했습니다.

## 학습 범위

- **파이토치 기초**: Tensor, 자동 미분과 역전파, Dataset·DataLoader 구성
- **지도 학습**: MLP, CNN, RNN·LSTM·GRU·Bi-LSTM, 교차 검증, 옵티마이저(SGD·Momentum·Adam)와 학습률 스케줄링
- **전이 학습**: 사전학습 ResNet-18 미세 조정, 합성곱 층 프리징
- **비지도 학습**: Autoencoder, Deep k-Means(Pattern Recognition Letters 2020), GAN
- **시각화**: CAM(CVPR 2016), t-SNE
- **성능 향상**: 데이터 불균형(Weighted Random Sampling, Weighted Loss), 과적합 대응(Early stopping, CutOut)
- **논문 구현**: ResNet(CVPR 2016), RepVGG(CVPR 2021)를 직접 구현하고 CIFAR-10으로 학습

## 대표 결과

**CAM**: STL-10으로 학습한 ResNet-18이 분류할 때 주목한 영역

![CAM](pytorch/results/cam.png)

| t-SNE: 직접 구현한 ResNet-18의 CIFAR-10 특징 분포 | GAN: Fashion-MNIST 이미지 생성 과정 |
|---|---|
| <img src="pytorch/advanced/ResNet/results/resnet18_tSNE.png" width="380"> | <img src="pytorch/results/fashion_items_vnlgan.gif" width="300"> |

## 목차

| 섹션 | 실습 노트북 | 정리 글 (velog) |
|---|---|---|
| 파이썬 입문 | [01 Type, Library](<python/01 Type, Library.ipynb>) · [02 Condition, Loop](<python/02 Condition, Loop.ipynb>) · [03 Function](<python/03 Function.ipynb>) · [04 Module](<python/04 Module.ipynb>) · [05 Class](<python/05 Class.ipynb>) · [06 Plot](<python/06 Plot.ipynb>) · [07 Folder Generation](<python/07 Folder Generation.ipynb>) | |
| 파이토치 입문 | [01 Tensor](<pytorch/01 Tensor.ipynb>) · [02 Backpropagation](<pytorch/02 Backpropagation.ipynb>) · [03-1 Data Loader](<pytorch/03-1 Data Loader.ipynb>) · [03-2 Data Loader (advanced)](<pytorch/03-2 Data Loader (advanced).ipynb>) | [미분](https://velog.io/@minbeom/미분) · [하강법](https://velog.io/@minbeom/하강법) · [경사 하강법](https://velog.io/@minbeom/경사-하강법) |
| 지도 학습 | [04-1 Neural Networks](<pytorch/04-1 Neural Networks.ipynb>) · [04-2 Save information - dict](<pytorch/04-2 Save information - dict.ipynb>) · [04-3 Optimizers](<pytorch/04-3 Optimizers.ipynb>) · [04-4 Cross-Validation](<pytorch/04-4 Cross-Validation.ipynb>) · [05-1 CNN](<pytorch/05-1 CNN.ipynb>) · [05-2 Sequential model](<pytorch/05-2 Sequential model.ipynb>) · [06 RNN](<pytorch/06 RNN.ipynb>) · [07-1 LSTM](<pytorch/07-1 LSTM.ipynb>) · [07-2 GRU](<pytorch/07-2 GRU.ipynb>) · [07-3 Bi-LSTM](<pytorch/07-3 Bi-LSTM.ipynb>) | [인공 신경망](https://velog.io/@minbeom/인공-신경망) · [손실함수와 최적화](https://velog.io/@minbeom/손실함수와-최적화) · [확률적 경사 하강법과 최적화 기법](https://velog.io/@minbeom/확률적-경사-하강법과-최적화-기법) · [기울기 사라짐](https://velog.io/@minbeom/기울기-사라짐) · [합성곱 연산](https://velog.io/@minbeom/합성곱-연산Convolutional-Operation) · [합성곱 신경망](https://velog.io/@minbeom/합성곱-신경망) · [순환 신경망](https://velog.io/@minbeom/순환-신경망) · [LSTM과 GRU](https://velog.io/@minbeom/LSTM-and-GRU) · [순환 신경망의 발전](https://velog.io/@minbeom/순환-신경망의-발전) |
| 전이 학습 | [08 Transfer Learning](<pytorch/08 Transfer Learning.ipynb>) · [09 Model Freezing](<pytorch/09 Model Freezing.ipynb>) | |
| 비지도 학습 | [10-1 Autoencoder](<pytorch/10-1 Autoencoder.ipynb>) · [10-2 Deep k-Means](<pytorch/10-2 Deep k-Means.ipynb>) · [11 GAN](<pytorch/11 GAN.ipynb>) | [생성적 적대 신경망](https://velog.io/@minbeom/Generative-Adversarial-Networks) |
| 시각화 | [12 CAM](<pytorch/12 CAM.ipynb>) · [13 Visualization](<pytorch/13 Visualization.ipynb>) | |
| 성능 향상 | [14 Data Imbalance](<pytorch/14 Data Imbalance.ipynb>) · [15-1 Overfitting](<pytorch/15-1 Overfitting.ipynb>) · [15-2 Early stopping](<pytorch/15-2 Early stopping.ipynb>) · [15-2 CutOut](<pytorch/15-2 CutOut.ipynb>) | [과적합](https://velog.io/@minbeom/overfitting) |
| 논문 구현: ResNet | [pytorch/advanced/ResNet](pytorch/advanced/ResNet) | |
| 논문 구현: RepVGG | [pytorch/advanced/RepVGG](pytorch/advanced/RepVGG) | |

## 기록 방식

- 첫 커밋(`caef14b`)은 강의를 따라 실습을 마친 상태입니다.
- 이후 커밋에는 직접 수정하거나 추가로 실험한 내용이 쌓입니다. 무엇을 바꿨는지는 커밋 이력에서 확인할 수 있습니다.

## 실행 환경

- Google Colab (노트북 상단의 `drive.mount`로 구글 드라이브를 연결해 데이터와 가중치를 읽고 씁니다)
- PyTorch, torchvision

학습된 모델 가중치(`*.pth`, `*.pt`)는 용량 때문에 저장소에 포함하지 않았습니다. 해당 노트북을 실행하면 `pytorch/models/` 등에 다시 생성됩니다.

## 저작권

강의 실습 코드의 저작권은 강사에게 있습니다. 이 저장소는 개인 학습 기록용입니다.
