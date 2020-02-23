# Fundamental ideas 
1. the K-armed Bandit Problem
2. Markov Decision Processes
3. Bellman Equations
4. Dynamic Programming

## The K-armed Bandit Problem
(tabular solution method 중 하나)     
                 
_decision making under uncertainty & maximize the immediate rewards_                
카지노에서 슬롯머신 투자를 최적화하기 위해 만들어진 알고리즘                   
         
매 시도마다 k개의 슬롯머신 중에서 ' 하나를 선택 ' 하므로 매번 k개의 액션을 선택 할 수 있는 것이다.        
슬롯머신의 환경에 대해서는 알지 못하므로 알 수 없는 환경에 대한 action 선택한다.      
선택된 슬롯머신은 고정된 확률분포를 통해 수치적인 보상을 반환하는데  ** Action-values** 을 사용해서 한다.           
    
**[ Action-Values ]**     
 = the value of an action is the expected reward when that action is taken      
"   q*(a) = E [ Rt | At = a ]     " 
     
* Estimate action value using the _sample-average method_    
Qt(a) = sum of rewards when a taken prior to t / number of times a taken prior to t      
**>> Intuitive**       
Greedy-action : the action with the highest value estimate     
a = argmax Q(a)  

* Incremental update Rule     
기존의 action-value Function 은 episode가 끝날때까지 얻은 모든 reward를 기억하고 더해줘야하는 부분을 식을 변환시켜 두 시점에서의 Q만 알면 되도록 변경한다.      
"    Qn+1 = Qn + 1/n ( Rn - Qn )   "     
New_Estimate = Old_Estimate + stepSize [ Target - Old_Estimate ]      
Target = new reward       
Target - Old_Estimate = Error      
   
* Decaying past rewards   : " non-stationary bandit problem 을 해결하는 방법 "                 
Qn+1 = Qn + alpha ( Rn - Qn ) 의 식을 변경 시켜           
Qn+1 = alph Rn + ( 1 - alpha )alpha Rn-1 + ( 1 - alpha )^2 alpha Rn-2 + ..... + ( 1 - alpha )^n Q1 의 식이 되고       
다음과 같은 식은 Rn과 Rn-1 이 되어가면서 reward값이 decaying되어가는 과정을 확인 가능하다. 
Qn+1 은 Q1 의 값과 모든 rewards를 관찰하면 알 수 있다.//
   

K-armed Bandit 에서의 핵심 문제는 **``☆ exploration 과 exploitation ☆  ``**

* algorithm 1 : Greedy     
얻은 보상의 합 / 전체 슬롯머신 시도 횟수     
기대 보상을 최대로 만들어주는 슬롯 머신을 선택한다.    
<-> exploration 이 부족하다


* algorithm 2 : e-greedy      
epsilon ( 하이퍼파라미터 ) 의 확률일 경우 exploration, 1-e 의 확률에선 exploitation 을 한다.     
<-> 꼭 랜덤으로 exploration을 해야하나?    


* algorithm 3 : UCB ( Upper-Confidence-Bound )    
 argmax Qt(a) + Pi        
Pi == 해당 슬롯머신이 최적의 슬롯머신이 될 수 있는 가능성 or 불확실성    
(랜덤으로 exploration을 하는 것이 아닌 시간 t마다 과거의 관측결과를 토대로 exploration)     
 추가되는 식에 있는 변수 c 는 탐험의 정도를 조절 할 수 있는 파라미터 , Nt(a) 는 해당 슬롯 머신을 선택했던 횟수 , t 는 모든 슬롯머신을 선택한 횟수


> the K-armed bandit 에서 Reinforcement Learning에 적용된 Fundamental Ideas 는 **actions, rewards, value-function** 이다 //

 
***

## Markov Decision Processes      
( tabular solution method 중 하나 )         

<-> k-armed bandit method는 " different situations call for different responses " 이 안되기 때문에 실제상황에 적용할 수 없다.            

Markov Decision Process 방법은                 
" 각각 다른 상황에서 다른 선택을 해야하는 실제 상황 " 과 " 우리가 선택한 행동이 미래에 받는 보상과 연관 "되어 있다는 것을 적용시킨 방법이다.  ( 최대한 real-world 와 비슷하도록 )          

**[ Agent-Environment Interface ]**       
St -> At -> Rt+1 -> St+1      
action 은 immediate rewards 에 영향을 주면서 future state 와 future rewards에도 영향을 준다.   

k-armed bandit 과정은 stochastic하기 때문에 probabilities 라는 단어를 사용했지만,
MDP는 agent가 한 state에서 action을 취하면 next state 과 reward에 대한 많은 경우의 수가 있고 이것을 transition dynamics function 으로 나타낸다.      

Transition dynamics Function 을 통해 현재 state에서의 action이 미래의 state와 reward에 영향을 준다는 것을 알 수 있다. 현재 state로 미래 state를 예측하는 것이 중요하지 이전의 state를 기억한다고 해서 미래에 받을 future reward를 최적화 시킨다고 할 수 없다.     
>" Future state and reward only depends on the current state and action.  The present state is sufficient and remembering earlier states would not improve predictions about future. "                          

MDP는 순차적 의사 결정을 위한 일반적인 프레임 워크를 제공하며 dynamics of MDP는 확률 분포에 의해 정의된다.        
이때 확률분포에 사용되는 state는 현재의 state과 그 다음 state 두개이다. ( 이전의 상태들을 기억하지 않아도 된다 memoryless )                 

**[ The Goal of Reinforcement Learning ]**                    
Long-term goals : short-term rewards 가 좋다고 해서 long-term rewards 가 좋다고 확신할 수 없다.   
       
"   Maximizing Expected reward (total future rewards)   "      
Gt = Rt+1 + Rt+2 + ... ( the sum of rewards obtained after time step t )                  
같은 state에서 시작하더라도 action에 따라서 expected return Gt가 달라지기때문에 Gt 는 dynamics of the MDP가 stochastic 하고 Gt는 결과적으로 random variable 이다.       

Maximizing Total future reward를 정의하기위해서는 rewards의 합이 유한해야한다. "sum of rewards must be finite"              
sum of rewards가 finite하다는 것은 final step, 즉 terminal state가 존재한다는 의미이다.              

**[ Episodic vs. Continuing task ]**              
 * Episodic task :      
Each episode begins independently how the previous one ended, at termination the agent reset to a start state.               
상호작용 과정이 episode들로 나누어지며 모든 episode 는 terminal state가 존재한다.               
모든 episode들은 이전의 episode와는 관련없이 독립적이다.          
Gt = Rt+1 + Rt+2 +..... R(T) ( the sum of rewards until termination )        
  
* Continuing task:         
Continuing task 는 독립적인 episodes로 나누어지지 않고 terminal state 없이 상호작용이 계속 일어난다.      
Gt = Rt+1 + Rt+2 +.... ( summing over an infinite sequence )        
expected return이 finite하도록 변경해야하는데 그때 사용하는 방법이 **" Discounting "**           
Gt = Rt+1 + Gamma Rt+2 + Gamma^2 Rt+3 + ....       
Recursive equation -> Gt = Rt+1 + Gamma Gt+1
즉각적인 보상이 미래에 받는 보상보다 더 크게 반영이 되도록 만든 식 // 이렇게하면 expected reward가 발산하지 않고 수렴하게 된다.           
Discounting Gamma 값이 0 에 가까울 수록 immediate reward에 대한 가중치를 높게 둔다는 것이고 ( short-sighted ) 1에 가까워질수록 future reward도 중요하게 생각한다는 것이다. ( far-sighted )  
 
>Markov Decision Process 에서 Reinforcement Learning이 된 Fundamental idea는 Markov property 를 통해 현재 state와 이전 state 두가지로 future reward를 최대화 하는 방법에 적용한 것        
***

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


***

## Dynamic programming         
          
Dynamic 이라는 것은 연속적으로 발생되는 문제들을 푸는 것을 말하고 //  Programming은 optimizing을 해서 문제를 풀어나가는 것이다.

문제를 풀어나가는 과정은                
1. 하나의 문제를 두 개 이상의 하위문제로 쪼개서 각각을 최적화시켜 원래의 문제도 최적화 시키는 방법            
2. 하위문제가 여러번 반복적으로 나타나기 때문에 하나의 하위 문제를 해결하고 그 결과를 저장했다가 다시 사용          

이다.                   

Bellman equation에서 각 step별로 연산하는 과정에서 dynamic programming 의 과정 1 을 확인할 수 있고              
Value function 에서는 value function이 저장되었다가 다시 연산할 때 쓰이기때문에 과정 2 를 확인하여 dynamic programming이 활용되는 것을 알 수 있다.     

위에서 말한 programming 과정은 모든 상황, Environment를 알고 있다는 가정하에 진행되는 것이다.
  
