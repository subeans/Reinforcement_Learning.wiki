# Fundamental ideas 
1. the K-armed Bandit Problem
2. Markov Decision Processes
3. Bellman Equations
4. Dynamic Programming

## The K-armed Bandit Problem
> tabular solution method 중 하나     

카지노에서 슬롯머신 투자를 최적화하기 위해 만들어진 알고리즘^___^  
매 시도마다 k개의 슬롯머신 중에서 하나를 선택하므로 매번 k개의 액션을 선택 할 수 있는 것    
선택된 슬롯머신은 고정된 확률분포를 통해 수치적인 보상을 반환 

   
K-armed Bandit 에서의 핵심 문제는 ``☆ exploration 과 exploitation ☆  ``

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



 

  
