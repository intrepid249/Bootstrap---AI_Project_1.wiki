Features currently implemented:

* Use of ImGui for real-time editing of some behaviour mechanics, graph settings, and other features as described in the ImGui panel

* AI Elements
  * Seek Behaviour
  * Flee Behaviour
  * Follow Path Behaviour
  * Keyboard Controlled Behaviour
  * Follow Path
  * Allows for multiple weighted behaviours to be active simultaneously
  * Currently decision management is made through a FSM 'BehaviourController' mechanic through the Agent's update logic

* Pathfinding
  * Astar algorithm implemented in the pathfinder, with the ability to switch between using Dijkstra's algorithm or Astar through the ImGui interface
  * Navmesh system yet to be implemented along with collision avoidance