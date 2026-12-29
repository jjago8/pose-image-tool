# 테스트에 쓴 프롬프트

## 공통 설정

- 모델: FLUX.2-klein-4B (GGUF Q4), 텍스트 인코더 `qwen_3_4b`, VAE `flux2-vae`
- 샘플러 `euler`, 4스텝, CFG 1.0, 시드 42

## 시험 01: `samples/pose_1.png`

해상도 576×768. 결과: [`samples/output_01.png`](samples/output_01.png)

**A. 뼈대만 참조**

```
A photorealistic adult firefighter in their thirties, full uniform, in the exact same body pose as the stick figure in the reference image. Plain blue studio wall. No skeleton lines, no colored dots.
```

**B. 뼈대 참조 + 자세 설명**

```
A photorealistic adult firefighter in their thirties, full uniform, in the exact same body pose as the stick figure in the reference image. Sitting on a tall stool, both arms raised with hands up beside the head, knees bent, one leg lifted higher than the other. Plain blue studio wall. No skeleton lines, no colored dots.
```

결과: B에서 의자가 생기고 원본에 더 가까워졌습니다.

## 시험 02: `samples/pose_2.png`

해상도 512×800. 결과: [`samples/output_02.png`](samples/output_02.png)

**A. 뼈대만 참조**

```
A photorealistic adult firefighter in their thirties, full uniform, in the exact same body pose as the stick figure in the reference image. Plain blue studio wall. No skeleton lines, no colored dots.
```

**B. 뼈대 참조 + 자세 설명**

```
A photorealistic adult firefighter in their thirties, full uniform, in the exact same body pose as the stick figure in the reference image. Sitting on the floor with knees bent and spread, ankles crossed in front, one elbow on the knee with the hand touching the side of the head, the other forearm resting across the knees. Plain blue studio wall. No skeleton lines, no colored dots.
```

결과: A는 바닥에 앉은 자세는 따라갔지만 머리에 손을 댄 동작이 빠졌고, B에서는 그 동작까지 나왔습니다.

## 같은 포즈, 다른 인물과 배경 (노트북 실험 C)

B의 자세 설명은 그대로 두고 인물과 배경 문장만 바꿨습니다. 결과 이미지는 [`pose_tool.ipynb`](pose_tool.ipynb)의 실행 결과에 있습니다.

```
A photorealistic adult chef in their forties, white chef uniform and apron, in the exact same body pose as the stick figure in the reference image. (포즈별 자세 설명) Bright restaurant kitchen background. No skeleton lines, no colored dots.
```

결과: 인물과 배경이 바뀌어도 앉은 자세와 팔 위치는 유지됐습니다.
