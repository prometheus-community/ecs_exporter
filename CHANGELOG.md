## 0.7.1 / 2026-12-16

* [SECURITY] Pick up security fixes in Go 1.27.3, 1.27.4, and 1.27.5, including
  the eMudhra intermediate cert distrust. #205

## 0.7.0 / 2026-10-16
* [ENHANCEMENT] Add new metrics: `ecs_container_cpu_user_seconds_total`,
  `ecs_container_cpu_kernel_seconds_total`, `ecs_task_clock_error_bound_seconds`,
  `ecs_task_clock_reference_timestamp_seconds`, `ecs_task_clock_synchronized` #191 #194

## 0.6.0 / 2026-10-02

* [ENHANCEMENT] Make ecs_exporter embeddable as per [the
  convention](https://github.com/prometheus/prometheus-opentelemetry-collector/blob/main/docs/embeddable-exporters.md).

## 0.5.0 / 2026-09-30

* [ENHANCEMENT] Add container memory metrics and support cgroups v2 #175, #179
* [ENHANCEMENT] Add support for ECS Managed Instances #181
* [BUGFIX] Return HTTP 500 from /metrics when ECS API requests fail #111

## 0.4.0 / 2025-03-19

Breaking Changes:

Many metric names, labels, and semantics have changed to improve correctness.
See the [README](./README.md#example-output) for current /metrics output.

* [CHANGE] Overhaul all metrics. #81
* [ENHANCEMENT] Add a counter for container restarts #87
* [ENHANCEMENT] Add a flag to disable standard client_golang exporter metrics
  #82

## 0.3.0 / 2024-10-13

* [CHANGE] Use upstream ecs-agent types for deserializing API responses #75
* [CHANGE] Update exporter boilerplate #77
* [ENHANCEMENT] Add additional metrics #53

## 0.2.1 / 2023-01-24

* [BUGFIX] Fix cpu and memory stats #49

## 0.2.0 / 2022-08-02

* [BUGFIX] Fix CPU usage metrics #37

## 0.1.1 / 2022-02-03

* [FEATURE] Expose memory cache metric #25
* [ENHANCEMENT] Allow ecsmetadata to work outside of ECS #18

## 0.1.0 / 2021-09-21

* [FEATURE] Initial release.
