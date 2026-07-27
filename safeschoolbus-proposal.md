---
title: School Transport Safety System Proposal
brand: Safeschoolbus
# logo: assets/logo.png   # uncomment once you add your logo file
subtitle: A mobile and web-based system for parent notifications, school transport accountability, and child safety
preparedBy: Hillary Nyakundi
projectType: Mobile and web-based school transport safety and notification system
techStack: Expo React Native, Node.js, Express, and a web admin console
version: "1.0"
date: July 2026
output: Safeschoolbus_Proposal
---

## Table of Contents

1. Executive Summary
2. Draft Budget Estimate
3. Draft Timeline Estimate
4. Problem Statement
5. Project Objectives
6. Proposed Solution
7. System Users and Roles
8. Functional Scope
9. System Architecture
10. Data Model Overview
11. Security and Compliance
12. Development Approach
13. Testing and Pilot Strategy
14. Expected Outcomes
15. Conclusion
16. Appendix A: Data Privacy Checklist
17. Appendix B: Privacy Policy Draft
18. Appendix C: Privacy Recommendations

## 1. Executive Summary

Safeschoolbus is a school transport safety system designed to help parents receive timely notifications when their children are picked from home, arrive at school, are picked from school, and arrive back home. The platform will use a mobile app for parents and bus attendants, a web dashboard for school administrators, and a super admin console for platform management. The objective is to improve child safety, parent confidence, and school transport accountability through structured, event-based communication.

## 2. Draft Budget Estimate

The initial budget for Safeschoolbus is estimated at **KES 1.2 million to KES 2.8 million** for a pilot MVP without GPS hardware, and **KES 1.4 million to KES 3.5 million** if GPS tracking hardware is included. The final budget will depend on the number of schools, buses, users, notification volume, and whether the first version includes only event-based notifications or also includes GPS tracking.

### 2.1 Product development

| Item | Estimate |
| --- | ---: |
| Discovery and planning | KES 80,000 – 150,000 |
| UI/UX design | KES 120,000 – 250,000 |
| Expo React Native mobile app | KES 350,000 – 800,000 |
| Node.js/Express backend API | KES 300,000 – 700,000 |
| School admin web dashboard | KES 250,000 – 600,000 |
| Super admin console | KES 180,000 – 450,000 |
| QA testing and bug fixing | KES 120,000 – 250,000 |

### 2.2 Infrastructure and operations

- Hosting, database, backups, and monitoring: **KES 15,000 – 50,000 per month**
- SMS notifications: **varies by volume**, typically budget **KES 10,000 – 40,000 per month** for a pilot stage
- Push notification service: usually low cost initially
- Domain, SSL, and basic email services: **KES 10,000 – 30,000 per year**

### 2.3 Optional hardware for later phase

- GPS device per bus: **KES 8,000 – 15,000**
- Installation per bus: **KES 2,000 – 5,000**
- Optional attendant device or tablet: **KES 15,000 – 35,000 each**

### 2.4 Pilot budget

- **Without GPS hardware:** roughly **KES 1.2M – 2.8M**
- **With GPS hardware:** roughly **KES 1.4M – 3.5M**

These figures are directional and should be refined after scope confirmation, vendor selection, and pilot size definition.

<div class="page-break"></div>

## 3. Draft Timeline Estimate

The initial MVP for Safeschoolbus is expected to take approximately **10 to 16 weeks**, depending on scope, team size, and whether the first version includes only event-based notifications or also includes GPS tracking. A phased approach will be used, beginning with planning and design, followed by backend development, mobile app implementation, dashboard development, QA testing, and a pilot rollout.

| Phase | Focus | Duration |
| --- | --- | --- |
| 1. Discovery and planning | Requirements, roles, workflow, MVP scope | 1–2 weeks |
| 2. UX/UI design | Parent app, attendant, admin, super admin screens | 1–2 weeks |
| 3. Backend setup | API, database, auth, core endpoints | 2–3 weeks |
| 4. Mobile app development | Expo React Native app for parents and attendants | 3–5 weeks |
| 5. School admin dashboard | School management web interface | 2–4 weeks |
| 6. Super admin console | Platform-level control console | 1–2 weeks |
| 7. QA and pilot testing | Notifications, flows, single-school pilot | 1–2 weeks |
| 8. Launch and iteration | Fixes, polish, first production release | 1–2 weeks |

### 3.1 Phase 1: Discovery and planning

Define requirements, user roles, transport workflow, notification events, and MVP scope. This phase should also confirm whether the first release is event-based only or includes GPS from day one.

### 3.2 Phase 2: UX/UI design

Design the parent app, attendant screens, school admin dashboard, and super admin console. This includes user flows, wireframes, and navigation structure for each role.

### 3.3 Phase 3: Backend setup

Build the Node/Express API, database schema, authentication, role permissions, and core transport endpoints. This is where the school, bus, child, parent, route, trip, and notification models are established.

### 3.4 Phase 4: Mobile app development

Develop the Expo React Native app for parents and attendants, including login, role-based screens, trip event actions, and notification views. Expo is a good fit for an MVP because it speeds up build and launch cycles.

### 3.5 Phase 5: School admin dashboard

Build the school management web interface for onboarding schools, adding buses, assigning routes, linking children to parents, and reviewing transport records. This dashboard will be central to day-to-day school operations.

### 3.6 Phase 6: Super admin console

Create the platform-level console for managing schools, subscriptions, permissions, support, and audit logs. This layer is important for multi-school scaling and operational oversight.

### 3.7 Phase 7: QA and pilot testing

Test notifications, login flows, role restrictions, and trip event accuracy. Then run a pilot with one school and a few buses to identify workflow gaps before public release.

### 3.8 Phase 8: Launch and iteration

Fix pilot issues, polish the UI, and prepare the first production release. After launch, collect user feedback and plan the next phase of enhancements such as GPS tracking and route optimization.

<div class="page-break"></div>

## 4. Problem Statement

Parents often worry about whether their child boarded the school bus, arrived at school safely, and returned home without incident. For schools operating multiple buses and routes, manual communication is slow, inconsistent, and difficult to track. There is also a growing need to handle children's data carefully and transparently under Kenya's data protection framework.

## 5. Project Objectives

- Notify parents at each major transport milestone.
- Give bus attendants a simple tool to confirm transport events.
- Help school administrators manage buses, routes, children, and staff.
- Provide platform-level visibility through a super admin console.
- Improve trust, accountability, and operational clarity.
- Keep the system compliant with data protection expectations for children's data.

## 6. Proposed Solution

Safeschoolbus will use event-based transport updates. The bus attendant will confirm when a child is picked up, arrives at school, is picked for return, and arrives home, and the system will automatically send notifications to the parent. This approach is practical because it solves the core safety concern first, while allowing live GPS tracking and richer analytics to be added later.

## 7. System Users and Roles

The system will support four main user groups:

- Parent or guardian: receives transport alerts and checks child status.
- Bus attendant: records pickup and drop-off events.
- School admin: manages school transport operations.
- Super admin: manages the entire platform and multiple schools.

This role separation is important because it ensures each user only sees the information relevant to them, which supports better usability and privacy control.

## 8. Functional Scope

The first version of Safeschoolbus should include:

- User registration and login.
- Role-based access control.
- School onboarding.
- Bus registration.
- Driver and attendant registration.
- Route creation and assignment.
- Child and parent linking.
- Trip event logging.
- Parent SMS and push notifications.
- Trip history.
- Audit logs.
- School admin dashboard.
- Super admin console.

Existing Kenya-focused school transport platforms already emphasize notifications, route management, and parent visibility, showing that these are the right core features for an MVP.

## 9. System Architecture

Safeschoolbus will be structured into three main layers:

- Mobile app: built with Expo React Native for parents and attendants.
- School admin dashboard: built with React or Next.js for school-level operations.
- Super admin console: built with React or Next.js for platform-level control.
- Backend API: built with Node.js and Express.
- Database: stores schools, users, buses, routes, trips, notifications, and audit logs.

This architecture keeps the mobile experience simple while giving administrators a more powerful interface for managing data and operations.

<div class="page-break"></div>

## 10. Data Model Overview

The core entities should include:

- School.
- Parent.
- Child.
- Bus.
- Driver.
- Attendant.
- Route.
- Stop or pickup point.
- Trip.
- Trip event.
- Notification.
- User role.
- Audit log.

Each child should be linked to one or more parents or guardians, and each bus should belong to a school. Each route should belong to a bus or transport plan, and each trip should produce event records that trigger notifications.

## 11. Security and Compliance

Because the platform handles children's data, security and privacy must be part of the design from the beginning. Safeschoolbus should follow privacy-by-design principles, use strong role-based permissions, log sensitive actions, and minimize the amount of personal data stored. The school should also have a clear consent and legal basis for collecting and processing transport-related information for parents and children.

## 12. Development Approach

The project should be delivered in stages:

1. Discovery and planning.
2. UI/UX design.
3. Backend API development.
4. Mobile app development.
5. School admin dashboard development.
6. Super admin console development.
7. Testing and pilot rollout.
8. Iteration and scale-up.

A staged approach is best because it allows the transport workflow to be tested early before advanced features like live GPS and route optimization are added.

## 13. Testing and Pilot Strategy

The first pilot should be done with one school, a small number of buses, and a limited number of routes. The pilot should test whether notifications are delivered on time, whether attendants can easily log events, and whether parents understand the updates. This will help refine the workflow and reduce technical and operational risks before full launch.

## 14. Expected Outcomes

- Reduce parent anxiety.
- Improve child transport accountability.
- Simplify school communication.
- Create a clear transport record.
- Support safer and more transparent school commuting.

In the long run, the platform can expand into live tracking, analytics, subscription management, and multi-school operations.

## 15. Conclusion

Safeschoolbus is a practical and scalable solution for school transport safety in Kenya. By starting with simple event-based notifications and role-based access, the system can deliver immediate value while laying a strong foundation for future features such as GPS tracking and advanced reporting.

<div class="page-break"></div>

## 16. Appendix A: Data Privacy Checklist

This checklist reflects Kenya's data protection expectations for schools and children's data, including privacy notices, lawful processing, data minimization, and stronger safeguards for high-risk processing such as tracking. It should be reviewed at the start of the project and again before any advanced tracking feature is released.

### 16.1 Data roles

Define the data controller and data processor roles clearly. In a school transport setup, the school will usually be the main controller for student and parent transport data, while Safeschoolbus may act as a processor or joint controller depending on the service structure and contracts.

### 16.2 Data minimization

Collect only the information needed for transport safety and account management:

- Child name.
- Parent or guardian contact details.
- Class or grade.
- Bus assignment.
- Route assignment.
- Trip event logs.
- Driver and attendant identity.
- Optional GPS data if enabled.

Avoid storing unrelated sensitive details unless they are absolutely necessary. The Act and ODPC guidance emphasize lawful processing, minimization, data quality, and security.

### 16.3 Privacy notice

Provide parents with a clear privacy notice that explains what data is collected, why it is collected, who can access it, how long it is kept, and whether it is shared with vendors. ODPC guidance for the education sector specifically states that schools should provide a privacy notice describing how student data will be processed, who will have access to it, and the purpose of use.

### 16.4 Parental authority

Verify that the person linking a child to the app is an authorized parent or guardian. Children's data guidance emphasizes lawful basis, parental authority verification, and protections suited to the child's age and vulnerability.

### 16.5 Role-based access

Restrict access by role:

- Parents see only their own children.
- Attendants see only assigned trips and rosters.
- School admins see only their school's data.
- Super admins see platform-wide data but with strict logging and limited exposure.

This reduces accidental disclosure and helps preserve confidentiality.

### 16.6 GPS and location data

If GPS is used, treat it as sensitive. Make location use transparent, limited to transport safety, and accessible only to users who need it. Keep precise history only as long as required for operations and support.

### 16.7 Retention and deletion

Define retention rules for:

- Parent contacts.
- Child records.
- Notification logs.
- Route history.
- Audit logs.
- GPS history.

Do not keep personal data indefinitely. Retain only for the period needed for safety, reporting, support, or legal obligations.

### 16.8 Security controls

Use:

- Strong authentication.
- Password hashing.
- Token and session expiry.
- HTTPS.
- Database access controls.
- Audit logs.
- Secure admin permissions.
- Device and session management.

Security is part of lawful and fair processing under Kenya's framework.

### 16.9 Third-party vendors

If the platform uses SMS gateways, push notification services, hosting providers, analytics tools, or support tools, disclose them in the privacy notice and ensure contracts are in place. Third-party sharing is still processing and must be controlled.

### 16.10 Cross-border transfers

Check whether data is stored or processed outside Kenya. If so, ensure appropriate safeguards and legal compliance for cross-border transfer.

### 16.11 Data subject rights

Support requests from parents to:

- Access their data.
- Correct errors.
- Update contact details.
- Object to processing where applicable.
- Request deletion or deactivation where appropriate.

### 16.12 Breach response

Create a process for:

- Identifying breaches.
- Containing the incident.
- Recording what happened.
- Notifying affected parties where required.
- Fixing the root cause.

### 16.13 Data Protection Impact Assessment

If the platform introduces live GPS, stronger monitoring, or large-scale profiling, perform a Data Protection Impact Assessment before launch. Kenya's law requires this where processing is likely to result in high risk, and the Data Commissioner should be consulted if the DPIA shows high risk.

<div class="page-break"></div>

## 17. Appendix B: Privacy Policy Draft

The following is a draft privacy policy for the Safeschoolbus platform. It should be reviewed by legal counsel and completed with the placeholder details before publication.

**Effective date:** [Insert Date]
**Last updated:** [Insert Date]

### 17.1 Introduction

Safeschoolbus is a school transport safety platform that helps schools, parents, drivers, and attendants manage child pickup, drop-off, and transport notifications. This Privacy Policy explains how we collect, use, store, share, and protect personal data in connection with the Safeschoolbus platform.

This policy applies to parents, guardians, school staff, bus attendants, drivers, and any other authorized users of the Safeschoolbus system.

### 17.2 Information we collect

We may collect the following categories of information.

**Parent or guardian information**

- Full name.
- Phone number.
- Email address.
- Relationship to the child.
- Login credentials.
- Notification preferences.

**Child information**

- Full name.
- Class or grade.
- School name.
- Bus assignment.
- Route assignment.
- Transport event history.

**School and transport information**

- School name.
- School address.
- Bus registration details.
- Driver and attendant details.
- Route information.
- Stop or pickup point information.
- Trip records.
- Incident reports.

**Device and usage information**

- Device type.
- App activity.
- Login timestamps.
- Session information.
- Error logs.
- Push notification tokens.

**Optional location data**

If enabled by the school and parent consent or authorization process, we may collect bus location data and route movement information for transport safety and operational visibility.

### 17.3 How we use the information

We use personal data for the following purposes:

- To create and manage user accounts.
- To verify parent, guardian, staff, and school identities.
- To send transport notifications.
- To record pickup and drop-off events.
- To manage buses, routes, and trips.
- To support school administration.
- To provide customer support.
- To maintain system security and audit logs.
- To comply with legal and operational obligations.

### 17.4 Legal basis for processing

We process personal data only where there is a lawful basis to do so. This may include:

- Consent from the parent or guardian where required.
- Performance of a transport safety service.
- Legitimate interest in protecting children's safety and improving school transport operations.
- Compliance with legal and regulatory obligations.

Where the school is the controller of student transport data, the school is responsible for ensuring that a lawful basis exists and that individuals are informed appropriately.

### 17.5 Children's data

Safeschoolbus handles children's data with extra care. We limit the personal data collected to what is necessary for school transport safety and related administration. Access to children's data is restricted to authorized users only.

We may require a parent or guardian to verify authority before linking a child to an account. We also apply privacy-by-design practices to reduce unnecessary access, exposure, or retention of children's information.

### 17.6 How we share information

We may share personal data with the following categories of recipients:

- The child's school and authorized school staff.
- Parents or guardians linked to the child.
- Bus attendants and drivers assigned to the child's route.
- Service providers that help us run the platform, such as SMS, hosting, email, or push notification providers.
- Legal or regulatory authorities where required by law.

We do not sell personal data.

### 17.7 Data retention

We retain personal data only for as long as necessary to provide the service, meet security requirements, support transport history, or comply with legal obligations. When data is no longer needed, we delete it, anonymize it, or archive it securely depending on the applicable retention policy.

### 17.8 Security measures

We use reasonable technical and organizational safeguards to protect personal data, including:

- Authentication controls.
- Password hashing.
- Access restrictions.
- HTTPS encryption.
- Audit logs.
- Secure hosting and backups.
- Administrative approval for sensitive actions.

No system is completely secure, but we work to reduce risk and respond promptly to incidents.

### 17.9 Cross-border transfers

Some service providers or infrastructure may store or process data outside Kenya. Where this happens, we take steps to ensure that such transfers are lawful and that personal data remains protected.

### 17.10 Your rights

Subject to applicable law, parents, guardians, and other data subjects may have the right to:

- Access their personal data.
- Correct inaccurate data.
- Update account details.
- Object to certain processing.
- Request deletion or deactivation where appropriate.
- Withdraw consent where processing is based on consent.

Requests may be made through the contact details provided below.

### 17.11 Cookies and analytics

If the platform uses cookies, analytics, or similar technologies on web dashboards, we will describe those tools and their purposes in the relevant interface or policy notice. Any analytics will be used only for service improvement, security, and operational visibility.

### 17.12 Third-party services

Safeschoolbus may rely on third-party providers for:

- SMS delivery.
- Push notifications.
- Cloud hosting.
- Email services.
- Monitoring and error reporting.

These providers will only receive the data necessary to perform their services and are expected to protect it appropriately.

### 17.13 Changes to this policy

We may update this Privacy Policy from time to time to reflect changes in the service, the law, or our data practices. Where significant changes are made, we will notify users through the platform or by other reasonable means.

### 17.14 Contact information

If you have questions, concerns, or requests about this Privacy Policy or your personal data, you may contact:

**Safeschoolbus Privacy Contact**
Name: [Insert Name]
Email: [Insert Email]
Phone: [Insert Phone]
Location: Kenya

<div class="page-break"></div>

## 18. Appendix C: Privacy Recommendations

The following product decisions are recommended for Safeschoolbus:

- Start with event-based notifications before live GPS.
- Keep parent data limited to only their own child or children.
- Use school-level data separation if the platform serves multiple schools.
- Log all admin actions.
- Retain precise route and location history only as long as necessary.
- Treat SMS vendors and hosting providers as data processors with clear contracts.
- Complete a Data Protection Impact Assessment before any advanced tracking feature.
