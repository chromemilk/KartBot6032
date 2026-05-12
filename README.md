# KartBot6032


Overview
KartBot transforms a standard FRC AM14U KitBot (Tank Drive) into a go-cart. Due to saftey concerns, this will integate a dual LiDAR automous braking and obstacle avoidance saftey module.

The Drive System
Chassis: Standard FRC KitBot frame with a 6-wheel drop-center tank drive for high traction and zero-turn maneuverability.

Gearing: Optimized for a sustainable 7–9 mph (approx. 11–13 fps) to balance transport efficiency with passenger safety.

Control: Utilizing a roboRIO and brushless motors (NEO/Kraken) for high-torque startups under heavy passenger loads.

To prevent impacts, the bot is equipped with two Time-of-Flight (ToF) LiDAR sensors mounted at the leading edge.

Zone-Based Speed Governing: The system uses a "layered" safety approach:

Green Zone (> 2m): Full pilot control; maximum speed allowed.

Yellow Zone (1m – 2m): The software automatically clamps the motor output to 30%, forcing the vehicle into a "Safe-Approach" mode.

Red Zone (< 0.5m): Active Braking. The roboRIO overrides pilot input to execute an immediate stop before impact.

Differential Obstacle Detection: By using two sensors, the bot can distinguish between a head-on collision (both sensors triggered) and a "near-miss" corner clip, allowing for intelligent steering assistance.
