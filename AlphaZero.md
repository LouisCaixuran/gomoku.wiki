# 整体设计框架
```
     policy_net/value_net    ----->        mcts   
            ^                               |
            |                               | 
            |                               v 
          train             <-----     self-play 
```
* 走棋网络（policy_net），给定当前局面，预测/采样下一步的走棋;
* 估值网络（value_net），给定当前局面，估计是白胜还是黑胜。
* 蒙特卡罗树搜索（Monte Carlo Tree Search，MCTS)，把以上二部分连起来，形成一个完整的系统。
* 强化学习(self-play + train)：通过自我对弈进行神经网络的训练


## 模块说明

### policy_net/value_net

* 神经网络结构：
```     
policy_net: input ---> (conv-relu ... conv-relu)  ---> affine ---> affine ---> softmax
value_net : input ---> (conv-relu ... conv-relu)  ---> affine ---> affine ---> tanh
```
   * policy_net :策略网络
      * 网络示意     
        `current_state --->  policy_net  --->  action-probs`
      * 输入:棋盘当前状态current_state
      * 输出：action_porbs当前局面下，每个可选位置选择的概率

   * value_net:价值网络
      * 网络示意 
       `current_state --->  value_net   --->   action-value`
      * 输入:棋盘当前状态current_state
      * 输出：action_value 当前局面的评估价值
* 对外接口
   * policy_value_fn(board): 输入当前状态，返回action_probs,action_value，对输出进行过滤，只允许在可以action的位置有probs，
模拟下棋使用
   * train_step(state_batch, probs_batch, value_batch,lr) ：输入数据，对网络进行单步训练
   * save_model(model_file) 保存模型文件
   * policy_value(board): 输入当前状态，返回action_probs,action_value，此处对输出没有过滤，网络评估使用

### mcts_alphazero player   
模仿alphazero进行改造的MCTS算法； 属于player类型
* 对外接口
   * get_action(board) :根据board信息 获取action 
   * 

### self-play
自学习模块，输出自学习的数据，训练网络示意
* 流程

* 对外接口：
   * get_self_play_data(player): 给train提供，输入:player, 输出：模型训练用的数据 
  
### train
* 流程
```
   准备数据 --->  训练模型  -----> 评估模型
```    
* 对外接口
   * run() :启动训练