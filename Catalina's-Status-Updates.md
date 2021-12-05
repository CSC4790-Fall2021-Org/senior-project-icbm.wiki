## 09.10.2021

What I accomplished this week: My goals for this week were to complete the Investor Questionnaire(IQ) and finalize the Scoring System(SS) we're using to present the user with investment suggestions. I'm about 80% done with the IQ but didn't have a chance to work on the SS. 

What I'm aiming to do next week:
Finalize both the IQ and SS 


Blockers:
I was on vacation this week and the beach has no WiFi

## 09.17.2021
What I accomplished this week: Finalized the IQ, figured out the SS, and had time to research and select the securities that will be displayed to users based on their scores and investment objectives. 

What I'm aiming to do next week: Start building an algorithm that keeps track of user's responses and selects the appropriate recommendations (hard-coded answers) 

Blockers: I have no idea how we're going to connect the backend to the front end, and/or whether it makes sense to start hosting our code in AWS now, or get the app to work first, and deploy it later.

## 9.24.2021
What I accomplished this week: I started building the algorithm that scores users and determines which category they fall under based on their input. I finalized two out of the four modules needed (time horizon and Investment Objective) and created the unit test for one of the modules. 

What I'm aiming to do next week: Build the other two modules (ESG and Risk Attitude), and the remaining three unit tests. 

Blockers: None for this week.

## 10.01.2021
What I accomplished this week: I finished ESG and Risk Attitude module, but I still have one unit test left to complete. 

What I'm aiming to do next week: Finish the last unit test. I also need to review and update the original Exchange-Traded Funds (ETF) list that I compiled, and split it into Value/Growth securities. If I have time after that, I need to start building the logic that determines which ETFs to show based on all the categories that I built in the last couple of weeks.

Blockers: Not enough hours in the day/week

## 10.08.2021
What I accomplished this week: All unit tests are done. I started building the module that determines which investment mix to show, but didn't get too far - I spent way too much time learning Flask, and I am not sure I learned what I needed. I did, however, learned how to deploy an app on Google Cloud, instead of AWS. 

What I'm aiming to do next week: Figure out how to get capture users' input to start processing the data on the backend.

Blockers: Need to learn more Flask, maybe a little HTML as well 

## 10.17.2021 (Optional Post)

What I accomplished this week: A TON - this was probably one of the most productive weeks thus far. I finally figured out enough Flask to build a page for each question in the questionnaire, a route for each page, how to get the user's input from the site and passed it to the appropriate function for processing. I also created the 2 remaining functions: one that takes into consideration the time horizon answer and the risk profile answer in order to determine with asset mix to show (Conservative, Balanced, Aggressive). The second function looks at the ESG result and the investment objective, to determine which ETF list to show from the DB. I also refined the ETF list and added 4 more categories (Value and Growth) to be able to display results that better match the user's preferences. In addition, I googled enough HTML and CSS to make the UI somehow appealing instead of rendering unformatted HTML, which I am quite proud of. Also, I implemented a pie chart using Google Charts that displays the asset mix, and IMO, looks pretty cool. 

What I'm aiming to do next week: How to deploy the app to the cloud (AWS? GCP? Time will tell...) 


Blockers: Better communication amongst the team. We can use checking in with each other more often to avoid waste and duplication of efforts. Also, I'm starting a Fast Forward class this week, so I'll have less time to dedicate to this project ( :( ) 

## 10.22.2021
What I accomplished this week: Not a lot. I started a Fast Forward class on Tuesday, and it's taking a lot of my time. Plus, after putting together the app and making sure it worked, I figured I'd take a couple of days off, primarily as we figure out what the next steps are, and how to feed data from the DB to the stock-pricing API
What I am aiming to do next week: Try to deploy the app to the cloud (for real this time) 
Blockers: Not enough hours in the day 

## 10.29.2021
What I accomplished this week: Started playing with/learning AWS Beanstalk to deploy the app 
What I am aiming to do next week: Deploy the app and provide support to the team if needed
Blockers: Again, not enough time


## 11.05.2021
What I accomplished this week: deployed app on Google Cloud ( https://icbm-test-two.ue.r.appspot.com/ )
What I am aiming to do next week: There are a few bugs that I need to take care of, plus, the frontend needs some major rework, since I built it using plain CSS and html. Nick is looking into building it using bootstrap, which I haven't used before. I'd like to spend time learning it as well, and potentially partnering with him to revamp the frontend, and make the layout responsive. 
Blockers: Midterms (Fast forward class)

## 11.12.2021
What I accomplished this week: Figured out how to pass the names of the ETFs to the results page.
What I am aiming to do next week: Help Nick with the stock pricing API calls.
Blockers: Waiting for him to share his progress. 
(11.13.2021 Update: I missed him sharing his progress. No blockers, then)


## 11.19.21
What I accomplished: Implemented a new API, and I'm able to make batch calls passing the results from the questionnaire. 
What I am aiming to do next week: Figure out how to iterate through the json results, and display the information on a table 
Blockers: Not super familiar with how to selectively display some results while leaving others out when using a for loop

## 11.26.21

What I accomplished: Created poster, re-designed frontend
What I am aiming to do next week: Get ready for the presentation
Blockers: None

# 12.04.21
What I accomplished: Finally figure out how to display exactly the data that I wanted from the API on the results page! 
What I am aiming to do next: I'll continue to work on the app even though the semester is over. I'd like to learn about automated testing, move the DB to a SQL DB, learn a frontend framework (Angular or React) and add more functionality to the app. 
Blockers: None - the sky is the limit