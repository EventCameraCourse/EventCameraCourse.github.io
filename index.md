---
layout: default
title: Event Sensor Course
---
<div class="headline">
  <a href="{{ site.baseurl | prepend: site.url }}/" class="no-underline headline-left">
    Event Sensor Course
  </a>

  <span  style="display:inline; " class= "headline-right">
  <a href="index_ja.html">🇯🇵</a>  
  </span>

</div>


<div style="text-align: center;">
<img src="https://www.e3computing.org/assets/images/2026_first-dvs.gif" width="50%" alt="image">
</div>

## Overview

This course introduces the fundamentals of event cameras through hands-on experiments and
self-directed projects. Students will learn how event cameras differ from conventional frame-
based cameras and explore their unique capabilities in high-speed and low-latency vision
applications. The course emphasizes experimentation and creative problem-solving rather than
lectures.



## Important Links

- Github: [https://github.com/orgs/EventSensorCourse/](https://github.com/orgs/EventSensorCourse/)
- UoA Course Catalog: [https://u-aizu.ac.jp/en/curriculum/undergraduate/syllabus/](https://u-aizu.ac.jp/en/curriculum/undergraduate/syllabus/)

## Target Audience

Undergraduate students with basic programming knowledge

## Learning Style

Project-based, exploration-oriented


## Learning Outcomes

By the end of the course, students will be able to:

By the end of the course, students will be able to:
1. Explain the basic principles of event-based vision.
2. Operate the OpenMV X320 event camera.
3. Acquire and visualize event streams.
4. Design simple event-driven vision algorithms.
5. Develop a small project using event camera data.
6. Present and demonstrate their solutions.

## Prerequisites

1. Basic Python programming (desired, will be covered)
2. Basic electronics knowledge (desired, will be covered)
3. No prior knowledge of computer vision is required


## Software

Students will use

- Python
- OpenMV IDE: [https://openmv.io/pages/download](https://openmv.io/pages/download). For Windows user, portable ZIP file is also available.
- Git & GitHub: Please create an acount at [https://github.com/](https://github.com/) using your university email. We will add you into the Github repository/organization.


## Hardware

- OpenMV X320 Event Camera
- H7 Plus Development Board
- USB Cable
- PC (Windows, Linux, or macOS)


## Weekly Schedule

# Event Sensor Course — 14 Sessions

| Session | Topic | Contents |
|---------|-------|----------|
| 1 | Introduction to Event Cameras | Course orientation, biological inspiration, applications, event cameras vs. conventional cameras |
| 2 | Event Camera Principles | DVS pixel operation, polarity, asynchronous sensing, event generation mechanism |
| 3 | Event Data Representation | AER format, event stream structure, visualization methods |
| 4 | Hands-on: Event Data Acquisition | Setup OpenMV X320, capture event streams, basic visualization |
| 5 | Event Stream Processing Basics | Event accumulation, frame reconstruction, temporal representation |
| 6 | Event Data Filtering | Noise removal, filtering techniques, improving event quality |
| 7 | Time and Spatial Representations | Time surfaces, spatio-temporal event representations |
| 8 | Event-based Feature Extraction | Edge detection, motion patterns, simple event features |
| 9 | Event-based Vision Applications | Comparison with frame-based processing, case studies, real-world applications |
| 10 | Building an Event Processing Pipeline | Implement event acquisition, processing, and visualization pipeline |
| 11 | Event-based Algorithms and Prototyping | Motion detection, tracking, gesture recognition, embedded implementation |
| 12 | Project Development | Project proposal, algorithm design, implementation planning |
| 13 | Project Development and Testing | Prototype implementation, experiments, evaluation, refinement |
| 14 | Final Presentation | Project demonstration, presentation, course summary |


## Final Project

Students will design and implement an event-camera application.

Possible topics include:

- Motion detection
- Object tracking
- Gesture recognition
- Event visualization
- High-speed sensing
- Human-computer interaction
- Robotics
- Custom applications


## Assessment

| Component | Weight |
|-----------|-------:|
| Participation | 40% |
| Project Proposal | 10% |
| Final Project | 35% |
| Final Presentation | 15% |




## GitHub Workflow

Throughout the semester, students will

1. Clone the course repository.
2. Complete weekly laboratory exercises.
3. Commit changes regularly.
4. Push their work to GitHub.
5. Submit assignments through GitHub.
6. Develop their final project using version control.


## License

Unless otherwise specified, all course materials are released for educational use.


## Maintainers

- Khanh N. Dang (check [this page](https://u-aizu.ac.jp/~khanh/) for the contact).
- AY2026: Rui Shiota (m5291066@u-aizu.ac.jp)
