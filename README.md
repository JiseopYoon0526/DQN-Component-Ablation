# DQN Component Ablation Experiments

DQN의 주요 구성 요소(Replay Buffer, Target Network, Learning Rate, epsilon greedy)가 학습에 미치는 영향 실험

## 실험 환경
환경: CartPole-v1(Gymnasium)

알고리즘: DQN

라이브러리: gymnasium, torch, numpy

## 실험 내용

아래 네 개의 실험을 서로 다른 3개의 시드에서 진행 후 비교 

- Target Network 유무
- Replay Buffer 크기 변화 (1000/5000/10000)
- Learning Rate 변화 (0.00001/0.0001/0.001/0.01)
- epsilon decay 속도 변화 (0.998/0.995/0.99)

## 실험 결과
DQN_Component_Experiment.ipynb 참조
