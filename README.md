# Airline Reservation System

A C++ desktop application with a Vietnamese wxWidgets interface for managing aircraft, flights, passengers, and tickets. It uses a MySQL database and includes unit tests for domain rules and validation.

![Main menu of the Vietnamese desktop application](source/img/01-menu.png)

[Ticket screen](source/img/06-ticket.png) · [Flight screen](source/img/04-flight.png) · [Full project report (Vietnamese)](docs/PROJECT-REPORT.md)

## Tech Stack

<p align="center">
  <img alt="C++23" src="https://img.shields.io/badge/C%2B%2B23-00599C?style=for-the-badge&amp;logo=cplusplus&amp;logoColor=white">
  <img alt="wxWidgets" src="https://img.shields.io/badge/wxWidgets-304A82?style=for-the-badge">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&amp;logo=mysql&amp;logoColor=white">
  <br>
  <img alt="CMake" src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&amp;logo=cmake&amp;logoColor=white">
  <img alt="Docker Compose" src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white">
  <img alt="GoogleTest" src="https://img.shields.io/badge/GoogleTest-4285F4?style=for-the-badge&amp;logo=google&amp;logoColor=white">
</p>

## Features

- Browse and manage aircraft, flight schedules, and passenger records.
- Search, issue, and delete tickets through the desktop interface.
- Validate identifiers and business rules before persistence.

~~~mermaid
flowchart LR
    W["wxWidgets desktop UI"] --> A["Application use cases"]
    A --> D["Domain entities and validation"]
    A --> R["Persistence layer"]
    R --> M["MySQL"]
~~~

## Build and run

Install a C++23 compiler, CMake, wxWidgets, MySQL Connector/C++, and Docker Compose. Use the [platform-specific setup guide](docs/PROJECT-REPORT.md#iii-hướng-dẫn-chạy-chương-trình) for library discovery and database settings.

~~~sh
cd source
docker compose up -d mysql
cmake -S . -B build
cmake --build build
./build/AirlinesManagement
~~~

With GoogleTest available, run `ctest --test-dir build --output-on-failure`. See the [schema](source/schema.sql), [Compose file](source/docker-compose.yml), and [CMake config](source/CMakeLists.txt). The screenshots above are from the project report.
