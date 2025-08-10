# 📱 Determining the Most Promising Mobile Plan for a Telecom Company
## 🎓 What Is This Project?
Congratulations! You’ve completed the course in the simulator. Now it’s time to test your knowledge by solving an analytical case. You’ll work on this project independently.

Once you finish, submit it for review. Within 24 hours, you’ll receive feedback. You’ll need to revise your project based on the comments and resubmit it.

You may receive multiple rounds of feedback — that’s perfectly normal.

The project is considered complete once all revisions are approved.

## 📌 Project Description
You are an analyst at Megaline, a federal mobile operator. The company offers two mobile plans: Smart and Ultra. To optimize the advertising budget, the commercial department wants to understand which plan generates more revenue.

You’ll conduct a preliminary analysis using a small sample of 500 Megaline customers. You’ll examine who they are, where they live, which plan they use, and how many calls and messages they sent in 2018. Your goal is to analyze customer behavior and determine which plan is more profitable.

## 📊 Plan Descriptions

### Smart Plan
- Monthly fee: 550 RUB

- Includes:

  - 500 minutes

  - 50 messages

  - 15 GB of internet

- Charges beyond the plan:

  - Call minute: 3 RUB

  - Message: 3 RUB

  - 1 GB of internet: 200 RUB

### Ultra Plan
- Monthly fee: 1950 RUB

- Includes:

  - 3000 minutes

  - 1000 messages

  - 30 GB of internet

- Charges beyond the plan:

  - Call minute: 1 RUB

  - Message: 1 RUB

  - 1 GB of internet: 150 RUB

## 📌 Notes
Megaline always rounds up seconds to full minutes and megabytes to full gigabytes.

Each call is rounded individually: even a 1-second call counts as 1 minute.

For internet usage, the total monthly amount is rounded up. For example, 1025 MB is billed as 2 GB.

Unused minutes, messages, or data do not carry over to the next month.

## 🛠️ Project Instructions
### Step 1: Open the data files and explore general information
File paths:

- /datasets/calls.csv — call data

- /datasets/internet.csv — internet usage data

- /datasets/messages.csv — message data

- /datasets/tariffs.csv — plan details

- /datasets/users.csv — user data

### Step 2: Prepare the Data
- Convert data to appropriate types

- Identify and fix any errors

  - Note: Calls with zero duration are not errors — they represent missed calls and should not be deleted

For each user, calculate:

- Monthly number of calls and total call duration

- Monthly number of messages sent

- Monthly internet usage

- Monthly revenue per user

- Subtract the free allowance from total usage

- Multiply the excess by the plan’s rates

- Add the monthly fee

### Step 3: Analyze the Data
Describe customer behavior based on the sample:

- How many minutes, messages, and how much internet do users of each plan consume monthly?

- Calculate the mean, variance, and standard deviation

- Create histograms

- Describe the distributions

### Step 4: Test Hypotheses
1. The average revenue of Ultra and Smart users is different

2. The average revenue of users from Moscow differs from users in other regions

- Set your own alpha threshold

- Explain:

  - How you formulated the null and alternative hypotheses

  - Which statistical test you used and why

### Step 5: Write a General Conclusion
## 🧾 Formatting Guidelines
Complete the assignment in Jupyter Notebook:

- Use code cells for programming

- Use markdown cells for explanations

- Apply formatting and headings

## 📋 Data Description
users (user information):
- user_id — unique user ID

- first_name — first name

- last_name — last name

- age — age in years

- reg_date — plan activation date

- churn_date — plan cancellation date (if missing, the plan was still active at the time of data export)

- city — city of residence

- tariff — plan name

calls (call information):
- id — unique call ID

- call_date — date of call

- duration — call duration in minutes

- user_id — user who made the call

messages (message information):
- id — unique message ID

- message_date — date of message

- user_id — user who sent the message

internet (internet session information):
- id — unique session ID

- mb_used — data used in MB

- session_date — session date

- user_id — user ID

tariffs (plan details):
- tariff_name — plan name

- rub_monthly_fee — monthly fee in RUB

- minutes_included — included minutes

- messages_included — included messages

- mb_per_month_included — included internet traffic in MB

- rub_per_minute — cost per extra minute

- rub_per_message — cost per extra message

- rub_per_gb — cost per extra GB (1 GB = 1024 MB)

⚠️ Note: If merging tables with merge causes a dead kernel error, use join instead.

## ✅ How Will My Project Be Evaluated?
Before starting, review the evaluation criteria carefully.

Reviewers will assess:

- How you describe problems found in the data

- How you prepare the data for analysis

- Which graphs you build for distributions

- How you interpret the graphs

- How you calculate standard deviation and variance

- Whether you formulate null and alternative hypotheses

- Which methods you use to test hypotheses

- How you interpret the results

- Whether your project is well-structured and your code is clean

- What conclusions you draw

- Whether you leave comments explaining your steps

- Everything you need to complete this project is covered in previous lessons and cheat sheets.

Good luck! 🍀
