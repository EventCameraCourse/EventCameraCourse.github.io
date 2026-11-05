---
layout: default
title: Event Sensor Course
---
<div class="headline">
  <a href="{{ site.baseurl | prepend: site.url }}/" class="no-underline headline-left">
    Event Sensor Course
  </a>

  <span style="display:inline;" class="headline-right">
    <a href="{{ "index_ja.html" | relative_url }}" title="日本語">🇯🇵 日本語</a>
  </span>

</div>



## Overview

This course introduces the fundamentals of event cameras through hands-on experiments and
self-directed projects. Students will learn how event cameras differ from conventional frame-
based cameras and explore their unique capabilities in high-speed and low-latency vision
applications. The course emphasizes experimentation and creative problem-solving rather than
lectures.


## Demo: Playing a Game with an Event Sensor

A small game controlled by motion captured with the OpenMV X320 event camera. This is the kind of interactive project you can build in this course.

<div class="demo-video">
  <video controls muted loop playsinline preload="metadata">
    <source src="{{ "assets/gameplay.mov" | relative_url }}" type="video/mp4">
    Your browser does not support the video tag. <a href="{{ "assets/gameplay.mov" | relative_url }}">Download the video</a>.
  </video>
</div>


## Demo: Swipe Gesture Recognition with a Spiking Neural Network

Swipe gestures recognized by a spiking neural network (SNN) running on event data from the OpenMV X320 event camera.

<div class="demo-video">
  <video controls muted loop playsinline preload="metadata">
    <source src="{{ "assets/snn-swipe.mov" | relative_url }}" type="video/mp4">
    Your browser does not support the video tag. <a href="{{ "assets/snn-swipe.mov" | relative_url }}">Download the video</a>.
  </video>
</div>


## Examples of Event sensor applications

<div class="video-grid">

  <div class="video-item">
    <iframe
      src="https://www.youtube.com/embed/vlIl5M0hnFI?si=YH0tL7vFmvHZ38I4"
      title="YouTube video player"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      referrerpolicy="strict-origin-when-cross-origin"
      allowfullscreen>
    </iframe>
  </div>

  <div class="video-item">
    <iframe
      src="https://www.youtube.com/embed/Zk9bifzXaMI?si=ylKyH5JCjlmpVlFk"
      title="YouTube video player"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      referrerpolicy="strict-origin-when-cross-origin"
      allowfullscreen>
    </iframe>
  </div>

  <div class="video-item">
    <iframe
      src="https://www.youtube.com/embed/lv-X66_9wF4?si=w7YqI3jHuGfmCZEg"
      title="YouTube video player"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      referrerpolicy="strict-origin-when-cross-origin"
      allowfullscreen>
    </iframe>
  </div>

  <div class="video-item">
    <iframe
      src="https://www.youtube.com/embed/xB605mAoUpQ?si=xkbMOori9-UvwnHP"
      title="YouTube video player"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      referrerpolicy="strict-origin-when-cross-origin"
      allowfullscreen>
    </iframe>
  </div>

</div>

- Please check this page ([https://www.prophesee.ai/event-based-sensor-genx320/](https://www.prophesee.ai/event-based-sensor-genx320/)) for some application demos.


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

## Event Sensor Course — 14 Sessions

| Session | Topic | Activities | Materials |
|---------|-------|------------|-----------|
| 1 | Introduction to Event Cameras | Course overview, event camera demonstrations, applications, hardware/software setup | \[[Slide](https://github.com/EventSensorCourse/Slides/tree/main/session-01)\], \[[Lab](https://github.com/EventSensorCourse/Labs/tree/main/session-01)\] |
| 2 | Getting Started with Event Cameras | Basic event generation, camera operation, first event-stream acquisition, Python/electronics preparation |  \[[Slide](https://github.com/EventSensorCourse/Slides/tree/main/session-02)\], \[[Lab](https://github.com/EventSensorCourse/Labs/tree/main/session-02)\] |
| 3 | Event Data Exploration | Visualize event streams, explore motion, lighting conditions, noise, and event characteristics |  \[[Slide](https://github.com/EventSensorCourse/Slides/tree/main/session-03)\], \[[Lab](https://github.com/EventSensorCourse/Labs/tree/main/session-03)\] |
| 4 | Event Data Acquisition | Collect event datasets using OpenMV X320; perform experiments with different objects and environments | \[[Slide](https://github.com/EventSensorCourse/Slides/tree/main/session-04)\], \[[Lab](https://github.com/EventSensorCourse/Labs/tree/main/session-04)\] |
| 5 | Basic Event Processing | Event visualization, accumulation, filtering, and simple processing pipeline implementation | \[[Slide](https://github.com/EventSensorCourse/Slides/tree/main/session-05)\], \[[Lab](https://github.com/EventSensorCourse/Labs/tree/main/session-05)\] |
| 6 | Project Proposal | Brainstorm project ideas, define objectives, select datasets, and prepare development plans | \[[Proposal](https://github.com/EventSensorCourse/Projects/tree/main/1_proposal)\] |
| 7 | Project Development (1) | Implement data acquisition pipeline and collect required data | - |
| 8 | Project Development (2) | Develop initial algorithm and prototype system | - |
| 9 | Project Development (3) | Test prototype, analyze results, and improve implementation | - |
| 10 | Progress Report  | Present project progress, preliminary results, challenges, and future plans | \[[Progress](https://github.com/EventSensorCourse/Projects/tree/main/2_progress)\]  |
| 11 | Project Development (4) | Continue implementation, optimize algorithms, and expand functionality | - |
| 12 | Project Development (5) | Refine system, conduct experiments, and evaluate performance | - |
| 13 | Final Integration and Presentation Preparation | Complete final system, prepare demonstrations, slides, and documentation | - |
| 14 | Final Presentation | Project demonstration, presentations, discussion, and course reflection | \[[Final](https://github.com/EventSensorCourse/Projects/tree/main/3_final)\] |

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
