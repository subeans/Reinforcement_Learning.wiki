Dynamic programming 방법에서는 transition probability 를 안다는 가정 하에 value function을 구한 것이다 .   
     
하지만 현실에서는 모든 transition probability 를 안다는 것은 거의 드문일이다. 따라서 probability를 **Estimation**을 통해서 구해야한다.  `Estimate value function from sample interaction`                 

## Monte Carlo Estimation         
: 특정 확률을 구해야하는 이벤트가 있을 경우, 해당 이벤트를 엄청 많이 돌려서 그에 대한 평균을 취하는 방법이다.                    
일단 원하는 만큼 Environment 에서 시행해보고 얻어진 데이터를 기반으로 value function 을 구하는 것이다.      

" V(s) = E [ Gt | st = s ] "   
Value function은 현재의 policy가 있을 때, 현재의 state가 s인 상태에서의 expected total reward Gt의 평균을 나타낸다.     
     
최종값과 expected total reward인 sampling average값을 비교하기 위해서는 시행하고 있는 episode가 끝난 termination상태에서 가능하기때문에 episodic task인 경우에만 Monte Carlo method를 사용할 수 있다.     


***
## Monte Carlo for Control            
Monte Carlo 에서는 state value function 이 아닌 _state-action value function_을 이용한다.              
학습을 통해서 구하고자 하는 것은 expected reward 를 최대화 할 수 있는 policy를 구하는 것인데 policy 가 현재 state 에서 어떤 action을 취해야 하는지 알려주는 역할을 한다. 결과적으로 action과 직접적으로 연관이 있기 때문에 현재 state에서의 모든 action을 비교해서 어떤 action이 좋은지 판단하는 state-action value function 을 이용하면 조금 더 유용하게 학습을 할 수 있다.         

State value function 은 " V(s) = E [ Gt | St = s ] " 이고, State-action value function 은 "V*(s) = max Q*(s,a) " 이므로      
두 식에 의해 " q(s,a) = E [ Gt | St= s, At = a ] " 관계식도 구할 수 있다. 이 식으로 인해 현재의 policy를 따라가면서 나오는 state-action 쌍을 바탕으로 expected return 을 모아서 평균을 구하겠다는 것이다.                 

Policy를 improve하는 과정을 거치지 않고 유지하기만 한다면, 새로운 정보를 얻지 않은 채로 기존 value function에 따른 action을 취하게 된다. 그렇게 되면 최적의 policy를 찾기 힘드므로 policy improvement 과정이 필요하다 .                 

기존의 Generalized Policy Iteration 과정에서 evaluation에서 state value function을 사용했다면 State-action value function을 이용해서 policy iteration을 시행한다. 이때 Policy evaluation 과정에서 Monte Carlo method 방법을 반영한 Monte Carlo Prediction을 사용하여 state-action value function 를 estimate한다.         

Optimal에 가까운 value function을 구하기 위해서는 Exploring을 해서 새로운 state에 대한 정보도 알아야 한다.    

  
**Exploration 방법**      
1. Exploring Start :          
처음만 random으로 state와 action을 고르고 그 후에는 policy를 따르는 방법이다. 하지만 이 방법은 실제 상황에서 적용하기 어려운 부분도 있기 때문에 사용하기 힘들다. ex) 교통        
 
2. E-soft policy ( E-greedy policy )  :           
E-soft policy는 stochastic (확률적인) policy중 하나로써 확률적인 개념으로 random action을 선택하는 policy를 말한다. e-soft policy에서는 기본적으로 모든 action들이 적어도 0 이 아닌 확률을 가진다는 전제조건이 있다. 확률을 따른 random action이 얼마나 취해지는지 빈도는 전형적으로 epsilon 값에 의해 정해진다.      

3. Off-policy :      
action을 선택하는 policy와는 별개로 별도의 policy를 학습시키는 방법이다. Behavior policy와 target policy 두가지가 있기때문에  behavior policy를 통해서 exploration을 많이 해볼 수 있다.  

 

