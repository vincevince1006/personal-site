---
title: SBA-SBIR (Small Business Innovation Research) Data Reporting Portal
number: 5
position: Designer, Researcher, Development
role: UI/UX Designer, research, front-end developer
users: Small business owners, federal data analysts, SBA administrative staff 
short_desc: Built a reporting tool for a $4B program and 6,000+ awards; help desk requests about finding data dropped significantly. 
hero-img: sba-app-hero.png
year: 2022-2025
home-position: 'd'
tags: [UI Design, Web Application, Angular, Sensitive Data]
layout: case-study
background: I helped make the SBIR-STTR grant management software easier for businesses and federal agencies to track their dollar amounts, solicit funding opportunities, and visualize the success of their grants and awards.
outcome: Managed the design overhaul of an enterprise-level application that collects mission-critical SBA data for Congressional reports.
strategic: |
  Accurate, consistent, easy-to-submit data protects the program's accountability and helps show its impact to lawmakers. The value of the program that's communicated to lawmakers dictates it's funding for future award cycles.
impact: Redesigned an enterprise portal used by federal staff and 6,000+ funded businesses, bringing it onto USWDS with consistent patterns and clear navigation. After launch, help desk requests about finding data dropped significantly. Led requirements and design for about a year after the UX researcher left, and built Section 508-compliant HTML/SCSS components for the Angular application.

client: U.S. Small Business Administration (SBA)

background: |
    In 2021, the total amount distributed was around **$4 Billion** from over **6,000 awards**. This application manages the collection and display of award data to help businesses see their overall project funding and track commercialization. This same data is then reported to Congress to lobby for additional program funding.
outcome: | 
    Federal users now complete annual reports more efficiently and before the imposed deadlines, showing an improvement since the system's modernization. Help desk requests from firms trying to find their data in the UI have dropped significantly as well. Users **now focus on figuring out the right data to upload** rather than struggling with the upload process itself, which is a marked reduction in complexity.
process: 
    - phase: Stakeholder discovery sessions
      description: | 
        Agencies and SBA wanted to preserve the current functionality of the SBA portal, but **modernize the design and make it easier to track** key data points. 
        
        We met with stakeholders to gather their wishlist of features, expectations for the modernization, and cohesion with other SBA products. Our team soon found out we had a unique situation: our client was a primary user of this system, in addition to small business owners and internal federal agency staff.
      findings:
        - The legacy system didn't follow consistent design patterns or have **intuitive places to do financial reporting** and solicit funding awards
        - Data was inconsistently collected across multiple federal agency APIs. 
        - Huge value adds for the new product would be **implementing a standard UI system,** and providing better navigational landmarks so users didn't feel lost. 
        - There was certainly frustration around **the question of "where am I?".**
      image1: "/assets/images/case-study/sba-portal/agency-dash.png"
      image1alt: "SBIR.gov Agency Upload Portal with file upload options for topics, awards and proposals, and additional obligations, followed by a list of recent uploads and their status"
      image2: "/assets/images/case-study/sba-portal/question-sample.png"
      image2alt: "SBIR portal registration form with radio button questions on ownership and control and company size, and a registration checklist"      

    - phase: Ideation workshops
      description: | 
        We imagined a new system aligned with both the United States Web Design System (USWDS) framework and that had **less ambiguous UI patterns.** In addition, we crafted journey maps and worked with our business analysts to **capture what the current system did,** and how to best replicate it in the new one. 
        
        Constraints were evident in our resource allocation; engineers would be doing front-end development while building new APIs and search appliances for the refreshed main website (sbir.gov), so they were a big part of the conversations to inform our design choices and timeline.
      findings: 
        - Policy, agency-wide branding guidance, and **federal plain language standards** would be a big factor in our design decisions. 
        - The journey maps revealed solicitation development, and getting data ready for reporting, was a lengthy process. We would need to **partner with the client** to refine the requirements and cut through ambiguity.  
        - We had to be mindful of how much our design requests deviated from what USWDS could do out-of-the-box due to **engineering resource constraints.**
      image1: "/assets/images/case-study/sba-portal/admin-diagram.png"
      image1alt: "Digital whiteboard of administration page flows"
      image2: "/assets/images/case-study/sba-portal/award-timeline-diagram.png"
      image2alt: "Digital whiteboard of award timeline page look and feel"
    - phase: Building a new UI
      description: | 
        I spearheaded moving the project into Figma from Axure, and was  able to **evangelize the concept of a design system** to the product team. For future enhancements, I suggested directly integrating the Figma components with a front-end build process and other AI enhancements for quicker prototyping. The researcher also left the team, so for about a year I took over requirements gathering alongside our business analyst for future enhancements and design choices.
      findings:
        - USWDS guided our initial decisions on the overall design, with customizations specific for SBA. 
        - We needed to **include engineers early on** in the prototypes and before going to the client for less ambiguity on development capabilities and product timeline. 
        - Shipping features quickly on a strict budget was a challenge. This project taught me **how to better negotiate features for priority,** and calculate trade-offs in a fast-paced sprint cadence.
      image1: "/assets/images/case-study/sba-portal/award-listing.png"
      image1alt: "Annual report award listing step showing filters for title, tracking number, contract number, phase, and obligation, with a list of awards marked as included"
      image2: "/assets/images/case-study/sba-portal/include-exclude.png"
      image2alt: "Annual report award timeline step with Phase I and Phase II timing metrics, each with a button to exclude or include awards"
    - phase: Taking ownership of code
      description: | 
        In addition to my design duties I also **wrote front-end component code** alongside an engineer to increase efficiencies. This was in a CI environment with a well-documented Git process, and I seamlessly integrated with the engineering workflow. 
        
        I was requested to take ownership of the HTML/SCSS semantics to ensure the interface is Section 508 compliant, has re-usable components, and matches the agreed upon mockups that QA testers use for validations. 
      findings: 
      - The culture shift for engineers to get used to USWDS was a new challenge, requiring **design diplomacy on my end and providing tutorials** on how the design components worked and should be used.
      - To meet our deadlines and keep the project on track budget-wise, I increased productivity by **writing static front-end html/css components** for integration by our engineers with the Angular application.
      - I got engineers **thinking more about design systems** and the importance they have on product launch successes.

lessons: | 
  Long-running projects with policy considerations need clear goals agreed upon with product leaders. Drift is a constant risk as project leadership changes, technology stacks shift, and new team members join. Midway through, leadership on the contractor side changed, and we had to bring the new leads up to speed on product goals and what the client wanted, and agree again on how we'd split the work between Drupal and Angular. It briefly slowed us down, but **design stayed as the steady part** of the project in our client's eyes, because they were already happy with the rebrand and USWDS-based interfaces.

  In the future on a project with a longer timeline like this one, I would've done **more benchmark studies** based on what users are doing in a typical award cycle, since the redesign lapsed over quite a few of them. We released in phases so each one's taskflows could've been compared to show improvements, or gaps. In addition, getting out in front of SBA staff in the field at conferences would've been a nice addition to research, and to judge overall satisfaction with the redesign.
---

