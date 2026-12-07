# How RLHF Works

**RLHF 기초 — 사람의 선택을 점수로 바꾸기.** RLHF(Reinforcement Learning from Human Feedback, 사람의 피드백으로 하는 강화학습)를 강화학습을 모른다는 가정에서 출발해 브라우저에서 직접 계산하며 따라가는 인터랙티브 교육 자료입니다. 강화학습은 점수만 있으면 배우지만 “좋은 답”의 점수는 손으로 쓸 수 없습니다. 그래서 사람은 정답을 쓰는 대신 둘 중 나은 쪽을 고르고, 그 비교로 만든 보상 모델을 최대화하되 원래 모델에서 너무 멀어지지 않게(KL) 붙잡습니다. 프롬프트 하나·응답 60개짜리 장난감 세계에서 SFT → 정책 기울기 → 보상 모델 → PPO → DPO를 전부 실제로 학습시킵니다.

🔗 **[데모 바로가기](https://dev-jonghoonpark.github.io/how-rlhf-works/)**

## 다루는 내용

1. **다음 말 맞히기 ≠ 지시 따르기** · 사전학습 분포와 사람 선호를 나란히 놓고 보기. 온도로는 고칠 수 없다
2. **SFT** · 시연을 흉내 내는 학습과 그 천장. 시연을 200개로 늘려도 시연 자체의 점수를 넘지 못한다
3. **강화학습 3분 요약** · 정책·행동·보상, 정책 기울기(REINFORCE)를 브라우저에서 한 스텝씩. 기준선의 역할, 뽑아 본 적 없는 답은 배우지 못하는 탐색 문제
4. **손으로 쓴 보상** · “개구리가 나온 횟수”와 “글자 수”로 채점 규칙을 만들면 1등이 되는 답 읽어 보기
5. **Bradley–Terry** · P(a ≻ b) = σ(r(a) − r(b)), 라벨러 40명 투표, 일치율 72.6%에 맞춘 잡음
6. **보상 모델 학습** · 순위 데이터의 C(K,2)쌍으로 브라우저에서 학습. 정확도 천장, “길수록 좋다”로 외삽하는 RM
7. **PPO와 KL** · RM을 채점자로 세운 강화학습, θ 평면에서 최적점 w/β로 가는 궤적
8. **β와 보상 해킹** · π ∝ π_SFT·exp(r/β). RM 점수는 계속 오르는데 진짜 선호는 정점을 찍고 내려온다
9. **DPO** · 같은 비교 데이터로 보상 모델 없이 같은 곳에 도착하고, 같은 보상 해킹 지점으로도 간다
10. **한 장 정리**와 **퀴즈** 7문항

InstructGPT 논문의 데이터·설정·결과(PPO-ptx, 정렬 세금, 85 ± 3% 선호)는 [How InstructGPT Works](https://github.com/dev-jonghoonpark/how-instructgpt-works)에서 다룹니다.

## 참고

- Christiano 외 (2017), *Deep Reinforcement Learning from Human Preferences* — [arXiv:1706.03741](https://arxiv.org/abs/1706.03741)
- Stiennon 외 (2020), *Learning to summarize from human feedback* — [arXiv:2009.01325](https://arxiv.org/abs/2009.01325)
- Ouyang 외 (2022), *Training language models to follow instructions with human feedback* — [arXiv:2203.02155](https://arxiv.org/abs/2203.02155)
- Gao, Schulman & Hilton (2022), *Scaling Laws for Reward Model Overoptimization* — [arXiv:2210.10760](https://arxiv.org/abs/2210.10760)
- Rafailov 외 (2023), *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* — [arXiv:2305.18290](https://arxiv.org/abs/2305.18290)
- Williams (1992), *Simple statistical gradient-following algorithms for connectionist reinforcement learning* — [doi:10.1007/BF00992696](https://doi.org/10.1007/BF00992696)
- Schulman 외 (2017), *Proximal Policy Optimization Algorithms* — [arXiv:1707.06347](https://arxiv.org/abs/1707.06347)

[how-ai-works](https://github.com/dev-jonghoonpark/how-ai-works) 시리즈의 일부입니다.
