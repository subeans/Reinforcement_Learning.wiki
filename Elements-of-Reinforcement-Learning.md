# Reinforcement Learning
``꼭 기억해야할 단어들``  
      
* Environment, action , reward   :      
정의된 주체 agent 가 주어진 환경 Environment 의 현재상태 state 에서 action 을 취하고 이때 환경의 상태가 변하면서 agent는 reward를 받게 되고 이러한 상호작용으로 받는 reward를 기반으로 최종적으로 얻는 reward가 최대가 되는 방향으로 학습하는 것이 강화학습의 목표이다.       
관찰-행동-보상 == ' experience ' 

* Policy :      
현재의 상태 state에 대해 어떤 action 을 결정해주는 역할이다.  
policy는 현재의 state에의해서만 결정되며 다른 요소와는 관계가 없다.           
`Policy is a distribution over actions for each possible state `            
1. Deterministic Policy : pi(s) = a 
2. Stochastic Policy : pi( a|s )  //  확률로 나타내는 방법으로 한가지 행동으로 정해져있는 policy가 아니라 확률에 따라 action을 선택하는 policy를 말한다. 각 state마다 확률이 모두 같지 않고 state마다 정해지는 확률은 다 다르다. 

* Value Function :    
value function 은 어떤 state를 기준으로 agent가 얻게 되는 예상 reward에 대한 총합을 나타내는 함수이다.           
`Predict rewards into the future`      
1. Value function   ( state-value function )  
Value function은 어떠한 policy를 따를 때 현재 state에서부터 얻을 수 있는 누적 보상의 기댓값을 나타낸다.     
이 값을 통해 우리가 속해있는 상태 state가 얼마나 좋은 상태인지 알 수 있다.    
`State-value function represent the expected return from a given state under a specific policy`            


2. Q-value function ( State-action function )                      
Q-value function는 policy , action , state 가 주어졌을 때 받을 수 있는 누적보상의 기댓값을 나타낸다.            
현재 state에서 어떤 행동을 취하는 것이 좋을지 Q-value function 을 통해 정의할 수 있다.   

        
3. Optimal value function        
: 최대의 reward를 갖는 value function        
V*(s) = 어떤 policy를 따를 때 max V(s)              
Q*(s,a) = 어떤 policy를 따를 때 max Q(s,a)       
Q-value function 을 최대로하는 action만 취하겠다는 의미로 Q*(s,a)를 찾게 되면 optimal policy를 구할 수 있게 된다.                
모든 policy를 다 구현해 볼 수 없으므로 value function 을 활용해서 지금의 policy가 좋은 policy인지 안좋은 policy인지 판단한다.     
Reinforcement Learning에는 "state-value function" 과 "state-action value function" 두가지의 value function 이 존재한다.     
policy와 value function은 밀접한 관계를 가지고 있다 .

* Model :          
Agent 가 실제 Environment 가 어떻게 반응할지 예측하기위해 만든 것이다.                     
실제 Environment 에서의 action 을 바탕으로 model 을 구축하고 ,어떤 state와 action 이 주어졌을 때 model 은 그 결과로 reward 와 next state를 반환한다.                       

* Stochastic vs. Deterministic :              
-Stochastic 한 Environment 라는 것은 확률론적인 환경이라고 정의 할 수 있다. 특유의 무작위성이 있기 때문에 동일한 설정의 매개변수값과 초기 조건이 있어도 확률에 의해 다른 출력이 발생할 수 있다.      
-Deterministic 한 Environment 라는 것은 매개변수 값과 초기 조건에 의해 완전히 결정되어 나오는 환경 을 말한다. 
                   
* Learning Rate :                
위에서 언급한 stochastic한 환경에서 Q(s,a) = r + alpha maxQ(s,a') 식을 그대로 사용하여 학습을 하면 학습이 잘 안될 수 있다. 이 문제점을 해결하는 방법으로는 Learning Rate를 적용하는 것이다.             
기존의 Q값을 어느 정도 지키면서 새로운 학습 결과를 받아들이기 때문에 stochastic한 환경에서도 좋은 학습을 할 수 있다. Learning rate는 새로운 학습결과를 얼마나 받아들일 것인가 정하는 변수이다.          
Q(s,a) = (1-a)Q(s,a) + a [ r+ alpha maxQ(s,a') ]    
-> Q(s,a) = Q(s,a) + alpha [ r + alpha maxQ(s,a') - Q(s,a) ]          

* On-policy vs. Off-policy :          
on-policy는 action을 선택하는 policy를 직접 evaluate 하고 , improve 시키는 방식을 말하며 Off-policy는 action을 선택하는 policy와는 별개로 별도의 policy를 학습시키는 방식이다.      
이렇게 Off-policy에서는 직접 수행하는 policy와 학습시키는 policy 를 구분짓기위해서 behavior policy 와 target policy가 존재한다.            

* Behavior policy & Target policy :            
-Target policy : 궁극적으로 학습할 policy , 학습을 끝내고 실제로 적용할때 반영할 policy를 말한다. target policy를 통해서 각 state에 대한 value를 학습하게 되고, 궁극적으로 지향하는 optimal policy가 target policy에 포함된다.      

-Behavior policy : action 을 선택하는 policy를 나타낸다. action을 선택하는 policy로 적용되기때문에 현재 수행하는 policy의 좋고 나쁜 여부를 확인할 수 없으며 exploration 이 포함된 policy가 behavior policy 에 적용이 되어있는 것이다. Behavior policy가 exploration을 하는 와중에 optimal policy를 찾을 가능성이 존재한다.    

* Importance Sampling :         
앞서 말한 off-policy에서 실행하고 적용되는 policy가 두개가 있기 때문에 behavior policy와 target policy이 같은 상황에서 이루어진다는 것을 가정해야 적용할 수 있다. Monte Carlo method는 sampling data를 통한 방법을 활용하는데 sampling한 data의 경향(상황)이 같은 것을 보장해야 Estimation을 올바르게 할 수 있다. 다른 환경에서 sampling한 데이터를 환경에 맞게끔 보정하는 방법을 사용해 estimate를 하는 것이 Importance Sampling방법이다.       

* Trajectory :    
Termination될 때까지 수행한 state와 action의 나열              
           


