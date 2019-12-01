* Ставим gym:<br>
`pip3 install gym`

* Ставим box2d-py:  <br>
`pip3 install box2d-py`

* Клонируем репу с нужной средой (в соседнюю папку с этим проектом):<br>
`git clone https://github.com/Jeetu95/Rocket_Lander_Gym.git`

* Ставим все из склонированной папки:<br>
`cd Rocket_Lander_Gym/`<br>
`pip3 install .`

------- все --------

Код для проверки:

`import gym`<br>
`import gym.spaces`<br>
`import rocket_lander_gym`<br>

`env = gym.make('RocketLander-v0')`<br>
`env.reset()`

`PRINT_DEBUG_MSG = True`


`while True:`<br>
    `env.render()`<br>
    `action = env.action_space.sample()`<br>
    `observation,reward,done,info =env.step(action)`<br>

    `if PRINT_DEBUG_MSG:`
        `print("Action Taken  ",action)`
        `print("Observation   ",observation)`
        `print("Reward Gained ",reward)`
        `print("Info          ",info,end='\n\n')`

    `if done:`
        `print("Simulation done.")`
        `break`
`env.close()`

