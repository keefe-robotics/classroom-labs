# Classroom Labs

Public code and experiments for classroom robotics lessons. The current projects are VEX AIM Blocks programs that use AI Vision to track another AIM robot. The VEX AIM projects are in [`VEX_AIM/`](VEX_AIM/).

## Files

### [`VEX_AIM/TrackRobot_1.aimblocks`](VEX_AIM/TrackRobot_1.aimblocks)

A threshold-based tracking exercise. It detects an AIM robot and compares its camera bearing and apparent height with target values. The program uses directional turn and drive commands to correct left/right alignment and distance, then stops when the target is within the set bands. Its starting targets are 0° bearing with a ±4° threshold and 150 px height with a ±5 px threshold. Use this version to introduce feedback, measurement error, and the back-and-forth motion that can occur with fixed-speed corrections.

### [`VEX_AIM/TrackRobot_2.aimblocks`](VEX_AIM/TrackRobot_2.aimblocks)

A follow-on tracking exercise that scales move and turn velocity with the size of the measured error—a simple proportional (P) controller, not a full PID controller. The project starts with `Kp_distance = 0.4` and `Kp_bearing = 1.5`, applies a 1% minimum to its calculated speeds, and checks for an AIM robot in each AI Vision cycle. Its starting targets are 0° bearing with a ±8° threshold and 150 px height with a ±5 px threshold. The gains and thresholds are experiment settings; tune them on the actual robot and field.

### [`VEX_AIM/TrackRobot_3.aimblocks`](VEX_AIM/TrackRobot_3.aimblocks)

A PID version of the AIM robot tracking exercise. It uses the same 150 px apparent-height and 0° bearing targets as version 2. Proportional terms correct the current error; integral terms accumulate persistent error; derivative terms respond to how quickly the error changes, which can help when the tracked robot moves. The project measures actual loop time with the AIM timer, clears the integrals and derivative history after losing the target, and limits drive speed to 35% and turn speed to 40%.

The initial gains are `Kp_distance = 0.4`, `Ki_distance = 0`, `Kd_distance = 0.02`, `Kp_bearing = 1.5`, `Ki_bearing = 0`, and `Kd_bearing = 0.08`. The derivative gains are starting points for a moving target, not tuned values. Leave `Ki` at zero until the P and D response is satisfactory, then add a small integral gain only if there is a persistent offset. The code caps the integral accumulators to limit windup. Watch for noisy vision readings that make the derivative response twitchy; lower `Kd` if needed.

### [`README.md`](README.md)

This file: a guide to the repository contents and the purpose of each classroom project.

### [`LICENSE`](LICENSE)

The repository's GNU General Public License, version 3. Read it for the terms covering copying and reuse.

## Using the AIM Blocks projects

Open an `.aimblocks` file in VEXcode AIM, place an AIM robot where the tracking robot can see it, and keep the surrounding area clear during motion tests. Start with conservative movement settings and observe the reported AI Vision measurements before increasing speed.