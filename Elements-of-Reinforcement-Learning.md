# Reinforcement Learning
``꼭 기억해야할 단어들``  
      
* Environment, action , reward   :      
정의된 주체 agent 가 주어진 환경 Environment 의 현재상태 state 에서 action 을 취하고 이때 환경의 상태가 변하면서 agent는 reward를 받게 되고 이러한 상호작용으로 받는 reward를 기반으로 최종적으로 얻는 reward가 최대가 되는 방향으로 학습하는 것이 강화학습의 목표       
관찰-행동-보상 == ' experience ' 

* Policy :      
현재의 상태 state에 대해 어떤 action 을 결정해주는 역할    

* Value Function :    
value function 은 어떤 state를 기준으로 agent가 얻게 되는 예상 reward에 대한 총합을 나타내는 함수        
모든 policy를 다 구현해 볼 수 없으므로 value function 을 활용해서 지금의 policy가 좋은 policy인지 안좋은 policy인지 판단

* Model :     
실제 Environment 에서의 action 을 바탕으로 model 을 구축하고 ,어떤 state와 action 이 주어졌을 때 model 은 그 결과로 reward 와 next state를 반환
