# 원하는 포즈로 이미지 만드는 도구

## 도구 설명
- 참조 사진의 관절 정보를 조건으로 넣어 같은 자세의 인물을 만듭니다.

## 사용법
1. GitHub의 [pose_tool.ipynb](pose_tool.ipynb)를 Colab(T4 GPU 런타임)에서 엽니다.
2. 참조 사진 `pose_1.png`, `pose_2.png`를 업로드합니다.
3. 모델 로드, 포즈 추출, 생성, 저장 셀을 순서대로 실행합니다.

예시 사진과 결과는 [samples/](samples/), 프롬프트 전문은 [prompts.md](prompts.md)에 있습니다.

## 테스트 결과
- 포즈 1: 의자에 앉아 두 손을 든 자세 → 프롬프트: sitting on a tall stool, both arms raised → 결과: 앉은 자세와 팔 위치는 맞았습니다.
- 포즈 2: 바닥에 앉아 머리에 손을 댄 자세 → 프롬프트: sitting on the floor, hand touching the side of the head → 결과: 동작은 맞고, 손 위치가 정수리에서 관자놀이로 달라졌습니다.

## 한계
- 손 모양은 재현이 어렵습니다. 포즈 1에서 머리카락을 잡던 손이 펴진 손이 됐습니다.
- 팔이 겹치거나 가려지면 관절이 빠질 수 있습니다. 포즈 2는 자세 설명 문장을 넣어야 머리에 손 댄 동작이 나왔습니다.
