<p align="center">
  <img src="https://github.com/SeungMin2001/TIL/blob/main/study_paper/assets/study_paper/assets/Search-R1_images2" width="70%"><br>
  https://arxiv.org/pdf/2503.09516
</p><br>

### Abstract
llm이 추론할때 search engines을 사용하는 능력은 suboptimal 하다. -> 현재 llm은 검색기 잘 못쓴다고 깜 <br>
강화학습 할때 검색기 잘 사용하도록 훈련되어야 함 <br>
그래서 우리가 Search-R1을 만들었어 ㄷㄷ -> RL 확장판 <br>
이건 답변을 여러개 만들고(메이비 GRPO 사용하기 위해서겠지?) 다단계 추론을 한다 <br>
검색한 토큰들에게 마스킹 하는 기능 넣었고 결과기반 보상함수 썼어. <br> 
그랬더니 qwen 2.5 -3b, 7b로 실험해보니 성능 이빠이 늘었음 <br>

### introduction
llm은 짱이야, 복잡한 추론을 해야하는 challenges와 최신정보와 외부소스 잘 가져와야한다는 challenges를 encounter했어 여기서 RAG가 등장해 등등<br>
뻔한얘기 주르륵<br>
training 할때 검색기랑 잘 interact 해야해. <br>
openAI o1, DeepSeek-R1 등 RL 나오고 나서 3개의 key challenges가 생김.<br>
1번은 RL Framework and Stability임, 2번은 Multi-Turn Interleaved Reasoning and Search임<br>
3번은 Reword Desing임, (메이비 1번이 마스킹, 2번이 다단계추론, 3번이 결과기반 보상함수로 연결되겠군)<br>
우리는 이 문제를 해결하기 위해 Search R1 만들었다. 위의 3개의 key challenges를 우린 이렇게 접근했어 <br>
1번은 RL도중 검색기를 환경의 일부로 구성하여 검색기와의 상호작용 stability를 챙겼고, <br>
검색과 llm 토큰생성을 번갈아가면서 하도록 샘플링했고, <br>
PPO, GRPO에 대한 결과들 다 포함했고, 검색된 토큰에 대해 마스킹 적용해서 stable 최적화했어<br>
2번은 search calls를 invoking할때 <search> and </search> 이런 토큰을 만나면 트리거되도록 해서 invoking하는 식으로 설계됨. <br>
search 뿐만 아니라 <information>, <think>, <answer> 등 다양한 토큰이 존재.<br>
즉 이러한 토큰로 트리거되는걸 이용하여 iterative하는 의사결정을 할수 있게 했다.-> multi-turn <br> 
3번은 단순한 결과기반 보상함수를 선택하고 복잡한 과정기반 보상함수를 피했다라고 말함.<br>
(과정기반 보상함수의 구현이 어려워서 피한건지, 성능이 더 안나와서 피한건지 궁금...)<br>
minimal이라고 표현하는거 보면 비용, 구현난이도 측면에서 더 효과적이였다고 이해하는게 맞는듯..<br>

### Search-R1

우린 디테일한 디자인을 제시한다. 훈련을 위한, Search-R1의<br>
총 4가지로 나누는데, 먼저 1번, search engine을 활용하기 위한 확장된 RL부터 ㄱㄱ <br>
아래는 1번에 해당하는 수식 <br>

```math
\Huge
\max_{\pi_{\theta}}
\mathbb{E}_{x \sim \mathcal{D},\, y \sim \pi_{\theta}(\cdot \mid x;\mathcal{R})}
[r_{\phi}(x,y)]
-\beta \mathbb{D}_{\mathrm{KL}}
[\pi_{\theta}(y \mid x;\mathcal{R})
\Vert
\pi_{\mathrm{ref}}(y \mid x;\mathcal{R})]
```
<br>
이 1번수식은 기존 RL 수식과 매우 비슷함. 다른점이라 하면 기존 policy llm 조건부확률 때릴때 x가 아닌 x;R이라는점.<br>
다른 KL분산을 빼주는거나 보상함수 넣어주는건 기존 RL과 동일함<br>
결론적으로 그냥 검색기와의 상호작용을 하면서 학습하겠다라는걸 강조한 수식<br>
그다음 PPO vs GRPO 매커니즘 비교 figure 나오는데 논문에서는 두개 다 실험하고 결과 기록함.<br>
그리고 이번 논문은 PPO,GRPO기반으로 접근법 만들었다고 말함. build upon PPO,GRPO <br> 
다음으로 loss masking for retrieved tokens임<br>
search-R1에서, 롤아웃은 llm이 만든 토큰 + 외부에서 검색된 토큰으로 구성된다<br>
검색된 토큰도 optimization에 쓰면 의도하지 않은 학습결과 나올수 있다. -> 쓰지 마라라고 말하는듯.<br>
그래서 이 retrieved token에 maks 씌워서 optimization에 안쓰이도록 하겠다 이말이구만.<br>
그래서 llm이 gen한 token만 쓰고 retrieved token은 excluding 한다라고 말함.<br>
다음 이 논문에서 핵심으로 사용한 PPO와 GRPO의 수식을 설명함. 먼저 PPO수식임 <br>


```math
\begin{aligned}
\mathcal{J}_{PPO}(\theta)
&= \mathbb{E}_{x\sim\mathcal{D},\,y\sim\pi_{\text{old}}(\cdot\mid x;\mathcal{R})} \\
&\Bigg[
\frac{1}{\sum_{t=1}^{\lvert y\rvert}I(y_t)}
\sum_{t=1:I(y_t)=1}^{\lvert y\rvert} \\
&\quad \min\Bigg(
\frac{\pi_\theta(y_t\mid x,y_{<t};\mathcal{R})}
{\pi_{\text{old}}(y_t\mid x,y_{<t};\mathcal{R})}A_t, \\
&\quad \text{clip}\Bigg(
\frac{\pi_\theta(y_t\mid x,y_{<t};\mathcal{R})}
{\pi_{\text{old}}(y_t\mid x,y_{<t};\mathcal{R})},
1-\epsilon,1+\epsilon
\Bigg)A_t
\Bigg)
\Bigg]
\end{aligned}
```








