1] The original AgentLayer method:
```https://github.com/Farama-Foundation/PettingZoo/blob/master/pettingzoo/sisl/pursuit/utils/agent_layer.py```

```
    def get_state_matrix(self):
        """Returns a matrix representing the positions of all allies.

        Example: matrix contains the number of allies at give (x,y) position
        0 0 0 1 0 0 0
        0 2 0 2 0 0 0
        0 0 0 0 0 0 1
        1 0 0 0 0 0 5
        """
        gs = self.global_state
        gs.fill(0)
        for ally in self.allies:
            x, y = ally.current_position()
            gs[x, y] += 1
        return gs
```
iterates over all elements while in a single step only two elements change in case of a move an only one in case of a removal or addition of an agent. Therefore this method is replaced inline by:
```self.model_state[agent_type_nr,agent_instance.position[0],agent_instance.position[1]] -= 1 # removal from cell```
and
```self.model_state[agent_type_nr,agent_instance.position[0],agent_instance.position[1]] += 1 # addition to cell```

Compared to the original operation this reduces clock-time by around 50%, per move/addition/removal. [v37_4]





