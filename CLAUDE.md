# CLAUDE.md

## What this is

Robofleet (Sikand, Zartman, Rabiee, Biswas, "Robofleet: Open Source Communication and Management for Fleets of
Autonomous Robots", IROS 2021): ROS 1 robot-to-robot and robot-to-browser communication through a central
WebSocket server. Robots run `robofleet_client`, which subscribes to configured local ROS topics, encodes each
message as a Flatbuffer (with type/topic metadata), schedules it by priority / rate limit under backpressure
(PING/PONG), and sends it to `robofleet_server`; the server authorizes each message (IP ranges, Google sign-in
emails, topic regexes) and forwards it to clients that subscribed via `/subscriptions`. `robofleet_webviz` is the
React browser client. This repository is a meta-repo: the components are git submodules.

## Layout

- `robofleet_client/` (submodule, C++11 / Qt5 WebSockets / roscpp; CMake + `Makefile`): `src/main.cpp`,
  `RosClientNode.hpp` (ROS side, `configure(SendLocalTopic<T>|ReceiveRemoteTopic<T>)`), `MessageScheduler.hpp`,
  `WsClient.hpp` / `WsServer.hpp` (normal / "direct" mode), `encode_ros.hpp` / `decode_ros.hpp`,
  `config.example.hpp` (compile-time configuration, copied to `src/config.hpp`), `test/` (gtest),
  `scripts/test_publisher.py`, `basic_status.py`. Nested submodules: `amrl_msgs` (rosbuild message package),
  `robofleet_client_lib` (generated Flatbuffers schema + scheduler; its URL is SSH `git@github.com:`),
  `googletest`.
- `robofleet_server/` (submodule, TypeScript / Node, `yarn build|start|test`): `src/index.ts`, `websocketApp.ts`,
  `subscriptions.ts`, `access.ts` (authorizer), `status.ts`, `expressApp.ts` (`/echo-ip`, `/check-auth`,
  `/robots`), `config.example.ts` -> `src/config.ts`, leveldb robot database, jest tests.
- `robofleet_webviz/` (submodule, React web visualizer, `yarn start`).
- `msg2fbs/` - Python tool generating the Flatbuffers schema (`schema.fbs`) from ROS message definitions;
  `flatbuffers` submodule.

## Build / run (upstream)

```bash
git clone --recursive https://github.com/ut-amrl/robofleet   # robofleet_client_lib needs SSH or a URL rewrite
cd robofleet_server && cp src/config.example.ts src/config.ts && yarn install && yarn start
cd robofleet_client && cp src/config.example.hpp src/config.hpp && make && ROS_NAMESPACE=ut/testbot make run
```

## Docker (replication)

- `Dockerfile` (`ros:melodic-robot`): refreshes the expired ROS apt key, installs Qt5 WebSockets and Node.js 14,
  clones `robofleet_server` and `robofleet_client` (with nested submodules, SSH URL rewritten to HTTPS) at the
  commits pinned by this superproject, builds the server with `docker/config_server.ts` (loopback full access,
  db path from `ROBOFLEET_DB_PATH`) and two client builds: `client_a` with the upstream `config.example.hpp`,
  `client_b` with `docker/config_receiver.hpp`. Make jobs limited by `MAKE_JOBS` (default 3). Runs as user
  `robofleet`. `robofleet_webviz` is not built.
- `docker/run_demo.sh` (default CMD): jest (server), gtest (client), then roscore + server + client A
  (`ROS_NAMESPACE=robotA`) + client B (`robotB`) + `docker/fleet_check.py`; logs to a `mktemp -d` dir (or
  `DEMO_OUT`); prints `[demo] RESULT:` and `[demo] OVERALL: PASS|FAIL`.
- `docker/fleet_check.py`: publishes 100 odometry / localization / status messages on robotA's local topics
  (`DEMO_MSGS`, `DEMO_RATE_HZ`=8), checks what client B republishes under `/robotB/rx/...` (count, field
  equality, latency) and sends 4 goals from robotB to robotA's `/move_base_simple/goal`.

```bash
docker build -t osrr/ut-amrl__robofleet:demo .
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void osrr/ut-amrl__robofleet:demo
```

Known upstream issue seen by the demo: `encode_ros.hpp` encodes `std_msgs/Header` stamps as
`RosTime(stamp.toSec(), stamp.toNSec())` (total nanoseconds in the uint32 `nsecs` field), so received
header stamps are shifted by up to ~4.3 s.
