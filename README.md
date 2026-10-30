# How RLHF Works

**RLHF — 사람의 선택을 점수로 바꾸기.** Ouyang 외(2022)의 「Training language models to follow instructions with human feedback」(InstructGPT, NeurIPS 2022)를 브라우저에서 직접 계산하며 따라가는 인터랙티브 교육 자료입니다. 사람은 정답을 쓰는 대신 둘 중 나은 쪽을 고르고, 그 비교를 점수로 바꾼 보상 모델을 최대화하되 원래 모델에서 너무 멀어지지 않게(KL) 붙잡는다는 것을 축으로, 프롬프트 하나·응답 60개짜리 장난감 세계에서 SFT → 보상 모델 → PPO를 전부 실제로 학습시키고 DPO까지 이어 갑니다.

🔗 **[데모 바로가기](https://dev-jonghoonpark.github.io/how-rlhf-works/)**

## 다루는 내용

1. **다음 말 맞히기 ≠ 지시 따르기** · 사전학습 분포와 사람 선호를 나란히 놓으면 가장 좋은 답의 확률 순위가 60개 중 44위. 온도로는 고칠 수 없다(그림 8의 GPT-3처럼 지시문을 이어 쓰기)
2. **SFT** · 시연 12개로 16에폭 학습하면 검증 손실은 1에폭에서 바닥을 찍고 오르지만 사람 선호는 계속 오른다(3.5절). 흉내 내기의 천장은 시연 자체
3. **Bradley–Terry** · P(a ≻ b) = σ(r(a) − r(b)), 라벨러 40명 투표, 두 라벨러 일치율을 논문의 72.6%에 맞춘 잡음
4. **보상 모델 학습** · 식 (1)의 C(K,2)쌍 묶음 배치를 브라우저에서 학습. 정확도 천장, 시연 평균 0으로 맞추는 편향, “길수록 좋다”로 외삽하는 선형 RM
5. **PPO** · 배치 512 · 미니배치 64 · 클립 0.2(부록 C.4)로 RM을 최적화하며 θ 평면에서 최적점 w/β로 가는 궤적
6. **β와 보상 해킹** · π ∝ π_SFT·exp(r/β)를 β마다 계산. RM 점수는 계속 오르는데 진짜 선호는 β ≈ 0.7에서 정점을 찍고 SFT 수준으로 돌아온다(Stiennon 그림 5, Gao 외)
7. **ptx와 정렬 세금** · 식 (2)의 γ항은 세금을 돌려받으면서 보상을 대부분 지키지만, β만 키우면 보상까지 잃는다(부록 E.6, 그림 33·34, 표 14)
8. **결과** · 그림 1 재현과 Bradley–Terry 맞대결 추정(175B InstructGPT vs GPT-3: 추정 86%, 논문 85 ± 3%), 1.3B > 175B
9. **DPO** · 같은 비교 데이터로 학습한 DPO가 RM + 닫힌 해와 소수점까지 같은 곳에 도착하고, β가 작으면 같은 보상 해킹 지점으로 간다
10. **퀴즈** 7문항

## 참고

- Ouyang 외 (2022), *Training language models to follow instructions with human feedback* — [arXiv:2203.02155](https://arxiv.org/abs/2203.02155)
- Christiano 외 (2017), *Deep Reinforcement Learning from Human Preferences* — [arXiv:1706.03741](https://arxiv.org/abs/1706.03741)
- Stiennon 외 (2020), *Learning to summarize from human feedback* — [arXiv:2009.01325](https://arxiv.org/abs/2009.01325)
- Gao, Schulman & Hilton (2022), *Scaling Laws for Reward Model Overoptimization* — [arXiv:2210.10760](https://arxiv.org/abs/2210.10760)
- Rafailov 외 (2023), *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* — [arXiv:2305.18290](https://arxiv.org/abs/2305.18290)

[how-ai-works](https://github.com/dev-jonghoonpark/how-ai-works) 시리즈의 일부입니다.
