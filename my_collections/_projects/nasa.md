---
title: NASA's SBIR/STTR proposal management system (ProSAMS)
short_desc: Modernized a 30-year old piece of software used for high-stakes federal  funding applications and reviews.
number: 1
position: Designer, Researcher
role: UI/UX design, research, running usability studies
client: NASA Ames Research Center
users: Aerospace companies, research laboratories, federal data analysts, grant and funding applicants, NASA business development leads.
team: Project Manager, two Business Analysts, four Developers, Junior UX Designer, Content Strategist, UX Researcher (half of project).
strategic: ProSAMS is how NASA reviews and accepts small business funding applications. A modernized tool supports NASA's mission of increasing small business funding awards. More compliant applications and smoother reviews give NASA a stronger platform to expand its funding initiatives.
impact: Conducted 20 usability sessions, shipped a USWDS-based design system, and supported a pivot to a new framework for a system serving well over 1,000 applicats per year.
hero-img: nasa-hero.png
year: 2022-2024
home-position: 'b'
tags: [UI Design, Research, Web Application, Financial Data]
layout: case-study
callout: I was the lead UI designer on the initial phases of this re-launch of the NASA SBIR-STTR applicant funding portal (ProSAMS). The project had my team taking a product that had been with NASA for 35 years, giving it a complete UI overhaul, and designing the data management process for both the agency user and small business applicants.
context: Brought a legacy product for NASA's roughly $200 million small business funding program into a modern framework and design, laying the groundwork for a larger modernization effort alongside a cross-functional team.

background: |
  ProSAMS manages the proposal review process for NASA's SBIR/STTR program, which typically distributes **around $200 million a year.** Each year, well over a thousand small businesses apply for Phase I funding, and hundreds receive awards. The program ultimately aims to **advance America's space technology** competitiveness by giving small businesses access to funding.
outcome: |
  The new product launched within a major award cycle, and the client reported that fewer non-compliant funding proposals were being submitted than in the past, saving NASA time and staff bandwidth during review. Review cycle timeframes improved compared to the former system, and moving to a leaner, modern framework brought significant cost savings.

process: 
    - phase: Gathering project requirements and design problems
      description: Starting from scratch with a UX researcher, I got to interview scientists, policy-makers, and engineers at the forefront of NASA's technology infrastructure. These were participants who had received awards in the past, and NASA employees who were experts in the program's successes and current needs. The current web application, EHB, **was over 30 years old** and in desperate need for improvements.
      findings: 
        - Users felt like they spent too much time in the current EHB filling out applications because the system **didn't break things down** into smaller steps. 
        - Fearing data loss, a lot of users ended up working on their tasks in Word or outside software, then copying/pasting into the EHB. 
        - I had to **build for data integrity** and user convenience in the new system, while not breaking the application's flow and mirroring policy requirements from the federal government.
      image1: "/assets/images/case-study/nasa/ideation.png"
      image1alt: "Digital whiteboard showing screen flows and notes for NASA ProSAMS, from the dashboard to contract and deliverable pages"
      image2: "/assets/images/case-study/nasa/old-ehb.png"
      image2alt: "Former, decomissioned NASA web application deliverables tab showing a final life cycle certification deliverable and its certification text"
    - phase: Personas, journey maps, and identifying constraints
      description: | 
        I drew up user personas and journey maps during each sprint before any mockups were made so that the team had target users in mind. This exercise also helped business analysts and engineers see that user needs were more than just a refreshed UI - these were people with a decent amount of technical experience but had frustration with the status quo. 
        
        Our BAs were utilized for their in-depth product knowledge that helped us envision the roadmap for new features, and what to design based on their success criteria.
      findings: 
        - In the midst of getting a feel for the future of the ProSAMS interface and user journey, the **client changed the framework** they wanted to use from Angular to React. 
        - I identified potential design constraints early on with the team's technical lead by **including them in on** design whiteboarding sessions, and then adjusting our expectations before the team sank any time into prototypes.
        - Engineers didn't understand the userbase initially. Onboarding them and bringing **engineering leads into user interviews** helped with showing them the logic behind our design choices. It also made setting client expectations on the technical limits and possibilities easier to navigate.
      image1: "/assets/images/case-study/nasa/persona-map.png"
      image1alt: "NASA user persona for a resource analyst and reviewer, with goals and responsibilities, and a user journey map covering login, assigning reviewers, screening, ranking, and monitoring proposals"
    - phase: Building out the designs and creating a system
      description: | 
        There was going to be a lot of screens for each release. Our product managers had to **adjust release timelines** based on client expectations. Therefore, a simple, re-usable design system that focused on the essential form elements and could be broken down easily for mobile would be our best bet. I **on-boarded** the new developers to the U.S. Web Design System (USWDS), showing how a lot of elements were already built out and could easily be blended in with the layout customizations for ProSAMS. 
      findings:
        - NASA didn't have an official web design standards document when I started.
        - I did an analysis of other NASA websites and matched both the typography and color palette while mimicking some of their pre-existing print graphics standards. 
        - Working with a **junior designer, who I was mentoring,** I came up with a division of workload while agreeing on layout, navigation, and other component standardizations. 
        - Aesthetics needed to be kept minimal to focus on **meeting user expectations** for data collection and NASA policies around SBIR-STTR data collection.
      image1: "/assets/images/case-study/nasa/design-system.png"
      image1alt: "Design system developed in Figma for the NASA application"
    - phase: Usability studies and refinements
      description: | 
         Once the initial designs were passed through engineering for feasibility and based on what the client had asked for, I began **conducting remote usability studies** with NASA employees and funding applicants. The NASA employees were the reviewer roles, and funding applicants were the actual public users. 

         The pain points were getting the new reviewer process to be in the spirit of what they were used to in the legacy system, but introduce functionality that was more in line with industry best practices. I didn't want to distrupt workflows, rather the **goal was to make it easier** for staff to conduct multiple reviews at the same time. 
         
         For the applicants, there was more wiggle room for improvements because a lot of the users I talked to had a list of complaints and suggestions. This feedback was incorporated with policy requirements from the client, and what was uncovered during the studies.
      findings:
        - Sometimes the **best choice wasn't always** the industry led standard, it was what worked well for the users. This involved creating long pages filled with a lot of fields to fill out, rather than breaking them up, but was in line with reviewer/applicant expectations.
        - Policies around data retention, required questions, and reviewer requirements had to be considered and brought up frequently with the client during design refinements.
        - I always **started with studies on the "power users",** then checked the workflow features they introduced with clients and other users to ensure it wasn't just a personal preference or bias.
        - The biggest feature improvement was introducing auto-save. Users often did their work outside the system due to session timeouts, which by law had to be after a few minutes, and auto-save helped curb any lost work and **built more trust in the system.**
      image1: "/assets/images/case-study/nasa/subtopic-mockup.png"
      image1alt: "NASA webpage showing subtopic information and ratings on proposals"
      image2: "/assets/images/case-study/nasa/dashboard.png"
      image2alt: "NASA dashboard showing in-progress proposals"      

lessons: | 
  The design process around this project was a ground-up initiative. I learned the importance of **including your development team early on** in the efforts, building a bridge between the business side of the team and the technical folks to make design choices a reality. The artifacts I created also **became living documents,** getting updated as we talked to more users and NASA staff, rather than just a one and done deal.

  This project also taught me the importance of compromise for the sake of building the right product for the target users, rather than simply defaulting to conventional best practices. Ultimately the users are who need to trust the product and feel like it's improving their workflows. This is achieved by leading with mutual understanding and constantly checking in with the client and their business objectives.

  If I'd had more time on the project, I would have run more usability tests on the completed product to ensure that what we discussed during design and prototyping met user expectations with real data and deadlines. I would have also **run time-on-task tests** comparing the legacy EHB and the redesigned ProSAMS on key tasks, showing where things improved and where they still needed refinement. **SUS scores from the start** of the project and after the initial redesigns would have helped show impact and gauge user confidence.
---