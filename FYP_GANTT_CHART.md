# Smart Home Security Monitoring Application
## FYP Project Gantt Chart

**Project duration:** 21 weeks

- **FYP1:** Weeks 1-14
- **FYP2 presentation preparation:** Weeks 15-19
- **Contingency, final presentation, and submission buffer:** Weeks 20-21

The schedule follows the system workflow:

`Motion detected -> Sensor and ESP32 capture -> Firebase Cloud -> AI detection -> Flutter application -> Real-time notification -> User response`

## Visual Gantt Chart

```mermaid
gantt
    title Smart Home Security Monitoring Application
    dateFormat  YYYY-MM-DD
    axisFormat  Week %W
    todayMarker off

    section FYP1: Planning and Design
    Project planning and literature review       :fyp1_plan, 2026-01-05, 2w
    Requirements and problem definition          :fyp1_req, after fyp1_plan, 2w
    System architecture and workflow design      :fyp1_design, after fyp1_req, 2w

    section FYP1: Hardware and Cloud Foundation
    ESP32-CAM and ultrasonic sensor setup         :hw_setup, 2026-01-26, 4w
    Firebase authentication and database          :firebase, 2026-02-09, 4w
    Camera relay and network connectivity         :network, 2026-02-23, 3w

    section FYP1: AI and Mobile Application
    AI detection module and dataset preparation  :ai_module, 2026-02-16, 5w
    Flutter application core screens              :flutter_core, 2026-03-02, 5w
    Alerts, notifications, and user response      :alerts, 2026-03-16, 3w

    section FYP1: Integration and Evaluation
    Hardware-cloud-AI-app integration              :integration, 2026-03-30, 3w
    Functional and system testing                  :testing, 2026-04-13, 2w
    FYP1 report, demo, and presentation            :fyp1_close, 2026-04-20, 1w

    section FYP2: Enhancement and Presentation
    Reliability improvements and bug fixing        :fyp2_fix, 2026-04-27, 2w
    User acceptance testing and evaluation         :uat, 2026-05-11, 1w
    Final report, results, and presentation slides :fyp2_docs, 2026-05-18, 1w
    Presentation rehearsal and supervisor review  :rehearsal, 2026-05-25, 1w
    FYP2 presentation and final submission        :presentation, 2026-06-01, 1w

    section Buffer
    Contingency and post-presentation corrections :buffer, 2026-06-08, 2w
```

> The dates in the Mermaid diagram are placeholders for a 21-week sequence. Replace the start date with the actual academic calendar start date when the semester dates are confirmed.

## Week-by-Week Schedule

| Week | Phase | Main activity | Expected output |
|---:|---|---|---|
| 1 | FYP1 | Project planning and literature review | Initial research notes and project scope |
| 2 | FYP1 | Literature review and requirements gathering | Draft functional and non-functional requirements |
| 3 | FYP1 | Requirements finalisation and system architecture | Approved requirements and architecture draft |
| 4 | FYP1 | Workflow, database, and interface design | System workflow, data model, and wireframes |
| 5 | FYP1 | ESP32-CAM and ultrasonic sensor setup | Working motion and distance sensing prototype |
| 6 | FYP1 | Hardware communication and Firebase foundation | Sensor data reaches the cloud backend |
| 7 | FYP1 | Firebase authentication, database, and camera relay | Working cloud storage and authenticated access |
| 8 | FYP1 | AI detection module and dataset preparation | Initial detection pipeline and test data |
| 9 | FYP1 | AI model integration and Flutter dashboard | Detection results visible in the app |
| 10 | FYP1 | Camera monitoring and live feed integration | Usable live camera monitoring screen |
| 11 | FYP1 | Alerts, notifications, and user response flow | End-to-end alert and response workflow |
| 12 | FYP1 | Full hardware-cloud-AI-app integration | Integrated prototype across all system modules |
| 13 | FYP1 | Functional, connectivity, and usability testing | Test results and defect list |
| 14 | FYP1 | FYP1 report, demonstration, and presentation | FYP1 report and presentation-ready prototype |
| 15 | FYP2 | Reliability improvements and priority bug fixing | More stable integrated system |
| 16 | FYP2 | Performance tuning and security review | Improved response time and access control |
| 17 | FYP2 | User acceptance testing and evaluation | User feedback, evaluation data, and findings |
| 18 | FYP2 | Final report, results, and presentation slides | Completed report draft and slide deck |
| 19 | FYP2 | Presentation rehearsal and supervisor review | Final corrections and presentation readiness |
| 20 | Buffer | FYP2 presentation and final submission | Presentation delivered and final files submitted |
| 21 | Buffer | Contingency, corrections, and archive | Backup week for revisions and project handover |

## Milestones

| Milestone | Target week |
|---|---:|
| Requirements and system design approved | 4 |
| Hardware and Firebase foundation operational | 7 |
| AI detection and Flutter core integrated | 10 |
| Complete prototype available for testing | 12 |
| FYP1 report and presentation completed | 14 |
| User acceptance evaluation completed | 17 |
| Final report and slides completed | 18 |
| FYP2 presentation ready | 19 |
| Final presentation and submission | 20 |
| Contingency and project archive closed | 21 |

## Scope Mapping to the Proposed System

| System component | Related activities |
|---|---|
| Motion detection | ESP32-CAM and ultrasonic sensor setup; hardware testing |
| Sensor and ESP32 capture | Hardware communication; camera relay; connectivity testing |
| Firebase Cloud | Authentication, database, security review, cloud integration |
| AI Detection Module | Dataset preparation, model integration, performance tuning |
| Flutter Mobile Application | Dashboard, camera, alerts, profile, and user response screens |
| Real-time Notification | Alert service, notification preferences, and end-to-end testing |
| User Response | Alert interaction, camera review, usability testing, and UAT |
