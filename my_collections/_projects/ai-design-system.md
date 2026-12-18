---
title: B2B Healthcare Data Management Platform
number: 3
position: Sole UI/UX Designer
role: Sole designer; led design system and AI prototyping
client: Healthcare tech company (confidential)
users: Healthcare organization administrators, data operations staff, front-desk office employees, integration specialists
team: Product leadership, engineering team, sole UI/UX designer
short_desc: Created a design system from scratch that sped up prototyping and made workflows feel consistent across the product.
hero-img: design-system-hero.png
year: 2025-2026
home-position: 'a'
strategic: |
  Predictable, standardized UI components give engineering a set place to start on for feature development. New features following uniform UI patterns would speed up the product lifecycle by integrating directly with AI builder tools, so less time is spent on aesthetics and more on improved functionality for end-users.
impact: | 
  **250+ design tokens and about 60 Figma components,** a Storybook React library, and a documentation site adopted by the full five-person engineering team. Faster development freed product development time for exploring new features, adding more value to customers' subscriptions.
tags: [Design System, AI Prototyping, Healthcare, Web Application]
layout: case-study
callout: As the sole UI/UX designer on a B2B SaaS healthcare data platform, I built the product's first design system from the ground up, including design tokens, a Storybook component library, and a documentation site, and used AI tools to turn Figma designs into working code prototypes.
context: Built a consistent design system for a product that had no formal components, giving product and engineering a shared foundation and users a more predictable experience.

background: |
  The platform helps healthcare organizations manage complex data workflows, including user management, document processing, audit logging, and integration channels. When I joined, screens had been built one at a time with little to no shared patterns, and the user experience was described as **feeling disjointed** by the product team.

  After running heuristic reviews of existing and in-progress designs, I went to my manager and made the case for a design system to **fix those inconsistencies** and improve developer hand-off. I got buy-in, then coordinated hosting for Storybook and the documentation site, set up Style Dictionary to generate tokens, and planned the rollout with engineering.
outcome: |
  Prototyping **new screens and workflows went from days to hours**, since new work started from shared tokens and components instead of a blank page. Workflows that once felt disconnected now share consistent patterns for navigation, forms, permissions, and errors. The design system also gave us room to explore new feature opportunities with product teams, testing ideas as working prototypes before committing engineering time.

process:
    - phase: Heuristic reviews and gaps in the current system
      description: |
        I started by auditing the existing product with heuristic reviews, looking at the current patterns in use and noting where similar tasks behaved differently from screen to screen. I paired that with feedback from the product team, who worked directly with users during setup, about where workflows or features broke down.

        Afterwards, I did research on how to build the system using Claude Code, leveraging my existing knowledge of design system best practices with the speed and agentic capabilities of an AI-driven process.
      findings:
        - Modals were opening on top of modals, features like uploading and using document processing tools were different from screen to screen, and these inconsistencies added up over time.
        - Admin-level privileges could be **accidentally disabled and needed help desk interventions** to re-enable.
        - Filter functionality **drifted in consistency** from table to table; overall functions and controls needed to be in more predictable places.
        - There was no dark mode or defined color palette that engineering could easily pull from for new components.
      image1: "/assets/images/case-study/ai-design-system/process.png"
      image1alt: "Illustrative audit board grouping inconsistent buttons, form fields, and error messages found across product screens"
    - phase: Establishing the foundations
      description: |
        I defined the design system's tokens first so they could live in both Figma and code: a base-8 spacing scale, a type scale with four heading levels, and a color palette with semantic naming for states like success, warning, and error. 
        
        Naming conventions were set up front so **new tokens and components would stay consistent** as the system grew.
      findings:
        - Encoding design decisions as tokens instead of one-off, primitive values meant a single change in the system updated every screen that used it.
        - Accessibility was built into the foundations, with **color pairings checked for WCAG 2.1 AA contrast** and focus states defined within the tokens.
        - Clear naming **made it easier for engineers,** and the AI tools they used, to pick the right token instead of improvising.
      image1: "/assets/images/case-study/ai-design-system/foundation-tokens.png"
      image1alt: "Sample design tokens: spacing scale (8–32px), type presets for caption, body, and heading, and semantic color tokens for text, surface, and action."
    - phase: Building components and documentation
      description: |
        I created the component library first in Figma, naming all layers and using Figma variables, and then used Claude Code via Figma's MCP server to build each one as a React component in Storybook. 
        
        After some research, I brought in Style Dictionary and the DTCG (Design Tokens Community Group) JSON format to standardized them across the project. I built a Claude Code skill that **compared Figma tokens against the code library** through Figma's MCP server, logged changes in a history file, and added missing tokens to Style Dictionary, so design and code stayed in sync without manual handoffs. I also **published a documentation site** that explained when and how to use each component. 
        
        Beyond individual components, I documented other design system rules and choices that would guide AI tools during prototyping: voice and tone for content, accessibility considerations, token naming conventions, and spacing guidelines.
      findings:
        - Documenting rules and reasoning, not just components, gave engineers answers to "how should this behave?" instead of just "what does this button look like?"
        - Using the DTCG standard **streamlined the process** for creating reusable CSS variables and, in turn, made them more easily recognized by AI.
        - Working closely with engineering to ensure all new **tokens and components met coding standards** and practices led to better adoption by the full team.
        - Design-to-development **handoffs got faster** because designs and code now shared the same building blocks.
      image1: "/assets/images/case-study/ai-design-system/component-example.png"
      image1alt: "Illustrative component anatomy diagram for a form field, labeling the label, input, helper text, and error state"
      image2: "/assets/images/case-study/ai-design-system/docs-example.png"
      image2alt: "Illustrative documentation page for a sample component, with usage guidelines"
    - phase: Prototyping with AI
      description: |
        Once the design system was in a viable place, I used Claude Code and Figma's MCP server to move designs that were built in Figma into **full, working code prototypes** that also used the real components. 
        
        I tapped engineering leadership to consolidate everything into a monorepo, then organized and linked the files so they ran smoothly. The working prototypes let product and engineering click through complete flows with realistic states and mock data before any production-level work began. The documentation site was also built through a CI deployment process that ran whenever the files were changed.
      findings:
        - Prototypes built using the design system **looked and behaved like the real product,** so feedback was more accurate. I did screen recordings for approval from product managers who didn't have access to our Bitbucket instance. 
        - I reviewed every AI-generated output for **accuracy, consistency with the system,** and accessibility before sharing it.
        - Faster prototyping **let the team test more ideas,** including new feature directions, without tying up engineering time.

lessons: | 
  This was my first start-to-finish project using AI to help write code, generate structured documentation, and build a design token system. I learned the importance of **giving AI structured context** through markdown and JSON files, which kept its output consistent and easier to manage.

  With more time, I'd **run usability tests on current workflows** and on a prototype, measuring and comparing time on task. I'd also compare heuristic evaluations of screens with and without the new design system in place to show product the improvements, or find where more refinement may have been needed.
---