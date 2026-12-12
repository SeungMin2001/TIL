<p align="center">
  <img src="https://github.com/SeungMin2001/TIL/blob/main/study_paper/assets/study_paper/assets/RAG-RL.png" width="70%"><br>
  https://aclanthology.org/2026.findings-eacl.294.pdf
</p><br>

### Abstract
현재 RAG는 imperfect하게 exhibit하고있어. recall과 precision을.<br>
이를 해결하고자 우린 RAG-RL이라는 모델을 만들었어.<br>
이 모델은 멀티홉 환경에서 학습했었어.<br>
그리고 시프팅했어. 즉 이전했어. 뭐를? -> 부담을, 어떤부담? -> 관련 문서를 식별하는 부담. 어디서 어디로 이전했는데? -> 검색기에서 생성기로<br>
(즉 멀티홉 환경에서 학습돌리면서 질문과 관련된 문서를 식별하는거를 검색기가 다 하는게 아니라 생성기도 식별하는 어떤 계산을 하겠끔 설계되었겠군.)<br>
그 다음 우린 커리큘럼 러닝을 사용했다, where 다양한 노이즈가 있는 검색 환경에서. (이게 뭔지느 뒤에 자세하게 나올듯?)<br>
우린 밴치마크로 MHQA 데이터셋을 사용했고, 더 적은 distractor documents를 학습에 사용했더니 모델성능 올랐음.<br>
이러한 것들로 우린 실증적 통찰을 제공함<br>

### Introduction
기존 RAG는 검색기와 생성모델이 함께 작동하는거에 의존한다.<br>
이전 연구들이 검색기 최적화, 리랭킹 모델으로부터 그들의 시스템을 상당히 발전시킨컨 맞지만,<br>
여전히 추론을 요구하는 관련 현실세계 문맥에는 어려움이 존재한다.<br>
특히 관련성이 의미적 유사성을 넘어서는 거에서 어려움이 존재한다.<br>
(여기서 말이 좀 어려움. whose relevance goes beyond semantic similarity. 이럼)<br>
(내가 이해한바로는 기존 RAG는 벡터 유사성으로 문맥 가져오는데 얘는 이러한 의미적 유사성을 넘어서 
멀티홉 이런과정으로부터 뭔가 논리적 추론을 통해서 더 잘 가져올수 있다라는 말인듯?)<br>
이전 연구에서는 생성모델이 종종 효과적으로 많은 문서로부터 정보를 통합하는거에 어려움을 가졌음을 보여줬다.<br>
이러한 한계는 특히 코드 생성, 긴 문맥을 포함하는 환경에서 제한된 추론 능력때문에 생긴거라고 여겨진다.<br>


