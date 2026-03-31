cmake_minimum_required(VERSION 3.1)
project(app)

find_package(Boost REQUIRED COMPONENTS system)
add_executable(myserver server.cpp)

target_link_libraries(myserver Boost::system pthread)
