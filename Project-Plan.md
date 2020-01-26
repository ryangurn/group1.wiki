# Cold Call System 
# Software Design Specification

## Authors

| Authors |
| --- |
| A. Archer (aa) - 1/17/2020 |
| R. Gurnick (rg) - 1/23/2020 |

## Project Plan Revision History
| Date | Author | Description |
| --- | --- | --- |
|1/17/2020 | aa  | Created the initial document |
|1/23/2020 | rg | Working on solidifying decision making process |
|1/23/2020 | rg | Working on adding extra specificity to communication procedures. |
|1/23/2020 | rg | Continuing to work on communication and decision processes. In addition to milestones (they need to be more concrete) |


## Project Plan

### Team Organization

Our team will generally organize in the following structure, which will include two or more groups of at most two people with one person from the team reserved to do general oversight. The person with general oversight will be given the extra responsibility of ensuring cohesion of documentation and work for the specific period. We have agreed to organize based on skillsets which will be in flux depending on task assignment. We all look at the tasks presented, and delegate based on skillset and availability during the given week. We have strong connectivity with cloud communication and storage so we can be very mobile and work remotely easily. The goal is no one person feels under or overworked unless we all feel the same. 

Each of our team members is listed below with some things that they are interested in or specialize in, these will generally help determine who works on what.

Ryan Gurnick: Ryan is am comfortable with programming in most languages however, he is not specifically great with GUI's. Ryan is fairly comfortable with writing documentation for programmers or for business people.

Alex Archer: Alex is familiar with a variety of languages with a specialty in software support and maintenance. Alex is very interested in the process of developing applications specifically on the coding side, seeing how things fit together. 

Cory Ingram: Cory is more familiar with C than Python so he is working to adapt to that change. Cory prefers to make games is looking forward to becoming more comfortable with python.

Naser Alkhateri: Naser is comfortable with a variety of programming languages from his experience with academic assignments. So far, he has mainly done console/terminal programming. Naser likes to create reliable code and thus tests it each step of the way to avoid complications.

Sean Wilson: Sean is proficient with programming in python and is interested in programming user interfaces and interactive software. Sean also tends to plan out his own personal projects before writing code.


### Decision Making Considerations

We don’t have a single decision maker. We all use our experience and best judgement collectively to solve a problem reasonably. We have decided that some autonomy is agreeable when we have strong communication tools to ask questions with quick responses or document decisions. 

When we are working through making decisions we will attempt to make decisions based on the following criteria:

_(Most decisions will start out in the non-technical realm and then end up needing some additional technical considerations to be made. Thus this is meant to be a two part process, starting in the non-technical realm with documentation, discussion, and the specific outlined considerations. Then moving to the technical realm and including the additional considerations.)_

**Non Technical Decisions:**
1. How many resources (people, staff hours, equipment, libraries, etc) will be consumed by a modification of process?
2. Will the outcome of the decision provide gain to the end user?
3. What risk/reward will come from implementing the decision.
4. Will making this decision impact any of the previous decisions made?
5. How does this help reinforce the software requirements specification?
6. What changes will be needed within the software design specification to accommodate these adjustments?

**Technical Decisions:**

1. Can a standalone prototype be developed within the specified amount of time?
* Will the standalone prototype even produce significant gain to the user?
2. What change to functionality will be incurred by the decision?
3. What is the risk/reward to the user if the decision is to be made?
4. Impact to expandability in the future.
5. Does this impact coupling of component?
6. Where will this functionality be added and how will that impact cohesion within that component?

### Communication Procedure

We use a project management tool called Asana* and Discord* which is a cloud messenger service. We use Office 365, specifically the cloud versions of Word, Excel and OneDrive to host documents. GitHub will be our preferred code repository.

We as a team have consolidated out communication process to the following.

1. First, as expected most ideas start with conversation * If conversation happens in person we will take notes and continue the conversation via discord.
* If conversation happens online then it will originate in discord for continuity sake.
2. Next, group members needed to be involved will be mentioned using '@<username>' which will trigger a discord notification. 
3. Conversation will ensue and become formalized via Asana by generating a task or set of tasks (We will call this a thread).
4. From there we will monitor the task(s) officially via asana and record progress through there. 
5. All formal decisions will be noted via asana to ensure consistency among team members and to divide work in an equitable way.
6. Team members will be assigned to specific task(s) and will record official progress on the thread within asana.
7. Thread will change states and have tags denoting what state it is currently in. (work in progress, testing, waiting, etc)
8. When completed and integrated as intended the thread will be closed.

In summary, Discord will act as a pseudo real world conversation that takes place asynchronously but allows for all of us to keep track of conversations. Discord will act as an extension of in person interactions allowing them to take place from great distances. Then the information that gets refined from those conversations via discord/in person interactions we will formalize in Asana and track progress from there forward.
 
Asana: https://app.asana.com/ 
Discord: https://discordapp.com/ 
Office365: office.uoregon.edu  

### Milestones

1. Refine on SRS, SDS, Project Plan after attempting to prototype some ideas 
2. Complete revisions to initial SRS, SDS, and Project Plan.  
3. Complete Development, & Testing of IO components  
4. Complete Development, Integration, & Testing of participant data structure. 
5. Complete Development, Integration, & Testing of daily log data structure. 
6. Complete Development, Integration, & Testing of all data structures with the I/O component.  
7. Complete Development, Integration, & Testing of IO + Import & Export Components 
8. Complete Development, Integration, & Testing of components from milestone 2 and the testing component 
9. Complete Development, Integration, & Testing of triggering components 
10. Complete Development, Integration, & Testing of display components (app, roster, reporting, settings, dashboard) 
11. Produce comprehensive testing data set.  
12. Complete full unit and feature testing throughout the application  
13. Bundle the application into an easy installer or app. 
14. Complete user facing documentation.

Groups and group leaders will be delegated before each round of prototyping. (if there will be groupings)

### Project Tracking 

Asana and a provided timesheet should provide all the logistical reporting tools necessary. We use a lot of remote hosting which features tools that automatically track changes. This leaves a tremendous log of who did what when even as we merge work together so we can credit work as necessary. The given leader for a project will be required for logging work for group with an expected hour a week of work collecting, polling for and adding the data to the logs. We are not interested in keeping specific hours, only interested in total hours spent.  

## Build Plan
| # | Build Steps | Date Due | Academic Week |
| - | - | - | - |
| 1 | Setup logistics and tools (Delegate work for SRS, SDS, PP) | ASAP | W1 |
| 2 | Complete initial SRS/SDS/PP | 1/17/20 | W2 |
| 3 | Group decides on initial prototypes (GUI, Console, I/O Logic, etc) | 1/19/20 | W2 Weekend |
| 4 | 1st Round of Prototypes (2-3 prototypes for 2-3 groups) | 1/21/20 @ 5pm | W3 |
| 5 | Group Review of Prototype (Decide next round of prototypes) | 1/21/20 @ 5pm | W3 | 
| 6 | 2nd Round of Prototypes (2-3 more prototypes) | 1/28/20 @ 5pm | W4 |
| 7 | Group Review of Prototypes (Group meeting, figure out last prototype(s) or issues combining) | 1/28/20 @ 5pm | W4 | 
| 8 | Final Prototype Finished | 1/21/20 | W4 | 
| 9 | Punch List Started (assign or delegate) | 1/31/20 | 10 | Final Review (Punch List Completed) | 2/3/20 @2am | W5 |
| 11 | Completed Product | 2/3/20 @10pm | W5 |

## Rationale

### Plan Rationale

We agreed as a group that prototyping would lend itself well to an iterative process. It would also help us break up work into pairs with some sort of leader taking responsibility for the group’s collective progress for the week. Having the elements be developed in isolation and then brought together will help spread some of the knowledge between the working groups. The benefit is in reducing bias for each person to know only a subset of the program as we all work together over a few iterations to link elements together. No individual element is too wildly complicated which should make meeting the deadlines reasonable given the quick time frame.

### Risk Strategies

Our biggest risk is with underestimating the time any given task will take. With that in mind we have doubled our estimated hours needed at every step. The scheduled timeframe is also designed to try and anticipate that. There is hope but no guarantee that we could get ahead of schedule and begin working on the last 10% sooner. There is risk that we could get ahead of schedule and not utilize the extra time because we stick to the earlier schedule and the only prevention is to avoid that mentality.  

We have risks in using cloud systems. We all have the capability to create local hard copies but as a communication tool if office365, asana, or discord were to be disrupted we would have communication issues that might add extra time to resolve. The risk is reduced since the only real consequence would be lost time and these are relatively experienced companies with robust software. We have alternatives like phones and computer labs if things get apocalyptic.  
 
We have risks inherent to group projects. People can get ill, can become overworked in other classes or otherwise overburdened and expectations can change rapidly. We all are reasonable people who understand the challenges and workloads of a student and as such we mitigate this issue by allowing some autonomy with decision making and the ability to work remotely. The responsibility is then not on meeting group schedules but on finishing something analogous to homework. The risks are that this adds an extra burden of communication. Which is hopefully mitigated by having a leader for a project and by having cloud communication tools.