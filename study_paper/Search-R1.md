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
다음 이 논문에서 핵심으로 사용한 PPO와 GRPO를 활용한 목적함수 수식을 설명함. 먼저 PPO임 <br><br>


```math
\mathcal{J}_{PPO}(\theta)=
\mathbb{E}_{x \sim \mathcal{D},\, y \sim \pi_{\mathrm{old}}(\cdot \mid x;\mathcal{R})}
\left[
\frac{1}{\sum_{t=1}^{|y|}I(y_t)}
\sum_{t=1:I(y_t)=1}^{|y|}
\min\left(
\frac{\pi_{\theta}(y_t \mid x,y_{\lt t};\mathcal{R})}
{\pi_{\mathrm{old}}(y_t \mid x,y_{\lt t};\mathcal{R})}A_t,
\mathrm{clip}\left(
\frac{\pi_{\theta}(y_t \mid x,y_{\lt t};\mathcal{R})}
{\pi_{\mathrm{old}}(y_t \mid x,y_{\lt t};\mathcal{R})},
1-\epsilon,1+\epsilon
\right)A_t
\right)
\right]
```
<br>

파이세타, 파이old => 둘다 policy model인데 차이는 current, previous임. <br>
I(yt)는 token loss masking operation이다. such taht llm이 gen한 toekn이면 1, retrieved token이면 0<br>
엡실론 항은 클리핑 해주는 애임. 즉 상한, 하한 정해줌으로써 stabilize training을 해준다<br>
A 얘는 GAE사용하여 계산되고 이 GAE는 future rewards, learned value function 기반으로 되있다잉<br>
파이세타를 파이old로 나눠준 저 생성확률 비율값, 그리고 각 토큰마다 advantage estimate한 추정값, 상한,하한을 만들어주는 엡실론값으로 기대값을 만드는데,<br>
매커니즘은 기대값은 이전모델과 한번이상 역전파한 모델의 생성확률 비율값,1-엡실론, 1+엡실론중 하나가 결정됨.<br>
즉 생성확률 비율값*A로 구하고 토큰개수만큼 나눠줘도 되지만 과도한 학습을 방지하기위해 엡실론으로 상한,하한을 만들어줌으로써 학습범위를 제안한 모습.<br>
다음은 GRPO임, (PPO, GRPO 둘다 실험했고 유의미한 결과가 나왔기 때문에 두개 다 다뤄줘야함)<br><br>

```math
\mathcal{J}_{GRPO}(\theta)=
\mathbb{E}_{x\sim\mathcal{D},\{y_i\}_{i=1}^{G}\sim\pi_{\mathrm{old}}(\cdot\mid x;\mathcal{R})}
\left[
\frac{1}{G}\sum_{i=1}^{G}
\frac{1}{\sum_{t=1}^{|y_i|}I(y_{i,t})}
\sum_{t=1:I(y_{i,t})=1}^{|y_i|}
\min\left(
\frac{\pi_{\theta}(y_{i,t}\mid x,y_{i,\lt t};\mathcal{R})}
{\pi_{\mathrm{old}}(y_{i,t}\mid x,y_{i,\lt t};\mathcal{R})}
\hat{A}_{i,t},
\mathrm{clip}\left(
\frac{\pi_{\theta}(y_{i,t}\mid x,y_{i,\lt t};\mathcal{R})}
{\pi_{\mathrm{old}}(y_{i,t}\mid x,y_{i,\lt t};\mathcal{R})},
1-\epsilon,1+\epsilon
\right)\hat{A}_{i,t}
\right)
-\beta\mathbb{D}_{KL}
\left[\pi_{\theta}\Vert\pi_{\mathrm{ref}}\right]
\right]
```
<br>
PPO에서 몇가지가 수정 및 추가된 수식임.<br>
먼저 얘는 여러개의 답변을 만들고 그걸 평균내서 보상으로 씀. 즉 그룹이라는 개념이 추가로 생김.<br>
따라서 1/G로 나눠주고 그룹 내에 애들을 더해주는 시그마 수식이 추가된거고, <br>
A가 뜻하는건 같음. Advantage estimate한 값인데 PPO는 GAE로 compute해줬다면, 얘는 평균,표준편차 등으로 계산해줌.<br>
즉 compute방식이 달라진 A라는게 차이점임<br>
마지막으로 KL divergence라는게 생김. 즉 발산임<br>
PPO는 클리핑으로 기존 생성확률 비율값과 1에서 엡실론 빼고 더한것중 하나 골라줬다면, <br>
GRPO는 동시에 클리핑해준 최종 값에다가 KL 분산값을 빼줌으로써 좀더 안정성을 챙김.<br>
따라서 좋은 보상을 받았더라도 초기모델과 너무 분산값이 크면 그만큼 빼줌으로써 너무 가중치변화가 크게 안일어나도록 해주는거임<br>
참고로 베타(B)값을 KL앞에 곱해줌으로써 정도조정 가능하게 해놓음. 엡실론과 같은 하이퍼파라미터. <br>
마지막으로 KL 분산 구할때도 retrieved token masking적용 되서 계산된다는점.<br>

### Generation with Multi-turn Search Engine Calling

in this section, rollout process에 대해 설명한다함.<br>
llm이 alternates between text gen end 외부 검색 쿼리 하는 반복적인 프레임워크를 따른다.<br>
(alternates between A end B => 번갈아가면서 요런뜻)<br>
그리고 시스템 지침으로 "search /search" 이런식으로 캡슐화 해준다. 언제? 외부 서치가 필요할떄.<br>
그 다음 검색기로 찾은 정보는 information /information 이렇게 캡슐화되서 롤아웃 시퀀스에 들어오게된다.<br>
그리고 이러한 과정은 iteratively continue 하는데 종료조건이 있음. 종료조건은 크게 2가지<br>
첫번째는 answer /answer 만났을때임. 두번째는 maximum number of action 가 되었을때임.<br>
이러한 내용을 담은 전체 알고리즘은 다른 페이지에 저장해놨다함.<br>
즉 롤아웃에서 최대 행동 수를 정해놓고 그 행동수에 도달했을때 종료, 또는 answer가 나왔을때 종료. 이런 로직인듯<br>

```math
y \sim \pi_{\theta}(\cdot \mid x;\mathcal{R})
= \pi_{\theta}(\cdot \mid x) \bigotimes \mathcal{R}
```
<br>
따라서 이 수식중 좌항은 파이세타 모델이 x와 검색기가 상호작용하면서 돌아가는 확률분포 식인거고,<br>
우항에 식도 같은 의미인데 저 텐서곱 기호가 상호작용을 나타내는걸로 쓰인거구만. 텐서곱으로 쓰인게 아니라.<br>

### Training Template
이 연구에서는 템플릿을 하나 만들었는데, 이 템플릿의 역할을 아래와 같이 설명함.<br>
template that directs the initial LLM to follow 우리의 미리지정한 지침, 이거랑<br>
모델의 아웃풋을 3단계로 structures했는데, first 추론과정, then 서치엔진 호출기능, finally 로 answer.<br>
그리고 제약조건을 structure format으로 제한하고, 특정 내용 편향 피하고, 관찰가능한, 편향없게 보장해준다 라고 함<br>
약간 복잡한데 쉽게말하면 걍 skill임. skill.md 요런거랑 비슷하게 롤아웃에 잘 저장될수 있도록 태그쓰게하고 이런거 첨에 말해주는 용도인듯<br>


### Algorithm 1. LLM Response Rollout with Multi-Turn Search Engine Calls

Generation with Multi-turn Search Engine Calling, 이 단원에서 나온 algorithm에 대한 사진<br>
<p align="center">
  <img src="https://github.com/SeungMin2001/TIL/blob/main/study_paper/assets/study_paper/assets/algorithm1-search-R1.png?raw=true" width="50%">
</p>
<br>

### Reward Modeling
여기서 제시하는 보상함수는 결과기반이고 또 규칙기반임. EM이라고 부르는데 이는 exact matching임<br>

```math
r_{\phi}(x,y)=\mathrm{EM}(a_{\mathrm{pred}},a_{\mathrm{gold}})
```
즉 수식을 보면 보상함수는 EM이고 예측답변과 실제정답인 gold값이 인자로 들어가서 보상을 계산함.<br>
그 다음 내용으로는 Results에 대한 내용인데 이 내용은 스킵하겠다. 어처피 뭐 성능 많이 올랐다는 내용을 할거같아서..<br><br>

# 결론
최종적으로 이 논문이 한걸 3가지로 정리하자면,<br>
1. search engine과 상호작용하면서 강화학습을 시킨것<br>
2. multi-turn으로 진행한것 -> tag를 사용하여 롤아웃을 만들면서 멀티턴 진행<br>
3. 검색기가 찾은 애들의 토큰한테 마스킹해주고 학습에 영향 안준것<br>

즉 멀티턴 환경에서의 롤아웃에서 검색기에서 찾은 토큰은 마스킹하고 llm이 gen한 토큰들만 활용해서 강화학습 돌린것.<br>

# 내 생각
태그를 활용해서 롤아웃에 저장하고 이때 그 태그는 search engine을 부르는 태그이거나 검색기에 대한 답변 등의 텍스트를 알려주기 위한 태그인데,<br>
이러한 태그활용을 학습에 쓸수 있구나 라는걸 배웠고, 이 논문에서는 search engine을 주로 강화학습을 진행했지만 만약 search engine 도구 뿐만 아니라<br>
다양한 도구를 붙혀서 학습 진행해도 유의미한 결과가 나올것같다는 생각을 함. 예를들면 RAG를 하는 모델을 학습시킨다고 할때 단순히 검색기만 붙히는게 아니라,<br>
임베딩하는 모델과 리랭킹할때 쓰이는 모델 등 RAG과정 전역에서 쓰일수 있는 추론을 전부 상호작용 시키면 RAG에 대한 성능이 올라갈수도 있지 않을까? 라는 생각을 했고,<br>
또한 검색기 뿐만 아니라 글을 작성하거나 코드를 작성하거나 이런 것도 tool 연결시켜주고 같이 학습 돌리면 좀더 범용적이고 성능좋은 모델 만들수 있지 않을까? 라는 생각을 가짐<br>
마지막으로 기업 관련해서 활용해본다고 생각했을때,<br>
한국기업 내에서 로컬llm을 사용한다고 할때, 오픈소스 llm 가져와서 이 search-r1방법론으로 자체학습을 돌린다면? 한국어로된 데이터로.<br>
그러면 한국어 기반 RAG성능이 기존 가져온 오픈소스모델 대비 많이 오를수 있을듯? <br>
이번에 나온 qwen4 MoE모델같은거 가져와서 한국어로 RL 돌리면 성능 잘 뽑힐듯? <br>
단 이 논문이 완전 최신논문은 아니기 때문에 완전 방법론을 따르기보단 참고해서 몇가지 응용해보는 정도로 하면 좋을듯.

