Welcome to the gomoku wiki!

# 项目背景
   Deepmind公司研发的AlphaGo战胜人类以后,激发了社区对AI的热情；该团队后续又研发了自主强化学习的AI系统AlphaZero,其能力更强。
AlphaZero 可以轻松战胜其上一代AlphaGo; 整个团队的技术方案在网上已经公开：

* [《Mastering the game of Go with deep neural networks and tree search》]( https://www.researchgate.net/publication/292074166_Mastering_the_game_of_Go_with_deep_neural_networks_and_tree_search)

* 中文译文:[《用深度神经网络和树搜索征服围棋》](https://blog.csdn.net/u013390476/article/details/50925347)

本项目是一个学习项目，尝试在有限的可获得计算资源(如2核4G)情况下，通过简化的AlphaZero的方案，模拟一个简单的通过自主强化学习的AI五子棋系统。本项目在学习中，参考了以下文档和项目代码实现，在此感谢：
1. [《Introduction to Monte Carlo Tree Search 》Jeff Bradberry](http://jeffbradberry.com/posts/2015/09/intro-to-monte-carlo-tree-search/?from=singlemessage)
2. [《Deep Learning from Scratch》/《深度学习入门》oreilly](https://github.com/oreilly-japan/deep-learning-from-scratch)
3. [《An implementation of the AlphaZero algorithm for Gomoku》song junxiao](https://github.com/junxiaosong/AlphaZero_Gomoku)
4. [《AlphaGo Zero强化学习原理》刘建平](https://www.cnblogs.com/pinard/p/10609228.html)

# 项目简介：
本项目包括gomoku和gomoku-ui两个相对独立的子项目：
* gomoku：命令行方式运行的五子棋项目，提供了一套简单模仿alphozero算法的五子棋自训练框架，可自动化测试每个算法的棋力；
该项目的文档和代码库：https://github.com/LouisCaixuran/gomoku

* gomoku-ui：通过web方式运行的五子棋项目，其实现基于django框架, 走棋算法来自gomoku项目提供的算法或者AI训练的模型；
 该项目的文档和代码库:https://github.com/LouisCaixuran/gomoku-ui

# 学习内容
 1. [蒙特卡罗搜索(MCTS)](https://github.com/LouisCaixuran/gomoku/wiki/MCTS)
 2. [卷积神经网络](https://github.com/LouisCaixuran/gomoku/wiki/CNN)
 3. [Alphozero原理](https://github.com/LouisCaixuran/gomoku/wiki/AlphaZero)
 4. [程序设计框架](https://github.com/LouisCaixuran/gomoku/wiki/Gomoku)
