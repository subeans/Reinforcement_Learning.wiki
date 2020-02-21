# Reinforcement Learning
``꼭 기억해야할 단어들``  
      
* Environment, action , reward   :        
invisible Environment 에서 agent 가 action을 취하고 그 결과 reward를 받는 상호작용을 통해 학습하는 과정이 기본       
최종적으로 얻는 reward가 최대가 되는 방향으로 학습하는 것이 강화학습의 목표 


* Policy :      
현재의 상태 state에 대해 어떤 action 을 결정해주는 역할    

* Value Function :    
value function 은 어떤 state를 기준으로 agent가 얻게 되는 예상 reward에 대한 총합을 나타내는 함수        
모든 policy를 다 구현해 볼 수 없으므로 value function 을 활용해서 지금의 policy가 좋은 policy인지 안좋은 policy인지 판단

* Model :     
실제 Environment 에서의 action 을 바탕으로 model 을 구축하고 ,어떤 state와 action 이 주어졌을 때 model 은 그 결과로 reward 와 next state를 반환
