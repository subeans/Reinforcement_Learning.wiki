using dynamic programming        

## Policy Iteration        
Policy Evaluation 과 Policy Improvement 를 반복하면서 현재의 Policy 를 최대한 optimal policy에 가깝게 update하는 방법을 말한다.             

### Policy Evaluation     
현재의 policy 와 초기의 value function을 사용해서 처음에는 policy 를 따라 action을 취하고 그에 따라 value function을 update하는 과정을 policy evaluation이라고 한다 .           

### Policy Improvement        
update 된 value function들 중에서 가장 좋은 value를 도출하는 action을 _deterministic_하게 취하는 policy가 있으면 기존의 policy를 새로운 policy로 update하는 과정을 policy improvement 라고 한다.          

Policy Evaluation 과정을 통해서 value function을 update한 후 Improvement과정을 거쳐 policy를 update하고       
update된 policy로 다시 evaluation을 해서 새로운 value function을 새로 update하고 Improvement과정을 또 거쳐 policy update를 해서 결론적으로 E-I-E-I-E-I... 과정을 optimal policy가 될 때 까지 반복한다.        

 
이론적으로 value function은 specific한 policy를 통해 모든 state를 탐색해야 가능하지만 현재 value function을 바탕으로 greedy한 action을 취하는 policy로 improve하여도 결국에는 optimal policy를 찾을 수 있다.          
( dynamic programming 에서 substructure의 optimal을 구하고 전체 structure에 적용하는 것 처럼 )  
이것을 **Generalized Policy Iteration GPI** 라고 한다.     
        
        
 ## Value Iteration       
모든 value function 을 update하는 것이 아니라 한 step에서 value function을 update한 후, 그 value function으로 policy를 improve시킨다 .       
Value Iteration 에서는 specific policy에 따르지 않고 현재의 value function만 있으면 직접적으로 update할 수 있다.      
Value iteration과정에서는 value function update할 때 max값으로 직접적으로 바로 update한다는 것이 policy iteration에서의 value function update와 다른점이다.         


value function을 직접적으로 바로바로 update를 한 후 한번의 policy improvement과정으로 optimal policy를 만들게 된다. 