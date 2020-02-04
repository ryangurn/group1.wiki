Authors:

* (Group 1)
* Alex Archer
* Naser Alkhateri
* Ryan Gurnick
* Cory Ingram
* Sean Wilson

Priority credit to:

Ryan Gurnick- 01/23/20  Creation

Alex Archer- 02/03/20 Last Updated

# Cold Call System 

# Software Design Specification

## Authors

| Authors |
| --- |
| A. Archer (aa) - 1/17/2020, 1/27/20, 2/2/20, 2/3/20|
| R. Gurnick (rg) - 1/23/2020 |

## Project Plan Revision History
| Date | Author | Description |
| --- | --- | --- |
|1/17/2020 | aa  | Created the initial document |
|1/23/2020 | rg | Working on solidifying decision making process |
|1/23/2020 | rg | Working on adding extra specificity to communication procedures. |
|1/23/2020 | rg | Continuing to work on communication and decision processes. In addition to milestones (they need to be more concrete) |
|1/27/20 | aa | continuing review work|
|2/2/20 | aa | review prof comment from meeting |
|2/3/20| aa | calendar update |


## Project Plan

### Team Organization

Our team will generally organize in two or more groups of two people with one person from the team reserved for management tasks logistics. The person with oversight will be given the responsibility of ensuring cohesion of documentation and workload for the specific period. We all look at the tasks presented and delegate based on skillset and availability during the given time period. We have strong connectivity with cloud communication and storage so we can be very mobile and work remotely easily. The goal is no one person feels under or overworked unless we all feel the same. 

Since we lack formal job descriptions or titles we refused a hierarchy of that sort. Instead we balance work based on previous experience, interest and ability. Each of our team members is listed below with some things that they are interested in or specialize in. These traits generally help influence who works on what. 

Ryan Gurnick: Ryan is am comfortable with programming in most languages however, he is not specifically great with GUI's. Ryan is fairly comfortable with writing documentation for programmers or for business people. 

Alex Archer: Alex is familiar with a variety of languages with a specialty in software support and maintenance. Alex is very interested in the process of developing applications specifically on the coding side, seeing how things fit together. 

Cory Ingram: Cory is more familiar with C than Python so he is working to adapt to that change. Cory prefers to make games is looking forward to becoming more comfortable with python.

Naser Alkhateri: Naser is comfortable with a variety of programming languages from his experience with academic assignments. So far, he has mainly done console/terminal programming. Naser likes to create reliable code and thus tests it each step of the way to avoid complications.

Sean Wilson: Sean is proficient with programming in python and is interested in programming user interfaces and interactive software. Sean also tends to plan out his own personal projects before writing code.


### Decision Making Considerations

We don’t have a single decision maker. We all use our experience and best judgement collectively to solve a problem reasonably. We have decided that some autonomy is agreeable when we have strong communication tools to ask questions with quick responses or document decisions. We have an odd number of people in the group and so any non-debatable dispute would be solved by a simple vote. 

When we are working through making decisions we will attempt to make decisions based on the following criteria:

_(Most decisions will start out in the non-technical realm and then end up needing some additional technical considerations to be made. Thus this is meant to be a two part process, starting in the non-technical realm with documentation, discussion, and the specific outlined considerations. Then moving to the technical realm and including the additional considerations.)_

<!--- I still have no clue what you are trying to say in the above paragraph. Could be clearer or lead into the following --->

**Non Technical Decisions:**
1. How many resources (people, staff hours, equipment, etc;) will be consumed by a modification?
2. Will the outcome of the decision benefit the end user?
3. What are the risks and rewards of implementing the decision? 
4. Will making this decision impact any of the previous decisions made? (Will it create backwork?)
5. How does this help reinforce the software requirements specifications (SRS)?
6. What changes will be needed within the software design specification (SDS)?

**Technical Decisions:**

1. Can a standalone prototype be developed within the given time?  
<!-- Why wouldn't above and below be non technical? Its a logistics question -->
2. Will the standalone prototype produce significant benefits to the user?
3. What change to functionality will be mandated by the decision?
4. What are the risks and rewards to the user?
5. What is the impact to future maintenance or development?
<!-- Above (5). I interpreted it to mean "what work is created or alleviated and does this decision close or open doors? -->
6. Does this impact how components are linked together or interact?
7. Where in the software will this functionality be added and how will that impact that component and it's linked elements?

### Communication Procedure

We use a project management tool called Asana* and Discord* which is a cloud messenger service. We use Office 365, specifically the cloud versions of Word, Excel and OneDrive to host documents. GitHub will be our preferred code repository and used for code reviews.

We as a team have consolidated out communication process to the following.

1. First we expect most ideas to start with conversation. 
  * If conversation happens in person we will take notes and continue the conversation online with Discord.
  * Online conversation that didn't originate in discord should be copied into or noted in Discord for logstics.
2. Group members involved will be mentioned using '@<username>' which will trigger a Discord notification.
    *Discord notifications will send to their PC and Phone immediately in a manner similar to a text message.  
3. If necessary the conversation will ensue and become formalized via Asana by generating a task or set of tasks which we call a thread. Many tasks will not make it to Asana to their their brief nature.
4. We monitor the task(s) and their progress officially via Asana or through discord communications. 
5. All formal decisions will be noted via Asana and Discord to ensure consistency among team members and to divide work in an equitable way.
6. Team members will be assigned to specific task(s) if necessary and will record official progress on the thread within Asana and a cloud housted time sheet.
7. The Asana thread will change states and have tags denoting what state it is currently in. 
  * Things like work in progress, testing, waiting, etc;
8. When completed and integrated as intended the thread will be closed.

In summary, Discord will act as real time conversation that takes place asynchronously but allows for all of us to keep track of conversations. Discord will act as an extension of in person interactions allowing them to take place from great distances by providing text and voice communication. Then the information that gets refined from those conversations via discord and in person interactions is formalized in Asana and progress is tracked from there.

Asana: https://app.asana.com/ 
Discord: https://discordapp.com/ 
Office365: office.uoregon.edu  

### Milestones

1. Refine on SRS, SDS, Project Plan after attempting to prototype some ideas 
2. Complete revisions to initial SRS, SDS, and Project Plan.  
2. Complete Roster and Student data structure prototype
3. Complete StudentQueue prototype
4. Complete GUI framework prototype
5. Complete Roster I/O components to read CSV/TSV into Student Objects.
6. Complete Development, Integration, & Testing of StudentQueue data structure with Import & Export components. 
8. Complete Development, Integration, & Testing of GUI framework.
9. Complete Development, Integration, of Display Manager, Roster and StudentQueue elements.
10. Complete user configuration options
11. Drafts of SRS/SDS/PP   
14. Complete Class Required Documentation (User Manual, Readme, Install)
15. Final Check off and Turn In
16. Pizza party.

If there will be groupings the groups and group leaders will be delegated before each round of prototyping.

### Project Tracking 

Asana and a provided timesheet should provide all the logistical reporting tools necessary. We use a lot of remote hosting which features tools that automatically track changes. This leaves a tremendous log of who did what when even as we merge work together so we can credit work as necessary. The given leader for a project will be required for logging work for group with an expected hour a week of work collecting, polling for and adding the data to the logs. We are not interested in keeping specific hours only in total hours spent.  

## Build Plan
| # | Build Steps | Date Due | Academic Week |
| - | - | - | - |
| 1 | Setup logistics and tools (Delegate work for SRS, SDS, PP) | ASAP | W1 |
| 2 | Complete initial SRS/SDS/PP | 1/17/20 | W2 |
| 3 | Group decides on initial prototypes (GUI, Console, I/O Logic, etc) | 1/19/20 | W2 Weekend |
| 4 | 1st Round of Prototypes (2-3 prototypes for 2-3 groups) | 1/21/20 @ 5pm | W3 |
| 5 | Group Review of Prototype (Decide next round of prototypes) | 1/21/20 @ 5pm | W3 |
| 6 | 2nd Round of Prototypes (2-3 more prototypes) | 1/28/20 @ 5pm | W4 |
| 7 | Group Review of all framework Prototypes (Group meeting, figure out last prototype(s) or issues combining) | 1/28/20 @ 5pm | W4 |
| 8 | Confirm Roster, Display Manager and StudentQueue are integrated | 1/30 | W4 |
| 9 | Add user accessibility features (Configuration manager) | 1/31 | W4 |
| 10 | Compare source code to SRS | 2/1 | W4
| 11 | Final Prototype Finished and reviewed | 2/1/20 | W4 | 
| 12 | Punch List Started | 2/1/20 | W4 |
| 13 | Final Review (Punch List Completed) | 2/2/20 | W5 |
| 14 | Monday Fires to Put out | 2/3/20 by 6:00 pm | W5 |
| 15 | Final Review | 2/3/20 by 8:00 | W5 |
| 16 | Completed Product | 2/3/20 by 10pm | W5 |

## Rationale

### Plan Rationale

We agreed as a group that prototyping would lend itself well to an iterative process. It would also help us break up work into pairs with some sort of leader taking responsibility for the group’s collective progress for the week. Having the elements be developed in isolation and then brought together will help spread some of the knowledge between the working groups. The benefit is in reducing bias for each person to know only a subset of the program as we all work together over a few iterations to link elements together. No individual element is too wildly complicated which should make meeting the deadlines reasonable given the quick time frame.

### Risk Strategies

Our biggest risk is with underestimating the time any given task will take. With that in mind we have doubled our estimated hours needed at every step. The scheduled timeframe is also designed to try and anticipate that. There is hope but no guarantee that we could get ahead of schedule and begin working on the last 10% sooner. There is risk that we could get ahead of schedule and not utilize the extra time because we stick to the earlier schedule and the only prevention is to avoid that mentality.  

We have risks in using cloud systems. We all have the capability to create local hard copies but as a communication tool if office365, asana, or discord were to be disrupted we would have communication issues that might add extra time to resolve. The risk is reduced since the only real consequence would be lost time and these are relatively experienced companies with robust software. We have alternatives like phones and computer labs if things get apocalyptic.  

We have risks inherent to group projects. People can get ill, can become overworked in other classes or otherwise overburdened and expectations can change rapidly. We all are reasonable people who understand the challenges and workloads of a student and as such we mitigate this issue by allowing some autonomy with decision making and the ability to work remotely. The responsibility is then not on meeting group schedules but on finishing something analogous to homework. The risks are that this adds an extra burden of communication. Which is hopefully mitigated by having a leader for a project and by having cloud communication tools.