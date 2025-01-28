# Week 2 Entry
**Dates Rage of activities:** 21 Jan - 26 Jan 

**Date of the journal:** 26 January 

### Key Concepts Learned:
During this week, we learn about the different parts of estimations and different models to use. For software projects, we can estimate: effort, cost, schedule and resource.  There are 4 models that can be used to estimate them:  estimation by analogy, function point analysis, wide point delphi and COCOMO.  <br/> <br/>
Before learning this topic, I didn’t know there was a criteria to choose the different models. Since, I mainly used COCOMO for all my projects. I was under the assumption that we can use COCOMO for almost every project. At the same time, I never had a project where we had a past project for the estimation. <br/><br/>
* COCOMO:<br/>
This model is algorithm based. It uses the lines of code (LOC) to estimate. There are 3 levels of COCOMO: Basis, Intermediate and Detailed. The Basis COCOMO is used at the beginning stage which makes the estimate rough. The Intermediate and Detailed levels use additional factors to calculate the effort.

This is the criteria: (Estimation by analogy should be in row 1)<br/>
![image](https://github.com/user-attachments/assets/af28ce19-370b-442e-b6b1-2526f06883ae)

Since I didn’t know much about the other 3 models, I did some research and read the book to understand it better. <br/>
1. Function point analysis:<br/>
Before doing some research, I didn’t understand what FP meant. FP means a measurement used in this model to describe the functionality provided by the software. At first, I thought the functionality was from the perspective of the developer, but in reality it is from the user’s perspective. To calculate the effort using FPA, we multiply unadjusted function point (UFP) with value adjustment factor (VAF). To calculate UFP, we use a table (see table 2) .To find the complexity for each function type, we need to use specific criteria. Each type has a table with Data Element Type (DET) and Record Element Type (RET) as parameters. By using those tables we can find the complexity ( Low, Average or High).   For VAF, the calculation is a little different. As shown in table 3, we choose a number between 1 and 5 (1 being no influence to 5 being essential) for each characteristic. Then we follow the formula at the bottom of Table 3 to find VAF. <br/><br/>
There are some benefits to using this model. This model focuses on the functionality delivered to users. Which means that it does not focus on the language or the platform used to develop it. On the other hand, there are also some problems with using this model. This model’s process is time-consuming and very complex. Even in the book, they explicitly said that only people with experience may utilize it. 

2. Wide point delphi:<br/>
After some reading, I learned that this is more useful for small / medium  projects. It makes sense that we cannot use this for big projects, because this is a collaborative estimation model. To estimate,  a group of experts have multiple meetings to make an estimate.<br/><br/>
One of the benefits of using this model is that it is easy to collaborate. Furthermore, estimation has transparency since all estimations have an explanation behind it. However, there are multiple problems with this model as well. Similar to FPA, this model is very time-consuming.<br/><br/>
The steps to estimate:  
> 1. The preparation
> 2. Raw estimation
> 3. Estimating taken from other team member 
> 4. Normalized it <br/>

3. Estimation by analogy:<br/>
To use this model, we need to compare similar past projects to the new project. This will not work if we do not have past projects. This model relies on historical data and the assumption that similar projects will result in similar estimates.  <br/><br/>
The steps to estimate:
> 1. Find the size of subsystems of a past project and estimate the size of the new project for the same subsystems.
> 2. Compare the size and find the multiplier.
> 3. Use the multiplier and the code size of the old project to find the size of the new project.
> 4. Find the effort estimate of the new project with the found code size


Table 2: unadjusted function point (UFP) <br/>
![image](https://github.com/user-attachments/assets/e2a8cd26-efa9-4b24-947b-c2d6694fb8ed)

Table 3: value adjustment factor (VAF) <br/>
![image](https://github.com/user-attachments/assets/a56be490-2c24-4188-9bd4-b5e6617869cd)

### Application in Real Project:
I did some research on what model can be used for specific projects.
1. COCOMO
>> a. Covid-19 app: Since this an app created by the government, there will be detailed information of the project. The government will want to have precise estimation as possible to ensure the budget and scheduling are met correctly. The COCOMO will fit this project well. 
2. FPA 
>> a. Web Application Development: It can help with prioritizing features but estimating the effort needed for those specific features.  
>> b. Any Banking system: Since banking systems are very complex, the systems need to be robust, secure and scalable.  FPA can help estimate the effort of complex functionalities.

3. Wide Point Delphi
>> a. A new software that does have a lot of knowledge: This model can help with estimation by using experts. Since the project is not well known, the team can ask multiple expert and use their input to estimate and understand what is needed to be done to complete the project 

4. Estimation by Analogy
>> a. Communication application: There are multiple apps that have been created for communication. The company can use their own source code for an old communication app and estimate the effort.


### Peer Interactions:
This week, I formed two groups for each project. The first group was for topic analysis. We had a meeting at the end of the lecture to decide on which topic we should pick and which it is interesting to us. I learned that both of us worked on large group projects. We wanted to go in depth on how big companies manage big projects with a large team. We also discussed the team structure that the companies use to maintain and manage the project. The second group was for the big project that we will be doing this semester. We planned out when to meet and what we should bring to the meeting at the end of the lecture on Thursday. We decided that each of us will go through the topic given and select a few that interest us. We also talked a bit about the topic that was covered in the lecture. We compared our understanding of the estimation model. 

### Challenges Faced:
The main challenge that I faced is understanding the FPA model. I didn’t understand what the functional point was and how to find the functional complexity.  The tables were a bit confusing. Furthermore, there are multiple formulas to remember. Memorizing these formulas will take me some time since this is my first time learning about it. 

### Personal development activities:
In addition to research on the topic that I didn’t understand fully, I also asked my older sister what kind of model her company uses to estimate and plan their projects. I asked her to describe the steps that are taken and compared to the ones in the book. Furthermore, I started and finished the topic analysis for this coming Thursday.

### Goals for the Next Week:
My aim, for this coming week, is to learn about Risk and Configuration Management. Additionally, I will start on the project initiation and Market analysis for the group project. Furthermore, we will start to discuss the Project pitch that is due in 2 weeks.
