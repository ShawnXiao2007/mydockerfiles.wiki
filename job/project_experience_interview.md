# How to present project experience
## Tips
- Don't brag. 
  - Small company usually asks deep about project experiences. They hire either for expansion or for a specifc task, which means they have a reason and will be very careful that your experience matches with their requirements.
  - Big company might not ask as deep as small company, but still be prepared!
  - Bragging might increase the chance of interview, but decreases the chance of passing the interview.
  - If you claim something, the interviewer will ask a question which can be answered only if you really know that.
  - *If the position has requirements for experience, they'll ask very detailed questions and it's easy to goof. If the position does not have such requirement, why bother bragging?*
  - Here are some quotes:
    - "如果你想让自己拿到不同级别职位的几率增加，说的通俗点就是人家也许真的对那个职位有经验要求，你也要拿这个机会试一试的，那你这个3年一定会被问瞎...."
    - "某张的系统设计班有个问题，概念足了，实操的部分不够....这学生面试抛抛概念面试官还觉得这人爱看技术八卦爱学习，一个三年的只抛概念...那就是负分滚粗了."
    - "有的人为什么要编经验，因为中小公司确实介意有没有经验，他们希望人进来就能干活....既然你要去大公司的，你为啥去搞这种吃力不讨好的事. 你写个1年，人家还把你当校招面，你要是敢写3年，你心里认为的那种大公司一定按照社招给你面. 你说100以上，技术部几十个的. 湾区一大堆200～500规模，满足你要求的startup啊，这些公司可都是对老司机岗位卡经验的....."

## How to present your projects?
- what are the expectations of interviewers?
  - CS背景够强：有一两个能被demonstrate能力的编程语言，从事相关工作和经历。
  - good team player体现在：有疑问多沟通，有矛盾善于解决，以team利益为先，敢于承担责任敢于优化流程。
  - 对公司对工作，还有对文化模式的热情体现在：整个人对面试的良好准备，还有就是问面试官的问题，还有整个面试的精神面貌和态度上。
- How to let the interviewer know you are this kind of person?
  - *简介阐明答案然后把答案拐回以上的assumption里，同时有针对性的否认可能会引起歧义的理解方式。*
- tips
  - "其实关于project呢，一般就是这几个点：这个东西用干嘛的，用什么写的，难点在哪儿（因为一般都是most challenge啊或者memorable），怎么克服（跟前一点一定配套出现），（如果是多人的项目）你的个人贡献是什么。
    - *关于干嘛的这个点务必画图还有举例子*，这点特别重要，*当然如果不幸在电面里面被问到，那就请务必把fancy的那些收起来用它的用处来概括这个东西。这个其实跟写简历的思路很像。这是什么，这能做什么，输入是什么，输出是什么，人们用来干什么。*"

## Common questions
- Introduce youself
  - I am Gaoyao currently working in Microsoft ... master in system security ... worked in ML application ... 
- Most challenging project
  - PoL-DFA
    - This is a research project. We aim to explore the possiblity of tracking data flows within programs. The question we want to answer is, whether the data from an input flows to a certain output.
    - There is an existing technique called taint tracking which could achieve this goal. But it requires to dynamically instrument very instruction and thus is very expensive. 
    - We aim to find a more light weight solution. We designed and implemented a system to instrument the program statically so that it'll log the execution trace when it is executed. Then we analyze the execution trace to obtain the data flows. The preliminary result shows promising performance gain, 2.7 VS 1.8, without much optimization.
    - The challenge of this approach is to 1) model the data structures, i.e. var, ptr, obj, 2) model the instructions, 3) multi-process and engineering difficulty. There is no such work before, and I am relatively new to this field. 
    - How did I solve the challenges? 1) I discussed a lot with my peer and my advisor, 2) I read a lot of source code to understand the program patterns, 3) continuous improvements based on new patterns
  - BCQR
    - This project is to reduce support cost of office 365 for small business. When customers have questions about the product, they come to the portal and try to create support ticket and get help. We aim to reduce the volume of tickets, through surfacing relevant help content. 2k per day * 20% * 134$ * 365 ~20M. 
    - Challenges - how to retrieve the relevant answers? Bing/Google doesn't perform good. Users tend to type long descriptions, Bing/Google can't find articles that match with the descriptions.
    - How we solve this? We developed an engine to experiment different search methods, and measure the percentage of sessions where users clicked our help content and did not create ticket. We call this percentage as deflection rate, meaning the rate we deflect the tickets.
    - We tried different ML methods, and end up using query rewriting, meaning we extract keywords from users' descriptions and form a new query. Then we send the new query to Bing and get articles. This boosted the deflection rate by 7%.
  - One experience
    - Previously, each product of Office has a in-house built support experiendce. In order to unify the experience, we built a service that each product can integrate into the product and provide a consistent experience. 
    - The challenge is that we start from scratch and aim to ensure high quality code, e.g. extensibility and maintainability, within a very tight schedule. 
    - Devide and conquer. We design the code in a way that new functionality can be plugged in, without change of other parts. We also use dependency injection everywhere to ensure testability.
  - Summary

Project | What | Challenges | How | Result
--- | --- | --- | --- | ---
PoL-DFA | Explore the possibility to analyzer data flows within a program | Model various data structures and instructions | 1) Read through open source `c` programs and 2) discuss with advisors/peers | Shows promising performance improvements and good accuracy
BCQR | Reduce support ticket volume and thus reduce cost | Measure effectiveness and retrieve relevant content | 1) data driven and 2) ML query rewriting | Reduced 21% ticket volume
One experience | Build a service to provide consistent support experience for all products of Office | Extensability and telemetry with tight schedule | DI and unit test | Testability and Open to extension and close to change
- Why this company/role?
  - I like the product of apple, very easy to use and secure. I think it is a good opportunity if I can join Apple and solve the security problems that could affect billions of people.
- Teamwork/conflicts
  - 大家的想法都是为了把事情做完做好，所以从这个角度上来说没有矛盾是不可调节的
  - 无关第一条的事情都可以回避，私人恩怨放一边
  - 不轻易质疑别人，除非你有足够strong的support，你不能说跟你想的不一样的就是错的，需要一些相对客观的依据
  - 多跟别人交流，接上一条，如果大家都觉得你想法没问题，那么你该指出 
  - 作为一个team goal为primary concern的，任何有助于这个的事情都能做，任何无关于这个的都可以放一边
- Question for the interviewer?
  - 如何上手（on boarding process)
    - It might be too early, but I'd like to ask if I get the opportunity to join your team, what should I do to ramp up for the new position? What kind of technique or skills I should pick up before I start?
  - dailylife
  - 日常上班干什么
    - How much percent for coding/design/communication/etc?
  - the thing u like best about this company 
  - next step