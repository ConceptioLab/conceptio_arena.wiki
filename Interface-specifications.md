### Message definitions
Full list [here](https://github.com/ConceptioLab/conceptio_interfaces/tree/main/msg)


#### conceptio/arena/entities
- Type: conceptio_interfaces/ArenaEntities

MQTT topic that periodically shares the updated list of arena entities. ROS2 remote entities need this information in order to set up new bridge mappings. 


#### ROOT/heartbeat
- Type: conceptio_interfaces/ArenaHeartbeat

Mandatory message that periodically sends information about an arena entity.

#### ROOT/data/kinematics
- Type: conceptio_interfaces/ArenaKinematics

Message that updates a given entity position and rotation (x, y, z, yaw, pitch, roll). 

### Service definitions

