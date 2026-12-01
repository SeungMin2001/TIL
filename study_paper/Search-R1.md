<h3 align="center">Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning</h3>
<p align="center">
  <img src="https://github.com/SeungMin2001/TIL/blob/main/study_paper/assets/study_paper/assets/Search-R1_images2" width="70%">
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
1번은 RL Framework and Stability임 <br>
2번은 Multi-Turn Interleaved Reasoning and Search임<br>
3번은 Reword Desing임<br><br>
(메이비 1번이 마스킹, 2번이 다단계추론, 3번이 결과기반 보상함수로 연결되겠군)<br><br>
우리는 이 문제를 해결하기 위해 Search R1 만들었다.<br>
위의 3개의 key challenges를 우린 이렇게 접근했어 <br>
1번은 RL도중 검색기를 환경의 일부로 구성하여 검색기와의 상호작용 stability를 챙겼고, <br>
검색과 llm 토큰생성을 번갈아가면서 하도록 샘플링했고, <br>
PPO, GRPO에 대한 결과들 다 포함했고, 검색된 토큰에 대해 마스킹 적용해서 stable 최적화했어<br>







