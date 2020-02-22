# Fundamental ideas 
1. the K-armed Bandit Problem
2. Markov Decision Processes
3. Bellman Equations
4. Dynamic Programming

## The K-armed Bandit Problem
(tabular solution method 중 하나)     

카지노에서 슬롯머신 투자를 최적화하기 위해 만들어진 알고리즘 >>>> decision making under uncertainty       
         
매 시도마다 k개의 슬롯머신 중에서 ' 하나를 선택 ' 하므로 매번 k개의 액션을 선택 할 수 있는 것        
슬롯머신의 환경에 대해서는 알지 못하므로 알 수 없는 환경에 대한 action 선택      
선택된 슬롯머신은 고정된 확률분포를 통해 수치적인 보상을 반환  **using Action-values**     
    
**[ Action-Values ]**     
 = the value of an action is the expected reward when that action is taken      
"   q*(a) = E [ Rt | At = a ]     " 
     
* Estimate action value using the _sample-average method_    
Qt(a) = sum of rewards when a taken prior to t / number of times a taken prior to t      
**>> Intuitive**       
Greedy-action : the action with the highest value estimate     
a = argmax Q(a)  

* Incremental update Rule     
기존의 action-value Function 은 episode가 끝날때까지 얻은 모든 reward를 기억하고 더해줘야하는 부분을 식을 변환시켜 두 시점에서의 Q만 알면 되도록 변경      
"    Qn+1 = Qn + 1/n ( Rn - Qn )   "     
New_Estimate = Old_Estimate + stepSize [ Target - Old_Estimate ]      
Target = new reward       
Target - Old_Estimate = Error      
   
* Decaying past rewards   : " non-stationary bandit problem 을 해결하는 방법 "                 
Qn+1 = Qn + alpha ( Rn - Qn ) 의 식을 변경 시켜           
Qn+1 = alph Rn + ( 1 - alpha )alpha Rn-1 + ( 1 - alpha )^2 alpha Rn-2 + ..... + ( 1 - alpha )^n Q1 의 식이 되고       
다음과 같은 식은 Rn과 Rn-1 이 되어가면서 reward값이 decaying되어가는 과정을 확인 가능
Qn+1 은 Q1 의 값과 모든 rewards를 관찰하면 알 수 있다는 것을 확인//
   

K-armed Bandit 에서의 핵심 문제는 **``☆ exploration 과 exploitation ☆  ``**

* algorithm 1 : Greedy     
얻은 보상의 합 / 전체 슬롯머신 시도 횟수     
기대 보상을 최대로 만들어주는 슬롯 머신을 선택    
<-> exploration 이 부족하다


* algorithm 2 : e-greedy      
epsilon ( 하이퍼파라미터 ) 의 확률일 경우 exploration, 1-e 의 확률에선 exploitation     
<-> 꼭 랜덤으로 exploration을 해야하나?    


* algorithm 3 : UCB ( Upper-Confidence-Bound )    
 argmax Qt(a) + Pi        
Pi == 해당 슬롯머신이 최적의 슬롯머신이 될 수 있는 가능성 or 불확실성    
(랜덤으로 exploration을 하는 것이 아닌 시간 t마다 과거의 관측결과를 토대로 exploration)     
 추가되는 식에 있는 변수 c 는 탐험의 정도를 조절 할 수 있는 파라미터 , Nt(a) 는 해당 슬롯 머신을 선택했던 횟수 , t 는 모든 슬롯머신을 선택한 횟수
![](![캡처](https://user-images.githubusercontent.com/39542978/75041691-720c6f80-5500-11ea-8963-11a6aeb0794f.JPG))


> the K-armed bandit 에서 Reinforcement Learning에 적용된 Fundamental Ideas 는 **actions, rewards, value-function** //

 
***


  
