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
Agent 가 실제 Environment 가 어떻게 반응할지 예측하기위해 만든 것          
실제 Environment 에서의 action 을 바탕으로 model 을 구축하고 ,어떤 state와 action 이 주어졌을 때 model 은 그 결과로 reward 와 next state를 반환            

* Stochastic vs. Deterministic :              
-Stochastic 한 Environment 라는 것은 확률론적인 환경이라고 정의 할 수 있다. 특유의 무작위성이 있기 때문에 동일한 설정의 매개변수값과 초기 조건이 있어도 확률에 의해 다른 출력이 발생할 수 있다.      
-Deterministic 한 Environment 라는 것은 매개변수 값과 초기 조건에 의해 완전히 결정되어 나오는 환경 을 말한다. 
                   
* Learning Rate :                
위에서 언급한 stochastic한 환경에서 Q(s,a) = r + alpha maxQ(s,a') 식을 그대로 사용하여 학습을 하면 학습이 잘 안될 수 있다. 이 문제점을 해결하는 방법으로는 Learning Rate를 적용하는 것이다.             
기존의 Q값을 어느 정도 지키면서 새로운 학습 결과를 받아들이기 때문에 stochastic한 환경에서도 좋은 학습을 할 수 있다. Learning rate는 새로운 학습결과를 얼마나 받아들일 것인가 정하는 변수이다.          
Q(s,a) = (1-a)Q(s,a) + a [ r+ alpha maxQ(s,a') ]    
-> Q(s,a) = Q(s,a) + alpha [ r + alpha maxQ(s,a') - Q(s,a) ]                 


