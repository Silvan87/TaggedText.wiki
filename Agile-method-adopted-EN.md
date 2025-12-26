[![en](https://img.shields.io/badge/lang-en-blue.svg)](https://github.com/Silvan87/TaggedText/wiki/Agile-method-adopted-EN)
[![it](https://img.shields.io/badge/lang-it-green.svg)](https://github.com/Silvan87/TaggedText/wiki/Agile-method-adopted-IT)

# Agile Scrum

The software development method referenced in this project is [Agile Scrum](https://scrumguides.org/scrum-guide.html), which has been customized to meet the voluntary and therefore discontinuous nature of this project. On this occasion, I am progressively defining an agile method to support the development of future projects as well. I hope it will be useful for anyone looking for a suitable method to carry out their projects in their free time.

Before delving into the customizations, I will illustrate the Agile Scrum method in its best-known and most widespread form.

## Introduction

The principles of agile methods emerged independently and simultaneously in many large companies as early as the 1980s. And symbolically, the [Agile Manifesto](https://agilemanifesto.org/principles.html) was published in 2001. It is not a precise methodology, but a software development philosophy that would influence many methodologies considered agile. Summarizing the 12 principles of the manifesto, it emerges the importance of putting the customer at the center. The "waterfall" development method is implicitly rejected to accommodate requirement changes during the project, thus development is carried out in cycles of short releases. This makes it necessary to have frequent meetings between the client, analysts, developers, and testers. The priority is working software, and the focus is on process optimization, for which the self-organizing team regularly reflects with the goal of continuous improvement.

The most famous and widespread implementation of agile principles is Agile Scrum, which was also adopted in this project, although with some customizations. The adoption was in fact formal and organizational, given that the client, analyst, developer, and tester were the same person. Nevertheless, there are advantages to putting oneself in the shoes of different roles and producing _user stories_ to plan work and define priorities, analyze the problem and solutions, write code that must satisfy _E2E tests_, and finally use the software as an end user to discover new needs, defects, and aspects not yet covered by the tests.

The term _scrum_ is taken from a phase in the game of rugby where the teams pack down into an ordered scrum and try to gain possession of the ball. This metaphor inspires the idea of working "shoulder to shoulder", meaning communicating frequently to achieve the common goal, which in the case of software development is to deliver a working release. This scrum dynamically coordinates to respond to the opponent's pressure, hence the principle of a self-organizing team.

## Remote Dashboard

Agile Scrum is a framework that defines roles, rules, events, and artifacts to make software development sustainable even for complex products. The software created here is not a complex product, but one of the intentions was to offer an educational example of how Agile Scrum works in practice, or at least a customization of it, and starting with relatively simple software makes it easier to understand. It should also be noted that every company customizes this method according to its own needs.

The _user stories_ (from now on US) are organized and shared with the team through an online platform. One of the most famous is [Jira](https://www.atlassian.com/software/jira), but also [Polarion ALM](https://polarion.plm.automation.siemens.com/products/polarion-alm), and there are also proprietary company solutions. These platforms must manage many types of artifacts: user stories, defect tickets, requirements documentation, sub-tasks, test descriptions and outcomes, etc. A generic concept that abstracts all these "tickets" is the _work item_. Based on the project, it is decided which types of work items to create, what to call them, what fields they must present, which ones must be mandatory, etc. Other tools related to agile principles can be integrated (e.g., Kanban), or some events can be simplified for small teams.

These platforms allow for the creation of useful links between work items that express dependencies, parent contexts, or other relationships. Furthermore, the various types of work items are often grouped into categories. For example, we have already seen that all the user stories to be developed are contained in the product backlog, and from sprint to sprint, a subset of user stories will become part of the sprint backlog. We can have a history of all sprints and an archive of completed user stories.

## Sprint concept

Software development occurs through small, incremental releases, so that new features developed are tested and brought into production, meaning they are used by the end user. Based on customer feedback, it will be possible to enhance appreciated features or take new directions; this is part of the dynamic adaptation to market needs. This cycle of planning, development, testing, and release is called a _sprint_. Each sprint has a predefined duration because the goal is to make development _time-boxed_, that is, contained within defined periods. In most cases, it lasts 2 weeks, but it can generally be customized from 1 week to 1 month.

Although there is a commitment to keeping sprints _time-boxed_, even in corporate environments, there can be many complications that cause estimated delivery times to slip. The reasons vary among many possibilities: underestimation of problems that prove to be more complex as they are tackled; third-party services that were supposed to be ready because they were "time-boxed" themselves, but then are not; disruptions in test environments that slow down work; demanding requests from the business side, which must keep up with the competition and can hardly foresee all the technical implications at the lower levels; APIs documented for use during the sprint, but when it's time to use them, implementation defects emerge, and it's no longer clear whether the documentation or the implementation needs correcting until the analyst, usually from an external team, resolves the issue; and other unlisted reasons, without any claim of being exhaustive, since even if we tried, there will always be something that can surprise the team.

Despite these difficulties, often present in a real-world context, an attempt is made to estimate the effort required to develop each _user story_. But before delving into the details of estimation, let's look more closely at how a sprint is structured. The _sprint_ begins with sprint planning, followed by a development period with moments to revisit the plan by interacting with the client. Development will be followed by testing and, as a concluding event, the achieved result will be shown to the client and released into the most suitable environment.

## Sprint planning

Everything starts with the client or _product owner_, or a representative who conveys their requests. These requests must be broken down into minimal features to be described in a _user story_. User stories can be numerous and are collected in a log of product stories, the _product backlog_. In this log, the stories can be ordered by their priority by the product owner, who primarily takes care of the product backlog, but the development team is also involved in it during subsequent _backlog refinement_ events.

During sprint planning, the entire team together with the product owner (from now on PO) decide which US to complete in the sprint that has just begun. Thus, some US are moved from the product backlog to the _sprint backlog_. Sprint planning essentially consists of defining the sprint backlog. The estimates of the US are further updated, the complexity of each US is assessed, and, if necessary, they are broken down into additional, simpler US. Prerequisites and possible blockers are evaluated for each US. Before the event or during it, all participants should read the US proposed by the PO so they can determine whether they are clear or if they will need to ask some questions to fill in any points left uncovered or ambiguous.

### Planning Poker

To determine how many US should be included in the _sprint backlog_, although there will already be a proposal from the PO, the US must be estimated. The estimate is approximate and comes with a margin of uncertainty. One of the most widely used techniques is "Planning Poker." Each developer, without communicating it to anyone, forms an idea of the complexity of the US and chooses a number that approximately quantifies this complexity. When all developers have chosen a number — usually placed on the back of a virtual card — all the cards are revealed. The more similar the estimates, the more likely it is that the actual effort of that US is being captured. If, instead, there are conflicting numbers or all the estimates are very divergent, then a discussion is held, expressing the reasons for one’s choice, better evaluating difficulties or facilitators, and the estimate is repeated until it becomes more consistent. Ideally, there should be unanimous agreement on the final estimate to assign to a US; since it is not a critical matter, this agreement is generally reached, usually rounding the estimate up.

More specifically, the numbers chosen for the estimate are part of the Fibonacci sequence (e.g., 1, 2, 3, 5, 8, 13, 21...), sometimes with further approximations. The reason is due to the difficulty of estimation: if the choice were gradual, it would be hard to add one point more or less given the halo of uncertainty that always accompanies US. Therefore, jumps with an exponential trend are preferred (each number repeats itself and a little more than its half). This makes it easier to compare the previous step with the next, even though it reinforces the sense of uncertainty about the time it will actually take. Moreover, this score is not directly related to the hours of work required. Indicatively, with the first sprints, one experimentally observes how many _story points_ the team manages to cover. These story points are the total points from the sum of all the US completed in a sprint and also represent the team’s capacity to complete US. Once this value has been defined (and can be revised over time), for each sprint, enough US are chosen to reach that maximum score or just below.

### Writing User Stories

The title of a US must be descriptive and answer three questions: what role is the US targeting? what new action should be possible? what goal or value is intended to be achieved? Here’s an example: As an app user, I would like to transfer notes from the laptop to the smartphone via Bluetooth, so I don’t have to rely on an Internet connection or cloud storage.

US are almost always classified based on the _feature_ (product characteristic) they refer to. Moreover, multiple features can be grouped under a so-called _epic_. These categorizations aren’t strictly necessary but depend on the size and complexity of the project.

Moving on to the US description, it will delve into the details of the request; there might be a sketch of the user interface to be developed or a link to API documentation or other useful material. Usually, links are collected in separate fields with a description of the connection (link to a prerequisite, link to a known defect, link to more extensive documentation, etc.). Typically, a field is dedicated to indicating the priority of the US, and in any case, the order in which US are inserted into the sprint backlog follows the criterion that earlier items take precedence over those further down. Other useful (and automatic) time-related data include the creation of the US, when it will be closed or resolved or completed (each team has its own preferred terminology). Furthermore, we’ll see the user who created the US — almost always the PO, though for defects it might be a developer or tester; generally, various work items are created by users in different roles, and there will be a field indicating the creator of the work item.

Assigning the US is very important; during sprint planning, developers and testers will take charge of the various US and their subtasks. The US will already be categorized by feature and epic. Finally, it may have special links to other work items representing subtasks. Ideally, a US, even if it can be broken down, will entail a series of subtasks that must all be completed for the US to be considered finished. Both the US and its subtasks, like every work item, will have a field for tracking progress. Statuses are customized based on the type of work item and the team’s preferences. Examples of status include: Draft, Ready for development, In development, To be reviewed, Under review, To be tested, Under test, To be released, Done, Suspended, Blocked.

### Subtasks

Depending on the project, it is decided which subtasks or simply tasks (in English _sub-task_ or _task_) should always be present in a US. This allows more precise control over the progress of the US. The most frequent tasks include: US implementation; Creation of Unit Tests with X% coverage; Writing of E2E tests (to be executed manually or automated if possible); Code review by expert developers; Positive outcome of newly written tests and existing automated regression tests; Final presentation of the work and acceptance by the PO. Some tasks may be considered implicit and omitted at the team's discretion.

## Development or Implementation

Once sprint planning is completed — which can last 2 to 4 hours — all team members will have tasks to carry out, and the process moves on to the _development_ (or implementation) of the US. A brief event, ideally lasting 15 minutes, is the _daily scrum_, typically held early in the day, where each team member shares what they did yesterday, what they will do today, and whether there are any obstacles to be discussed to speed up their resolution. The team itself can decide what is appropriate to report in the daily scrum.

During work, additional questions, doubts, or unforeseen complications may arise. Team members may be in direct contact with the PO to resolve quick issues or, in any case, depending on the cadence determined for the project, there will be a meeting with the PO to prepare future US — this meeting is known as _backlog refinement_.

## Backlog Refinement

Since US are mainly moved from the product backlog to the sprint backlog, they must already be nearly ready. So, following a priority set by the PO, the team begins reviewing future US, asking questions to complete any missing information, then estimating the US, potentially breaking them down into simpler US, and also reorganizing the product backlog by removing any US that are no longer necessary. Backlog refinement typically occurs once or twice a week.

At the beginning of this meeting, further questions may be asked about the US currently under development. Only in rare cases might there be a need to acknowledge a blocker and replace some US with others, or postpone US to the next sprint if they turn out to be more complex than expected. In Agile Scrum practice, this should never happen, as it compromises the ongoing sprint, but it is not impossible.

## Sprint Review

At the end of the development phase — which involves some backlog refinement events — when all US have been developed and tested, there is a concluding event called _sprint review_, where the work completed is shown to the PO for final acceptance. The event is attended by the entire team and, in addition to the PO, by other stakeholders who are interested in the progress of the feature or epic.

## Retrospective

Typically held before the new sprint planning and after the sprint review, the _retrospective_ is a highly important event whose effectiveness depends on the responsible engagement of each team member. The team analyzes allocated resources, tools, processes, specific issues the current project may be facing, or any concern a member feels is worth raising. To avoid discouraging team members, it's essential to emphasize that all feedback is welcome — judgments and pride must be set aside to embrace the opportunity for an honest assessment of how things are going and how they could improve. It’s a moment of growth for the team, aiming to maximize learning from each sprint experience, and an occasion to revise, refine, and adapt the methodology to the specific needs of the team and project.

This wraps up the cycle, whose unit is a sprint, allowing a new sprint planning phase to begin. Further aspects could be explored—such as testing and production environments, managing test automation, the percentage of code that should be covered by unit tests, a broader overview of complementary tools for Agile Scrum, main approaches for setting up a retrospective, and a deeper focus on continuous flows (continuous integration, continuous delivery, continuous release). However, everything covered so far is sufficient to offer a clear and practical understanding of how to use Agile Scrum. One final and crucial role that hasn’t yet been introduced is that of the _Scrum Master_.

## Scrum Master

A person, the _Scrum Master_, is tasked with helping the team apply the Scrum method effectively and relieving other members from any burden unrelated to their specific role in ensuring each sprint’s success. Thus, they handle planning the events, presenting them, managing communication timing among participants, taking note of emerging issues to resolve technical or bureaucratic problems, assisting the PO in keeping the product backlog organized, mediating and resolving potential internal team conflicts, and helping each member improve their integration and engagement within the Agile Scrum methodology.

# Slow Agile Scrum

## Introduction

The customization I've made to Agile Scrum primarily consists of removing the _time-boxed_ requirement from the sprint. Thus, user story estimation no longer takes place and quality is prioritized over delivery speed. I realized this approach fully aligns with the [Slow philosophy](https://en.wikipedia.org/wiki/Slow_movement), and I decided to name this variant of the method _Slow Agile Scrum_. Combining the concepts of slowness and agility may seem contradictory, but what they refer to is actually compatible. _Slow_ means taking the necessary time to achieve a high level of quality without imposing deadlines, and also reflects a voluntary or free development context where progress happens as availability allows. _Agile_, on the other hand, stands for process and resource flexibility in pursuit of the goal, and should not be misunderstood as a synonym for “fast.”

## Local Dashboard

To support this method, instead of relying on external servers, I created a dashboard in a local HTML file that’s easily integrable into any project. This tool is available on GitHub at [Scrum Local Dashboard](https://github.com/Silvan87/ScrumLocalDashboard), and for the specific case in question it has been placed in the [docs folder](https://github.com/Silvan87/TaggedText/tree/master/docs).

## Slow Sprint

The project was carried out during free time, and therefore irregularly with long pauses. Sprints in Slow Agile Scrum are not time-bound, yet the sprint can still be recognized more as a logical flow than as time-based events. Indeed, there was always a planning phase with the writing of _user stories_. Then, a number of work items (often user stories) were tackled simultaneously, with immediately actionable subtasks assigned, followed by a development phase. Toward the end of the sprint, there was more testing activity to verify regressions, and finally, a new remote version was released so it would be publicly available. If the software is usable and useful in some context, the opportunity can be taken to better understand its behavior and reliability in actual practice.

One might consider applying Kanban monitoring to the duration of an activity in a Slow Sprint, given that Scrum and Kanban often complement each other. This would be consistent in a context where project work hours are constant over time, but in a project progressing inconsistently, it would generate significant inconsistencies in duration across activities, even those of the same type, monitored in this way. Therefore, a more predictable and defined concept of _slow_ cannot be achieved.

## Sprint Planning

Almost every US involves documentation updates, code development, and the creation of new tests for recent developments—along with a successful test outcome. However, needs often arise such as code refactoring requested by developers, bugs that must be fixed, additional tests that were initially overlooked, or specific documentation updates. Ideally, a US should cover all relevant aspects, but realistically, something is always missed. Therefore, user stories must coexist with other work items, especially defects (bugs) that need fixing. It's very important to highlight that not only the PO creates items on the shared board—anyone should be able to create items to bring to everyone's attention. This reflects the _Agile_ philosophy. Only a developer can point out the need for refactoring certain parts of the code. More often, a tester may notice the need for additional tests to monitor regressions, and may open bugs that need fixing. Consequently, the client won't see only their items in the Product Backlog, but everyone's contributions—and can decide their priority, postpone them temporarily, or include them in the next sprint.

### User Stories

Using the more abstract concept of _work item_, I created items for code refactoring, bug fixing, additional testing, documentation updates, and user manual additions. Each work item shares a common structure: type of item (from the ones just listed), priority, creator’s name and role, title, extended description, creation date, start and end date, and a checklist.

User stories weren't grouped under features or epics because the project's scale was small and it didn’t offer meaningful benefit, but this can easily be added to Slow Agile Scrum and thus to the supporting tool.

The title follows two recommended stylistic elements for US titles: (1) the point of view of the requester (e.g., "As a content creator..."), which is auto-filled based on the role selected for the creator, and (2) the objective or issue to address. I chose not to include the third part—the value to be gained—because I consider it redundant or overly verbose.

### Vision

To compensate for the lack of this third quality in US titles, there is a _Vision_ page in the _Software Analysis_ dashboard describing the medium and long-term goal that guides the software’s development. It keeps in focus the value being pursued across the chain of user stories. This page could also include a _roadmap_, though I didn’t find it necessary for this particular project. A roadmap summarizes both major milestones achieved through past development and those targeted for the future.

### Subtasks

The checklist within each work item clearly outlines all the subtasks that need to be completed for the item to be considered done. These subtasks can include tests, documentation updates, or other actions, but that doesn’t mean a new work item must be created for each one. Subtasks can be assigned to a specific person, including their role. Although I developed this tool as a full stack developer, it’s useful to visualize the different roles involved in completing tasks. This offers a framework for handing off work to collaborators, which is essential in open-source software development.

## Retrospective

The retrospective is also part of this project. It definitely adds more value in a team setting, but even when working solo, after every distributable release — that is, at the end of each sprint — one can reflect on the method being used, the tools, encountered challenges, what worked well, and so on. Based on this experience, the workflow can be further refined. I didn’t originally envision Slow Agile Scrum as the ideal approach for this project, nor did I have Scrum Local Dashboard ready to use. But through reflection (in full Slow philosophy), I gradually equipped myself with these conceptual and software tools during the journey. I will keep doing these retrospectives at every milestone to uncover new strategies and tools that make future work more productive.

## Everyone Scrum Master

The Scrum Master role is absent in Slow Agile Scrum. In practice, everyone must act as a Scrum Master — fully aware of the methodology. In volunteer-based work, it’s unlikely to have someone dedicated to logistical and organizational concerns. In a collaborative team setting, dialogue among members should offer mutual support toward reaching the shared goal.