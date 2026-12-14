A1 >  FDE vs Ticket-Taker
FDE ->
 (1) Responsibe for end to end outcome, Goes to the client, interviews and observes, and asks why before building and taking feedback while building.

 (2) They Focus on the real business problem like - trucks off road for 4.5 days, repeat repairs at 27%

 (3) Accorind to them work done means finding the best solution and business improveness.

Ticker Taker ->
 (1) Simply Receives reported problems they dont understand the problems. Works from a written ticket and builds exactly what it says.

 (2) They Foucs on the request like Capture a photo and upload it to the whatsapp or app.

 (3) According to them work donem means features shipped.

 A2 >
  (1) Anything above ₹75,000 needs two quotes from garages is0 a [Policy]. and it's a given rule by company that that should be followed.

  (2) Repeat repairs: 27%. It's a [KPI](Key Performance Indicator.) whcih helps businees to know the things getting better or worse.
  like in problem Farah want to reduce repairs 27 % to 10%. or off road days from 4.5 days to 2 days.

  (3)Driver fills defect slip → supervisor opens job card → mechanic or garage repairs → supervisor releases truck. It called [Business-Process]. This a Procedure or sequence of steps that is done by the different Person at different roles.

  (4) Garages get paid late, and two good garages in Nagpur have stopped taking our trucks. It's [Pain-Point] We have seen due to late payments thier two good garages stopped taking the trucks from KFL. And another problem is mismatch of estimated and actual invoice, that creates the more delay in payments.
 
 (5) Move customers' loads → collect freight charges. It's called [Value-Chain] It is the source of KFL Company to make money.

 A3 >  weak questions 

  (1) Weak -> Would a dashboard help?
    Because its just Yes or no Question. She politley said yes and tell us nothing about the real need.

    Better -> Tell me about the when you needed to know where a truck was. What did you do, and what did you find out?

  (2) weak -> The process is really slow, isn't it?
    Because its again Yes or no Answer and she just said yes not the reason of delay.

    Better -> Tell me about the truck in workshop. where it waited and for how long it takes at each step.

A4 >  Power-interest grid.

  (1) Internal Audiotors -> [Keep-satisfied]
  they want to see who approved every rupee, and 15% of repairs had no approval recorded (Neha). Not involved day to day.
  
  (2) Drivers -> [Keep-informed]
  520 users (Farah) who feel the change daily, but each has little power over the project.

  (3) Outside Tally partner -> [Keep-satisfied]
  Controls Tally changes and only takes requests in April (Farah). Little interest in FleetCare itself.

  (4)Farah -> [Manage-closely]
  She is the sponsor, sets the targets and approves above ₹1.5 lakh.

A5 > Domain Events

  (1) Approve Estimate -> Estimate Approved
  (2) WhatsApp photo sent -> Defect Reported
  (3) Truck Released -> None
  (4) Clicked Save on job card -> Job Card opened
  (5) Invoice Put On Hold -> None
  (6) Row inserted into jobs table -> Job Card opened

A6 > Risk, assumption or open question

 (1) Drivers will use an Android phone app. -> [A] As there is no risk in it and no question about it so it's just an assumption that drivers their own profile to tell about the problem and getting notification for overdues.

 (2) The GPS company's API may not return odometer readings reliably - [R] It's totally a risk because not getting reading reliably is big flag something could go wrong.

 (3) What price difference between invoice and estimate should accounts accept - [Q] it's a question because it says the difference between the actual price and estimated price like in the problem 30% invoices doesn't match with the outcome for example at first garage estimates 40,000 but later adding different labour cost and additional parts makes it to 45,000 so it creates the Discrepancy.

 (4) Each garage will have one person who logs in
 -[A] because Farah only said "one login each, I suppose

 (5) Who approves when a depot manager is on leave? - [Q] Actually this is an question because we still dont know who does, but on the other hand farah also said she does sometimes on whatsapp like above (1.5 lakhs) is done by her, but lower than this dont know exactly.

 (6) The Tally partner may not be able to make changes before next April [R] It's Risk because it could lead to delay the tally work and it's important to monitor the trucks.

A7 > Kinds of requirement
  (1) A supervisor can see every past job card for a truck. [Functional] -> Because it's an action that someone can perform or a feature in the system.


  (2) Vendor bank details are visible only to accounts [NFR] It's about the security so it could not be functional.

  (3) Tally remains the system for payments.[Constraint] - It's a fixed we cannot change it.

  (4) Garages will email estimates as PDFs.[Assumption] It's just an idea for the future not stated  in the case.

A8 > 

 As a developer, I want a job_cards table so that I can store repairs."

(a) V: no value to a business user; it's a technical task.
(b) N: it dictates the solution (a table) instead of leaving room to discuss.
(c) T: a user can't check whether it works.

2. "As a user, I want a fast and easy app so that maintenance is better."

(a) V: "user" is vague and "maintenance is better" isn't tied to a KPI.
(b) E: the team can't size "fast and easy".
(c) S: it's too broad to finish in one sprint.
(d) T: "fast" and "easy" have no pass/fail measure.

3. "As accounts, I want the full Tally integration with all vendor, invoice and payment flows."

(a) I: depends on the Tally partner, who only takes changes in April (Farah).
(b) E: too big and unclear to estimate.
(c) S: "all flows" can't fit in one sprint.
(d) T: there's no clear point where it counts as passed.

A9 > Scrum, Kanban, Ready and Done
 
 (1)A story's code is merged and its tests pass, but Farah hasn't seen it. Is it "done"? Why or why not? 

 [None] because passing tests and merging them is not good, it is only done if it meets the acceptance criteria of client and client has seen it working. 

 (2) After go-live, garages report issues at random times. Which fits this work better, Scrum or Kanban? Why?

 [Kanban] becuase after go live, and garages reporting issues at random times and scrum work on fixed sprints for this situation kanban is best choice. it has continous flow rather than fixed sprints and planning are made as per need not sprint planning.


A10 > Delivery models and slicing.
  
  (1) The Tally partner only takes change requests in April. Which delivery model fits the Tally integration work, and why?

  Its more likely a fixed one so it could go like [Water-fall-model] because it has fixed date and cannot do the changes until april.

  (2) (a) Walking skeleton -> Working skeleton is a blueprint or basic structure of application that tell about the outcome even though most of the feature are not built yet just basic and the important ones. for example a structure or model of a car.

  (b) MVP - minimun viable product -> It is also the simple version of software product but usable, instead of building whole application or every feature at one, build only the most important feature first and release them, collect the feedback to improve it.
  for example - building an e-commerce website of clothes for a client, and client wants the  payment mehtods working firstly and the home with collections.

  
