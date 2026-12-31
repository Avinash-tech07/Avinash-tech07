<!--
  GitHub Profile README for https://github.com/Avinash-tech07
  Place this file at the root of a PUBLIC repository named Avinash-tech07
  under the Avinash-tech07 GitHub account.
-->

<div align="center">

# Hi, I'm Avinash Kumar Sharma 👋

### Aspiring Software Development Engineer | Full-Stack Developer | B.Tech CSE '27

*I build practical web applications, explore reliable backend systems, and turn real-world problems into working software.*

**Jamshedpur, Jharkhand, India** · **Computer Science & Engineering — Netaji Subhas University**

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit_Website-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://avinash-tech07.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/avinashkumarsharmaa/)
[![Email](https://img.shields.io/badge/Email-Get_in_Touch-374151?style=for-the-badge&logo=gmail&logoColor=white)](mailto:avinashsharma.cc@gmail.com)

</div>

---

## About me

I'm a **Computer Science and Engineering undergraduate (graduating in 2027)** at **Netaji Subhas University, Jamshedpur**. My interests span **full-stack development, backend engineering, cloud applications, and software problem-solving**.

I enjoy building applications that connect a thoughtful user interface with well-structured APIs and reliable data flows. Through academic projects, a full-stack internship, and a team hackathon, I've worked across the development lifecycle: understanding a problem, designing workflows, implementing features, testing integrations, and documenting technical decisions.

- **Core interests:** Software Development Engineering, full-stack systems, backend APIs, and cloud-native applications.
- **Hands-on experience:** React.js, TypeScript, Node.js, Express.js, MongoDB, PHP, MySQL, and AWS services.
- **Computer science fundamentals:** Data Structures & Algorithms, object-oriented programming, DBMS, operating systems, and computer networks.
- **Collaboration:** Completed a two-developer internship project and co-built an AWS-powered hackathon prototype.
- **Career direction:** Open to learning, meaningful collaborations, and software development opportunities.

> I care about understandable code, practical problem-solving, and being able to explain the design decisions behind what I build.

## Tech stack

### Programming languages

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-475569?style=flat-square)

### Frontend development

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white)

### Backend and databases

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Amazon DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white)

### Cloud and developer tools

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

**Concepts and practices:** REST APIs · Authentication · Role-Based Access Control (RBAC) · API integration testing · Debugging · Database design · Responsive design · Git-based collaboration

---

## Featured projects

My featured work focuses on **accountable logistics**, **resilient e-commerce systems**, and **practical property discovery**.

### 1. WarmBridge — Every Blanket Counts

**AWS-powered winter-relief coordination platform** · **Winter Hacks 2026** · **Two-person team (Avinash & Prajwal)**

**Stack:** Next.js 16, React, TypeScript, Node.js, Express, AWS Lambda, API Gateway, DynamoDB, Amazon Cognito, S3, AWS SAM, WebSockets.

WarmBridge is a hackathon prototype that coordinates blanket donations from an initial **donor pledge** through **physical stock verification** and final **shelter-confirmed handover**. Its central idea is that a pledge should not be counted as usable inventory, and a delivery should not be completed until the receiving shelter verifies it.

**What we built:**

- Supported **six distinct user roles** with scoped access for donors, NGO administrators, centre managers, shelter managers, volunteers, and super administrators.
- Modelled an **eight-stage chain of custody** covering pledges, inspection, demand, stock allocation, task claiming, pickup, OTP issuance, and final handover.
- Used a **shelter-issued six-digit one-time code** to validate receipt rather than trusting an unverified delivery status or GPS location alone.
- Added **10 km location-aware discovery** to help donors find eligible physical collection centres.
- Built a **serverless API** using Lambda, API Gateway, DynamoDB, and Cognito, plus role-targeted notifications using WebSockets and DynamoDB Streams.
- Deployed a public frontend on Vercel and provisioned AWS infrastructure with **AWS SAM / CloudFormation**.

**Engineering evidence:** The project report records **129/129 passing tests in a particular realtime-feature regression run**, plus a successful AWS stack update and an HTTP 200 backend health check. These are development checks, not claims of production readiness or real-world beneficiary impact.

**Status:** Submitted hackathon prototype; no claim of a production NGO rollout.

[**Source code**](https://github.com/Avinash-tech07/WarmBridge) · [**Live demo**](https://warmbridge-weld.vercel.app/) · [**Video walkthrough**](https://youtu.be/X7OZAQrr9fU) · [**Team page**](https://warmbridge-weld.vercel.app/team)

### 2. Aura Luxe — Luxury E-Commerce & Consignment Platform

**Full-stack MERN application** · **Product discovery, commerce workflows, and resilient local development**

**Stack:** React 18, Vite 6, Redux Toolkit, Tailwind CSS, Node.js, Express 4, MongoDB, Mongoose.

Aura Luxe explores the engineering behind a luxury storefront: a refined product catalog on the frontend, a REST API and business workflows on the backend, and persistent data storage — with fallbacks that keep the demo usable when local services are unavailable.

**What I built and documented:**

- Organized a luxury product catalog into **five categories**, with filtering, sorting, product details, and variant-aware cart state.
- Added voucher-based pricing and a **multi-step simulated checkout**; the checkout is a demo workflow, **not live payment processing**.
- Implemented **JWT-based authentication**, customer/admin permissions, inventory operations, order-history timelines, cancellation, and a customer help desk.
- Designed **two development fallback layers**: an in-memory store when MongoDB is offline and a Vite mock API handler when the Express server is unavailable.
- Provided **19 seeded demo products** for local/offline workflows and a test script covering **eight HTTP integration flows** such as catalog retrieval, authentication, analytics, and order creation.

**Engineering focus:** Separation of frontend/backend/data responsibilities, explicit user roles, order lifecycle modelling, and developer experience under partial service outages.

**Status:** Academic and technical demonstration project; payment processing is simulated.

### 3. PGLife — Paying-Guest Accommodation Discovery

**City-based property search and shortlisting platform**

**Stack:** PHP, MySQL, React, Bootstrap, JavaScript, jQuery, Apache, Docker.

PGLife helps students and working professionals compare paying-guest accommodation through a city-focused browsing experience, property details, and a personal shortlist.

**What I built and documented:**

- Created **city-wise property discovery** with **rent sorting** and **gender-preference filters**, making listings easier to compare.
- Built property details with photographs, amenities grouped into **four categories**, **three rating criteria**, and testimonials.
- Implemented **signup, session-based login, and a personal dashboard**, letting registered users mark or unmark properties as interested.
- Connected the React listing interface to a PHP/MySQL backend through **four documented API endpoints** for signup, login, city listings, and interest toggling.
- Included a Dockerfile for a PHP/Apache development setup.

**Engineering focus:** Integrating server-rendered PHP with a React component, relational database queries, user sessions, and asynchronous shortlisting flows.

**Status:** Discovery and shortlisting prototype. **Online bookings, payments, and property-owner administration are not implemented.**

**More code:** Explore my [GitHub repositories](https://github.com/Avinash-tech07?tab=repositories) for additional work and experiments.

---

## Internship experience

### Full Stack Development Intern — DTECHACADEMY

**May 2026 – July 2026** · **Completed with Grade A**

During my three-month internship, I worked with a **two-developer team** on **Sellora AI**, a collaborative full-stack project using **React.js, TypeScript, Node.js, and MongoDB**.

My internship involved connecting frontend components with backend application logic and database workflows, collaborating on feature integration, and debugging across the client/server boundary. The experience helped me strengthen my understanding of how frontend, backend, and persistence layers work together in a complete application.

**Certificate:** Full Stack Development Completion — DTECHACADEMY, issued August 2026.

---

## Education

**Bachelor of Technology (B.Tech), Computer Science and Engineering**  
**Netaji Subhas University, Jamshedpur** · Expected graduation: **2027**

**Relevant coursework:** Data Structures & Algorithms, Database Management Systems, Operating Systems, Computer Networks, and Software Engineering.

## Certifications and learning

| Credential | Issuer | Year |
| --- | --- | --- |
| Full Stack Development — **Grade A** | DTECHACADEMY | 2026 |
| Full Stack Web Development with AI — **8-week training / Top Performer** | Internshala Trainings | 2026 |
| Full Stack Web Development with AI — **Grade A** | Scholiverse Educare / Skill India–NSDC | 2026 |
| Winter Hacks — **Certificate of Participation** | WeMakeDevs × AWS Builder Center | 2026 |
| Introduction to Generative AI — **Completion Badge** | Google Cloud / Google Skills | 2024 |

[**View Google Skills public profile**](https://www.skills.google/public_profiles/9b17bfc3-3c56-4923-b088-f48c0e5d25f8)

---

## What I'm interested in

- **Software engineering:** Writing maintainable code, strengthening DSA and OOP fundamentals, and learning from real implementations.
- **Backend and databases:** API design, authentication, data integrity, and persistence patterns.
- **Frontend experience:** Building responsive, accessible interfaces with React and TypeScript.
- **Cloud-native systems:** Learning how managed services, deployment pipelines, and serverless architecture fit together.
- **Team projects:** Collaborating, debugging, documenting decisions, and shipping complete prototypes.

## Let's connect

I'm interested in **software development opportunities, technical conversations, and collaborative projects**. If something I've built is relevant to your work, I'd be happy to connect.

| Platform | Link |
| --- | --- |
| Portfolio | [avinash-tech07.vercel.app](https://avinash-tech07.vercel.app/) |
| LinkedIn | [linkedin.com/in/avinashkumarsharmaa](https://www.linkedin.com/in/avinashkumarsharmaa/) |
| GitHub | [github.com/Avinash-tech07](https://github.com/Avinash-tech07) |
| Email | [avinashsharma.cc@gmail.com](mailto:avinashsharma.cc@gmail.com) |

<div align="center">

**Thanks for visiting my profile!**

*Build thoughtfully. Keep learning. Ship things that matter.*

</div>
