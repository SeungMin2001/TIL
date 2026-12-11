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

