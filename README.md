# 인프런 파이토치 딥러닝 실습

인프런 강의 **[[파이토치] 실전 인공지능으로 이어지는 딥러닝 - 기초부터 논문 구현까지](https://www.inflearn.com/course/%ED%8C%8C%EC%9D%B4%ED%86%A0%EC%B9%98-%EB%94%A5%EB%9F%AC%EB%8B%9D)** (강사: 딥러닝호형)를 수강하며 작성한 실습 코드를 개인 학습 기록용으로 정리한 저장소입니다.

## 실행 환경

- Google Colab (노트북 상단의 `drive.mount`로 구글 드라이브를 연결해 데이터와 가중치를 읽고 씁니다)
- PyTorch, torchvision

학습된 모델 가중치(`*.pth`, `*.pt`)는 용량 때문에 저장소에 포함하지 않았습니다. 해당 노트북을 실행하면 `pytorch/models/` 등에 다시 생성됩니다.

## 구성

```
python/            파이썬 입문
pytorch/           파이토치 입문 ~ 성능 향상
pytorch/advanced/  논문 구현 (ResNet, RepVGG)
pytorch/data/      실습용 CSV 데이터
pytorch/class/     ImageFolder 실습용 더미 이미지
pytorch/results/   실습 결과 이미지
```

## 목차

| 섹션 | 노트북 |
|---|---|
| 파이썬 입문 | [01 Type, Library](<python/01 Type, Library.ipynb>) · [02 Condition, Loop](<python/02 Condition, Loop.ipynb>) · [03 Function](<python/03 Function.ipynb>) · [04 Module](<python/04 Module.ipynb>) · [05 Class](<python/05 Class.ipynb>) · [06 Plot](<python/06 Plot.ipynb>) · [07 Folder Generation](<python/07 Folder Generation.ipynb>) |
| 파이토치 입문 | [01 Tensor](<pytorch/01 Tensor.ipynb>) · [02 Backpropagation](<pytorch/02 Backpropagation.ipynb>) · [03-1 Data Loader](<pytorch/03-1 Data Loader.ipynb>) · [03-2 Data Loader (advanced)](<pytorch/03-2 Data Loader (advanced).ipynb>) |
| 지도 학습 | [04-1 Neural Networks](<pytorch/04-1 Neural Networks.ipynb>) · [04-2 Save information - dict](<pytorch/04-2 Save information - dict.ipynb>) · [04-3 Optimizers](<pytorch/04-3 Optimizers.ipynb>) · [04-4 Cross-Validation](<pytorch/04-4 Cross-Validation.ipynb>) · [05-1 CNN](<pytorch/05-1 CNN.ipynb>) · [05-2 Sequential model](<pytorch/05-2 Sequential model.ipynb>) · [06 RNN](<pytorch/06 RNN.ipynb>) · [07-1 LSTM](<pytorch/07-1 LSTM.ipynb>) · [07-2 GRU](<pytorch/07-2 GRU.ipynb>) · [07-3 Bi-LSTM](<pytorch/07-3 Bi-LSTM.ipynb>) |
| 전이 학습 | [08 Transfer Learning](<pytorch/08 Transfer Learning.ipynb>) · [09 Model Freezing](<pytorch/09 Model Freezing.ipynb>) |
| 비지도 학습 | [10-1 Autoencoder](<pytorch/10-1 Autoencoder.ipynb>) · [10-2 Deep k-Means](<pytorch/10-2 Deep k-Means.ipynb>) · [11 GAN](<pytorch/11 GAN.ipynb>) |
| 시각화 | [12 CAM](<pytorch/12 CAM.ipynb>) · [13 Visualization](<pytorch/13 Visualization.ipynb>) |
| 성능 향상 | [14 Data Imbalance](<pytorch/14 Data Imbalance.ipynb>) · [15-1 Overfitting](<pytorch/15-1 Overfitting.ipynb>) · [15-2 Early stopping](<pytorch/15-2 Early stopping.ipynb>) · [15-2 CutOut](<pytorch/15-2 CutOut.ipynb>) |
| [Advanced] ResNet 구현 | [pytorch/advanced/ResNet](pytorch/advanced/ResNet) |
| [Advanced] RepVGG 구현 | [pytorch/advanced/RepVGG](pytorch/advanced/RepVGG) |

## 저작권

강의 실습 코드의 저작권은 강사에게 있습니다. 이 저장소는 개인 학습 기록용입니다.
