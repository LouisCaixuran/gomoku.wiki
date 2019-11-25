Welcome to the gomoku wiki!

# 项目介绍
本项目包括gomoku和gomoku-ui两个项目：
* gomoku：命令行方式运行的五子棋项目，提供了一套简单模仿alphozero算法的五子棋自训练框架；
该项目的文档和代码库：https://github.com/LouisCaixuran/gomoku
* gomoku-ui：web方式运行的五子棋项目，其实现基于django框架, 走棋算法来自gomoku项目提供的算法或者训练的模型；
 该项目的文档和代码库:https://github.com/LouisCaixuran/gomoku-ui

# 项目安装
## gomoku安装

1. on ubuntu/debian, first download gomoku
   
    sudo git clone https://github.com/LouisCaixuran/gomoku.git

2. install numpy

    sudo apt-get python3-pip
    sudo pip3 install numpy 

3. install gomoku

    sudo cd gomoku 
    sudo python3 setup.py install

