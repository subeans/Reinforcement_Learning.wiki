## Value Functions                  

1. Value function   ( state-value function )  
Value function은 어떠한 policy를 따를 때 현재 state에서부터 얻을 수 있는 누적 보상의 기댓값을 나타낸다.           
이 값을 통해 우리가 속해있는 상태 state가 얼마나 좋은 상태인것인지 알 수 있다. 
      

2. Q-value function ( State-action function )                      
Q-value function는 policy , action , state 가 주어졌을 때 받을 수 있는 누적보상의 기댓값을 나타낸다.            
현재 state에서 어떤 행동을 취하는 것이 좋을지 Q-value function 을 통해 정의할 수 있다.           

**[ Optimal value function ]**    
     
: 최대의 reward를 갖는 value function        
V*(s) = 어떤 policy를 따를 때 max V(s)              
Q*(s,a) = 어떤 policy를 따를 때 max Q(s,a)  

Q-value function 을 최대로하는 action만 취하겠다는 의미로 Q*(s,a)를 찾게 되면 optimal policy를 구할 수 있게 된다.      
     
어떻게 최적의 policy를 구할 수 있을까?         
_Bellman equation을 이용해 반복적인 update를 통해 구할 수 있다._  

## Bellman equation 

Q-value function 의 식에는 Bellman equation 이 적용이 되어있다. 
           
> r + gamma Q*(s',a')                               

현재 (s,a) 쌍에서 받을 수 있는 보상 r 과 optimal policy를 따르며 episode가 종료될 때까지 받을 수 있는 총 보상을 더한 값이다. optimal policy를 따르고 있기 때문에 현재 state에서 할 수 있는 최상의 행동이 무엇인지 판단하고 그 행동을 취할 수 있다. 
              
Bellman equation은 현재 상태와 다음 상태의 관계를 나타내는 방정식으로 value-function 에 대한 방정식이다.       

1. Bellman expectation equation :                    
특정 정책일때의 가치함수를 업데이트하기위해 현재의 가치함수와 다음의 가치함수의 관계를 정의한 방정식이다.        
모든 상태에 대한 가치함수를 반복적으로 업데이트 하다보면 현재 정책에 대한 수렴하는 하나의 가치함수가 나온다. (수렴하는 가치함수를 찾는것이 강화학습의 목표는 아니다. )
       
2. Bellman optimal equation :         
강화학습에서 우리가 추구하고자 하는 목표는  최대의 reward를 얻는 policy를 찾는 것이다. optimal이라는 말이 덧붙여진 단어라면 어떤 목적을 달성된 상태라고 생각할 수 있다. 그래서 강화학습의 목표에 따라 찾아진 policy를  optimal policy라고 한다.        
이러한 optimal policy를 따르는 Bellman Equation이 Bellman Optimal Equation이다.       


**Bellman equation을 이용한다는 것은 주어진 Environment를 알고 있다는 전제**