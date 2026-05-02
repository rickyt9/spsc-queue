cmake_minimum_required(VERSION 3.23)
project(SPSCLockFreeQueue)

add_executable(main.tsk)
target_sources(main.tsk PRIVATE
  main.cpp
)
